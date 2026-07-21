---
title: "3Dプリント自作ロボットハンド「Amazing Hand」をソフトゼロから動かすまで"
emoji: "🤖"
type: "tech"
topics: ["python", "uv", "ロボット", "feetech", "自作"]
published: true
---

## はじめに

[Amazing Hand](https://github.com/pollen-robotics/AmazingHand) は、Pollen Robotics が公開しているオープンソースの3Dプリント人型ロボットハンドです。

- 4本指・8自由度（1本あたり Feetech SCS0009 サーボ2個）
- ケーブルを外に出さず、すべてのアクチュエータを手の中に収める設計
- 3Dプリント可能・約400g・200ユーロ以下・オープンソース

この記事では、**ハードの組み立てが終わった状態から、ソフト環境をゼロ（何もインストールしていないPC）から構築して、実際に手を動かす（デモを再生する）まで**を通しで解説します。

:::message
この記事は **ソフトウェア側の手順のみ** を扱います。3Dプリントや機械組み立て、配線については[公式リポジトリの Assembly Guide](https://github.com/pollen-robotics/AmazingHand) を参照してください。
:::

検証環境は Ubuntu（Linux）+ Python 3.11 + [uv](https://github.com/astral-sh/uv) です。

---

## 前提と全体像

### 用意しておくもの（ハード側）

ソフトの話に入る前に、最低限これらは済んでいる前提です。

- 組み立て済みの Amazing Hand（サーボ8個が配線され、シリアルバスにぶら下がっている）
- **USBシリアルバスドライバ**（Waveshare の Serial Bus Servo Driver など）でPCと接続
- **サーボ用の外部電源**（5V / 2A 程度）。8個のサーボはUSBの給電だけでは動きません。必ず外部電源から給電してください。

接続すると、PC側には `/dev/ttyACM0` のようなシリアルデバイスとして見えます。

### ソフト構築の全体像

```
1. uv をインストール
2. リポジトリを clone
3. Python 環境を作り rustypot / numpy を入れる
4. シリアルポートの権限を通す
5. サーボに 1〜8 の ID を割り当てる   ← 最初の一回だけ
6. 通信できるか ping で確認
7. 各指の中立位置をキャリブレーション
8. デモを実行して手を動かす 🎉
```

以降、この順番で進めます。

---

## Step 1. uv のインストール

Python のバージョン管理・仮想環境・パッケージ管理をまとめて `uv` で行います。まだ入っていなければ次の1行でインストールします。

```bash
wget -qO- https://astral.sh/uv/install.sh | sh
```

インストール後、シェルを開き直すか `source ~/.bashrc` してから確認します。

```bash
uv --version
# uv 0.11.x のように表示されればOK
```

---

## Step 2. リポジトリを clone する

作業用リポジトリを2つ取得します。1つはハンド本体、もう1つはサーボID設定ツールです。

```bash
cd ~
git clone https://github.com/pollen-robotics/AmazingHand.git
```

サーボの ID をまだ設定していない場合（＝組み立て直後）は、ID設定用のツールも用意しておきます。ここでは Feetech 公式SDKを使う例で進めます（Step 5参照）。

---

## Step 3. Python 環境を作る

`AmazingHand` ディレクトリの中に仮想環境を作り、制御ライブラリを入れます。

Amazing Hand の Python 制御は [`rustypot`](https://pypi.org/project/rustypot/)（Rust製の高速サーボ通信ライブラリ）を使います。角度計算に `numpy` も必要です。

```bash
cd ~/AmazingHand

# Python 3.11 系の仮想環境を作成
uv venv --python 3.11

# 制御に必要なパッケージを導入
uv pip install rustypot numpy
```

導入できたか、インポートだけ試して確認します。

```bash
uv run python -c "import rustypot, numpy; print('rustypot & numpy OK')"
# rustypot & numpy OK と出れば成功
```

:::message
`rustypot` はビルド済みホイールが配布されているので、Rust ツールチェーンを別途入れる必要はありません。
:::

---

## Step 4. シリアルポートの権限を通す

Linux では、シリアルデバイスにアクセスするために権限が必要です。まずデバイスが見えているか確認します。

```bash
ls -l /dev/ttyACM*
# crw-rw---- 1 root dialout ... /dev/ttyACM0 のように出ればOK
```

`dialout` グループに所属していれば恒久的にアクセスできます（推奨）。

```bash
sudo usermod -aG dialout $USER
# ↑ 実行後は一度ログアウト／再ログインが必要
```

とりあえず今すぐ動かしたいだけなら、次の一時的な方法でもOKです（再起動でリセットされます）。

```bash
sudo chmod 666 /dev/ttyACM0
```

---

## Step 5. サーボに ID を割り当てる（最初の一回だけ）

Amazing Hand の制御コードは、サーボが以下のように **ID 1〜8** で並んでいることを前提にしています。

| ID | 指 | 役割 |
|----|------|------|
| 1, 2 | 人差し指 (Index) | 屈伸 / 内外転の2軸 |
| 3, 4 | 中指 (Middle) | 同上 |
| 5, 6 | 薬指 (Ring) | 同上 |
| 7, 8 | 親指 (Thumb) | 同上 |

ところが購入直後のサーボはすべて同じ ID（多くは 1）になっているため、**同じバス上に並べると通信が衝突します**。そこで、サーボを1個ずつ繋いで ID を書き換えていきます。

Feetech 公式の Python SDK を使う方法が手軽です。

```bash
# ID設定用に軽い環境を用意（SDKだけ入れればよい）
uv pip install feetech-servo-sdk
```

ID を書き換える最小スクリプト例（`set_id.py`）。現在の ID を探して、新しい ID に書き換えます。

```python
#!/usr/bin/env python3
import time, argparse
from scservo_sdk import *

PROTOCOL_END = 0
BAUDRATES = [1000000, 500000, 250000, 128000, 115200]
ID_ADDR = 5                       # ID が格納されているレジスタ
LOCK_ADDR_CANDIDATES = [55, 48]   # EEPROM ロック解除アドレス（機種で異なる）

def ok(res, err):
    return res == COMM_SUCCESS and err == 0

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("-p", "--port", required=True)          # 例: /dev/ttyACM0
    ap.add_argument("-i", "--id", required=True, type=int)  # 現在のID
    ap.add_argument("-c", "--changed_id", required=True, type=int)  # 新しいID
    args = ap.parse_args()

    port = PortHandler(args.port)
    packet = PacketHandler(PROTOCOL_END)
    port.openPort()

    # 対象IDが応答するボーレートを探す
    for baud in BAUDRATES:
        port.setBaudRate(baud)
        _, res, err = packet.ping(port, args.id)
        if ok(res, err):
            print(f"Found id={args.id} @ {baud}")
            break
    else:
        print("対象IDが見つかりません"); return

    # EEPROM をアンロックしてから ID を書き込む
    for lock in LOCK_ADDR_CANDIDATES:
        res, err = packet.write1ByteTxRx(port, args.id, lock, 0)
        if ok(res, err):
            break
    packet.write1ByteTxRx(port, args.id, ID_ADDR, args.changed_id)
    time.sleep(0.2)

    _, res, err = packet.ping(port, args.changed_id)
    print("ID変更 成功 ✅" if ok(res, err) else "ID変更 失敗 ❌")
    port.closePort()

if __name__ == "__main__":
    main()
```

**手順のコツ:**

1. サーボを **1個だけ** バスに繋ぐ（他は外しておくと衝突しない）
2. そのサーボへ目的の ID を書き込む
3. 書けたら次のサーボに差し替える…を8個ぶん繰り返す

```bash
# 例: 現在ID=1 のサーボを ID=3 に変更
uv run python set_id.py -p /dev/ttyACM0 -i 1 -c 3
```

組み立て順とIDの対応（どのサーボがどの指か）は[公式のID割り当て図](https://github.com/pollen-robotics/AmazingHand)に従ってください。

---

## Step 6. 通信できるか確認する（ping）

全サーボに ID を振ったら、8個すべてが応答するか確認します。まだ手を大きく動かさない、安全な読み取りだけのチェックです。

`~/AmazingHand/check.py` として保存します。

```python
import numpy as np
from rustypot import Scs0009PyController

c = Scs0009PyController(serial_port="/dev/ttyACM0",
                        baudrate=1000000, timeout=0.5)

names = {1:"Index-1", 2:"Index-2", 3:"Middle-1", 4:"Middle-2",
         5:"Ring-1", 6:"Ring-2", 7:"Thumb-1", 8:"Thumb-2"}

for sid in range(1, 9):
    if c.ping(sid):
        pos = c.read_present_position(sid)        # ラジアンのリストで返る
        deg = np.rad2deg(pos[0] if isinstance(pos, list) else pos)
        print(f"  ID{sid} {names[sid]:9}: {deg:7.1f} deg  ✅")
    else:
        print(f"  ID{sid} {names[sid]:9}: 応答なし ❌")
```

```bash
cd ~/AmazingHand
uv run python check.py
```

次のように8行すべて `✅` が出れば、ハード＋通信は完璧です。

```
  ID1 Index-1  :   109.9 deg  ✅
  ID2 Index-2  :  -109.9 deg  ✅
  ...
  ID8 Thumb-2  :  -139.2 deg  ✅
```

:::message alert
`read_present_position()` は **ラジアンの1要素リスト**（例: `[1.917]`）を返します。`f"{値:.1f}"` のように配列をそのままフォーマットすると `TypeError` になるので、上のように要素を取り出してください（ハマりポイントです）。
:::

---

## Step 7. 各指の中立位置をキャリブレーション

3Dプリント部品の個体差やサーボホーンの取り付け角のばらつきにより、「まっすぐ開いた状態」に対応するサーボ角度は個体ごとに少しずつ違います。デモを綺麗に動かすには、この **中立位置（MiddlePos）** を測っておく必要があります。

`PythonExample/AmazingHand_Hand_FingerMiddlePos.py` は、指定した2個のサーボを角度0へ動かし続けるスクリプトです。これを使い、目視で「その指がまっすぐ開いた」ときのオフセット角を見つけます。

```python
# AmazingHand_Hand_FingerMiddlePos.py（抜粋）
ID_1 = 7          # 調整したいサーボID
ID_2 = 8
MiddlePos_1 = 0   # ここの数値を少しずつ変えて、まっすぐになる値を探す
MiddlePos_2 = 0
```

`MiddlePos_1 / MiddlePos_2` を少しずつ変えながら実行し、指がまっすぐ開く値を8個ぶん（ID 1〜8）記録します。得られた8つの値を、デモ側の配列に書き写します。

```python
# AmazingHand_Demo.py の先頭
# 並び順は [Index1, Index2, Middle1, Middle2, Ring1, Ring2, Thumb1, Thumb2]
MiddlePos = [20, -20, 30, -15, 20, -5, 15, -50]  # ← 自分の測定値に置き換える
```

指1本ぶんの開閉だけ試したいときは `AmazingHand_FingerTest.py` が便利です（`ID_1 / ID_2` と中立値を指定して開閉を繰り返します）。

---

## Step 8. デモを実行して手を動かす 🎉

キャリブレーションまで済んだら、いよいよデモです。

デモは右手／左手で指の向きが変わるため、スクリプト冒頭の `Side` を設定します。

```python
# AmazingHand_Demo.py
Side = 1   # 1 => 右手 / 2 => 左手
```

実行します。

```bash
cd ~/AmazingHand/PythonExample
uv run python AmazingHand_Demo.py
```

グー・パー、順次オープン、指差し、イヤイヤ、OKサイン、ピース、チョキチョキ、つまむ…といったジェスチャを**無限ループ**で再生します。停止は `Ctrl + C` です。

:::message
いきなりフルデモを回すのが不安なら、まず「パー → グー → パー」を1回だけ動かす小さなスクリプトで確認すると安全です。トルクを入れて `Open() → Close() → Open()` を呼ぶだけで作れます。
:::

これで、何もない状態から Amazing Hand を動かすところまで到達しました。おつかれさまでした！

---

## トラブルシューティング

| 症状 | 原因と対処 |
|------|-----------|
| `/dev/ttyACM0` が無い | ドライバ未接続、または `ttyACM1` など別番号。`ls /dev/ttyACM*` で確認 |
| `Permission denied` | 権限不足。Step 4 の `dialout` グループ追加、または `sudo chmod 666` |
| 特定IDだけ応答なし | 配線・ID設定漏れ。Step 5 でそのサーボのIDを設定し直す |
| 全IDが応答なし | ボーレート不一致（`1000000`固定）、または外部電源の入れ忘れ |
| 手がガクガクする／おかしな姿勢 | 中立位置（MiddlePos）が未調整。Step 7 をやり直す |
| `read_present_position` で `TypeError` | 返り値はリスト。要素を取り出してから使う（Step 6 参照） |
| サーボが熱い | 過負荷。無理な姿勢を避け、使わないときはトルクをOFF（`write_torque_enable(id, 2)`） |

---

## まとめ

- Amazing Hand のソフト側は **uv + rustypot + numpy** だけで動く、非常にシンプルな構成
- 最初の関門は **サーボID(1〜8)の割り当て** と **中立位置キャリブレーション** の2つ
- `ping` による疎通確認を挟むと、ハード起因かソフト起因かの切り分けが楽

3Dプリントとオープンソースのおかげで、2万〜3万円台で表情豊かなロボットハンドを自分の手元で動かせます。ぜひ試してみてください。

### 参考リンク

- [Amazing Hand（公式リポジトリ）](https://github.com/pollen-robotics/AmazingHand)
- [rustypot（PyPI）](https://pypi.org/project/rustypot/)
- [uv（Astral）](https://github.com/astral-sh/uv)
