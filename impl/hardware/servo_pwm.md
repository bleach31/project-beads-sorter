# GPIO19でサーボを制御する

Raspberry Pi 4のハードウェアPWM（PWM1、50Hz）でSG90を制御する。GPIO19は物理ピン35。配線・外部5V電源・共通GNDは [接続表](wiring.md) を参照。

## ハードウェアPWMを有効にする

通常のセットアップは [ルートREADME](../../README.md) の「ハードウェアPWMを有効にする」に従う。

`/boot/firmware/config.txt` の既存の `dtparam=audio=on` を `off` に変更し、適用対象のセクション（例：`[all]`）に次の行を追加する。

```ini
dtoverlay=pwm,pin=19,func=2
```

既存のディスプレイ用オーバーレイ（例：`dtoverlay=vc4-kms-v3d`）は上書き・削除しない。再起動後、確認する。

```bash
pinctrl get 19
ls /sys/class/pwm/
cat /sys/class/pwm/pwmchip*/npwm
```

GPIO19がAlt5で、チャンネル1を利用できるPWMデバイス（npwmが2以上）が存在することを確認する。

## 手動動作確認

アプリを停止してから実施する。サーボと機構の干渉に注意する。PWMデバイスは実機で確認して指定する。

```bash
PWMCHIP=$(find /sys/class/pwm -maxdepth 1 -name 'pwmchip*' -print -quit)
test -n "$PWMCHIP" || { echo 'PWM device not found' >&2; exit 1; }
test -d "$PWMCHIP/pwm1" || echo 1 | sudo tee "$PWMCHIP/export"
echo 0 | sudo tee "$PWMCHIP/pwm1/enable"
echo 20000000 | sudo tee "$PWMCHIP/pwm1/period"
echo 1400000 | sudo tee "$PWMCHIP/pwm1/duty_cycle"
echo 1 | sudo tee "$PWMCHIP/pwm1/enable"
```

周期20ms、90度のパルス幅1.4ms。PWM出力中は位置を保持する。

### 角度変更

```bash
ANGLE=90
test "$ANGLE" -ge 0 -a "$ANGLE" -le 180 || { echo 'ANGLE must be between 0 and 180' >&2; exit 1; }
echo $((500000 + ANGLE * 10000)) | sudo tee "$PWMCHIP/pwm1/duty_cycle"
```

0度は0.5ms、180度は2.3ms。サーボの個体差や機構の可動範囲に合わせ、端で振動する場合は角度を制限する。

### 停止

```bash
echo 0 | sudo tee "$PWMCHIP/pwm1/enable"
```

停止後は保持トルクがなくなる。異常な動作がある場合は外部5V電源の容量、共通GND、信号線の接触、他プロセスとの競合を確認する。
