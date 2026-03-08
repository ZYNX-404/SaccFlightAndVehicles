# `_EngineOn` / `EngineOn` 経路監査 (vanilla master)

## 1) `_EngineOn` に影響する全経路

### A. 実際に値を書き込む箇所
- `SaccAirVehicle.EngineOn` プロパティ setter が最終的に `_EngineOn = value` を実行する。
- `SaccAirVehicle.SetEngineOn()` / `SetEngineOff()` はそれぞれ `EngineOn = true/false` を呼ぶ薄いラッパー。
- `DFUNC_ToggleEngine` は `SAVControl.SetProgramVariable("_EngineOn", true/false)` で `_EngineOn` を変更し、`FieldChangeCallback(nameof(EngineOn))` により `SaccAirVehicle.EngineOn` setter を通す。

### B. ON を発火する経路
- `DFUNC_ToggleEngine.EngineOn()`（即時）
- `DFUNC_ToggleEngine.JustEngineOn()`（Startup 完了時）
- `SaccAirVehicle.SFEXT_O_PilotEnter()`（`EngineOnOnEnter && Fuel > 0 && !_PreventEngineToggle && !wrecked`）
- `SaccAirVehicle.SendNotNoFuel()`（燃料復帰時、`IsOwner && EngineOnOnEnter && Occupied`）
- `SaccAirVehicle.RepairWrecked()`（`EntityControl.Using && EngineOnOnEnter`）
- `SaccAirVehicle.SFEXT_O_OnPlayerJoined()`（既に `_EngineOn` が true の時に同期待ち合わせ）
- `SaccAirVehicle.SFEXT_L_GrappleDetach()`（`Piloting && EngineOnOnEnter`）

### C. OFF を発火する経路
- `DFUNC_ToggleEngine.EngineOff()`（`SetProgramVariable("_EngineOn", false)`）
- `SaccAirVehicle.SFEXT_G_Wrecked()` 内 `SetEngineOff()`
- `SaccAirVehicle.Explode()` 内 `SetEngineOff()`
- `SaccAirVehicle.SFEXT_G_RespawnButton()` 内（`if (_EngineOn) SetEngineOff()`）
- `SaccAirVehicle.SendNoFuel()`（`IsOwner` なら `SetEngineOff` を全体送信）
- `SaccAirVehicle.SFEXT_O_PilotExit()`（`EngineOffOnExit && !_PreventEngineToggle`）
- `SaccAirVehicle.SFEXT_O_TakeOwnership()` の分岐（`_EngineOn` true かつ条件不一致時に `SetEngineOff` を全体送信）

## 2) setter を通る経路 / 通らない経路

### setter を通る（値変更）
- `EngineOn = true/false`
- `SetProgramVariable("_EngineOn", ...)`（`FieldChangeCallback` により `EngineOn` setter に到達）

### setter を通らない（状態通知/参照のみ）
- `_EngineOn` の参照 (`if (_EngineOn) ...`)。物理計算や復帰判定など多数。
- `GetProgramVariable("_EngineOn")`（DFUNC/UI/Extension 側の参照）
- `SFEXT_G_EngineOn/Off` を受ける拡張群 (`SAV_SoundController`, `SAV_EffectsController` など) は、各拡張内のローカル `EngineOn` フラグを書き換えるだけで `SaccAirVehicle._EngineOn` は変更しない。

## 3) station / ownership / DFUNC で巻き戻り得る箇所

### station 系
- `SaccVehicleSeat.OnStationExited` -> `PlayerExitPlane` -> `EntityControl.PilotExitVehicle` -> `SaccAirVehicle.SFEXT_O_PilotExit`。
- ここで `EngineOffOnExit` が true なら即 `SetEngineOff` 全体送信。

### ownership 系
- `SaccEntity.OnOwnershipTransferred` がローカル取得時に `SFEXT_O_TakeOwnership` を通知。
- `SaccAirVehicle.SFEXT_O_TakeOwnership` は `_EngineOn` true かつ条件（`(EntityControl.Piloting || !Occupied) && !EntityControl.pilotLeftFlag`）を満たさない場合、`SetEngineOff` を全体送信する。
- コメント上も `OnPlayerLeft` と `OnOwnershipTransferred` の順序が不定であることを前提にしており、タイミング依存を内包。

### DFUNC 系
- `DFUNC_ToggleEngine` の Startup 終了 (`EngineStartupFinish`) はオーナーのみで `JustEngineOn` を送る。
- その直後、ownership/station 側イベント（退出扱い・占有フラグ変化・ownership 移動）が入ると OFF 経路が即発火しうる。

## 4) 原因候補（優先度順）

1. **Ownership 直後の保護分岐による OFF**（最有力）  
   `SFEXT_O_TakeOwnership` の else 分岐は `_EngineOn` true 時に `SetEngineOff` を送る。`pilotLeftFlag` や `Occupied/Piloting` の瞬間値次第で、ON 直後 1 フレーム級で OFF になり得る。

2. **Station exit 系イベントの誤発火/瞬断**（高）  
   `SFEXT_O_PilotExit` は `EngineOffOnExit` が true なら無条件に OFF。`UseStation/ExitStation` が意図せず走ると「ON 直後 OFF」を再現しやすい。

3. **DFUNC Startup と他イベントの競合**（中）  
   `JustEngineOn` は `_PreventEngineToggle` を見ずに直接 ON へ書くため、同時に別経路の OFF が走るとループになりやすい。

4. **NoFuel 系の誤判定**（中〜低）  
   `SendNoFuel` は owner なら OFF を送る。`Fuel` が 0 近傍で瞬間的に跨ぐ構成だと ON 直後 OFF の見え方になり得る。

5. **通常 EngineOff ルート未捕捉の理由**（補足）  
   OFF の起点が `SetEngineOff()` 呼び出しではなく、`DFUNC_ToggleEngine.EngineOff()` の `SetProgramVariable("_EngineOn", false)` 側にある場合、`SetEngineOff` ログでは初動を捕まえられない。

## 実運用向けの最短確認ポイント
- `SaccAirVehicle.SFEXT_O_TakeOwnership` の else 分岐到達ログ（条件値: `Piloting/Occupied/pilotLeftFlag/IsOwner`）
- `SaccAirVehicle.SFEXT_O_PilotExit` 到達ログ（`EngineOffOnExit/_PreventEngineToggle`）
- `SaccEntity.PilotExitVehicle` 呼び出し元の station イベント（`OnStationExited` / `OnPlayerLeft`）
- `DFUNC_ToggleEngine.EngineOff` 到達ログ（SetProgramVariable 側）
