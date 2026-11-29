# Raspberry Pi接続表・電源配線

対象：Raspberry Pi 4 Model B。GPIO番号はBCM、物理ピン番号は40ピンヘッダーの番号。

## 接続表

| 接続部品 | 端子 | Raspberry Pi側 | 物理ピン | 備考 |
|---|---|---|---:|---|
| ULN2003 | IN1 | GPIO17 | 11 | ソースの出力順に対応 |
| ULN2003 | IN2 | GPIO18 | 12 | 同上 |
| ULN2003 | IN3 | GPIO27 | 13 | 同上 |
| ULN2003 | IN4 | GPIO22 | 15 | 同上 |
| SG90 | 信号 | GPIO19 | 35 | ハードウェアPWM1、50Hz |
| 外部5V電源 | GND（−） | GND | 例：6 | 実機で使用したGNDピンは未確認 |
| Pi Camera v2 | CSI | CSIコネクタ | — | 近距離用ピント調整が必要 |

ULN2003のIN順は [hardware.py](../src/beads_sorter/ejector/hardware.py) と [stepper_test.py](../src/stepper_test.py) のGPIO順に基づく。実機の端子表示と照合する。

## 電源の接続

| 電源 | 接続先 | 接続方法 |
|---|---|---|
| Pi用5V | Raspberry Pi | USB-C |
| 外部5V | ULN2003 VCC、SG90電源線 | 並列に接続 |
| 外部5V GND | ULN2003 GND、SG90 GND、Pi GND | 共通接続 |
| フィーダー用DC 3V | タミヤ70189モーター | 独立給電、連続回転 |

28BYJ-48はULN2003モジュールの専用コネクタへ接続。フィーダーはラズパイで制御せず、独立した3V電源で運転する。電源方式は任意（試作は定電圧電源）。フィーダー側GNDの共通化は不要。

```mermaid
flowchart LR
  P[Pi用5V USB-C] --> R[Raspberry Pi 4]
  V[外部5V] --> U[ULN2003]
  V --> S[SG90]
  R -->|GPIO17/18/27/22| U
  U --> M[28BYJ-48]
  R -->|GPIO19 PWM| S
  C[Pi Camera v2] ---|CSI| R
  R --- G[共通GND]
  U --- G
  S --- G
  V --- G
  F[独立DC 3V] --> T[タミヤ70189 314.9:1]
```

- GPIOへ5V/3V電源を直接入力しない。SG90とULN2003は外部5V電源で給電し、PiとはGNDだけを共通化する（信号線を除く）。電源の＋端子同士を接続しない。
- 5V電源はSG90のピーク電流とステッパーを同時に賄えるものを使う。実機電源容量は未確認。
- SG90のPWM設定は [servo_pwm.rst](../../docs/servo_pwm.rst) を参照。
- フィーダーのモーターとローターは剛固定しない。ギヤ比314.9:1、結束バンドで緩く保持。
