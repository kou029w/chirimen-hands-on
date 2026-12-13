---
marp: true
paginate: true
transition: fade 0.3s
title: Raspberry Pi Zero 版 CHIRIMEN ハンズオン (鳥取)
---

![bg](https://webiotmakers.github.io/static/images/2026/template/ogp.jpg)

<!-- _paginate: false -->

---

<!-- _class: dark title -->
<!-- _paginate: false -->
<!-- _footer: "![h:36](./assets/webdino-logo-wordmark.svg) ![h:24](./assets/cc-by.svg) © 2026 渡邉浩平 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)" -->

# Raspberry Pi Zero 版<br>CHIRIMEN ハンズオン

2026 年度 Web×IoT メイカーズチャレンジ PLUS in 鳥取
2026-12-12 / 12-13 日本海情報ビジネス専門学校 (米子市)

WebDINO Japan エンジニア [渡邉浩平](https://scrapbox.io/intro-to-web-dev/watanabe)

---

## プロフィール

![w:200](https://github.com/kou029w.png)

**<ruby>渡邉<rt>わたなべ</rt></ruby><ruby>浩平<rt>こうへい</rt></ruby>**
一般社団法人 WebDINO Japan エンジニア

1992 年生まれ。岡山県<ruby>総社市<rt>そうじゃし</rt></ruby>出身。鳥取大学工学部卒。
2019 年から WebDINO Japan で Web の仕事をしています。
コンピューターで OSS を使って遊ぶのが楽しいです。

---

![bg](./assets/overview.webp)

<!-- _paginate: false -->
<!-- NOTE: 10-20年前は難しいプログラミングが必要でしたが、今はJavaScriptから簡単に作れるようになりました。 -->
<!-- NOTE: 具体的にはWeb GPIO APIやWeb I2C APIと呼ばれるオープンな仕様に支えられているオープンソースソフトウェアです。 -->

---

<!-- _class: dark -->

## ハッカソンまでの 4 週間

<div class="road">
<div class="stop now"><i></i><time>12/12 (土)</time><b>講習会 1 日目</b><small>米子 / 動かす</small></div>
<div class="stop now"><i></i><time>12/13 (日)</time><b>講習会 2 日目</b><small>米子 / 選ぶ・考える</small></div>
<div class="stop"><i></i><time>約 4 週間</time><b>準備</b><small>チームで材料を集める</small></div>
<div class="stop"><i></i><time>1/9–10</time><b>ハッカソン</b><small>鳥取大学 鳥取キャンパス</small></div>
</div>

---

## 講習会のゴール

この 4 つを自分でつなげるようになる

<div class="fig">
<svg viewBox="-10 -10 1120 340" role="img" aria-label="入力から判断、判断から出力へ進み、判断と Web (データ)・AI (推論) が双方向にやりとりする関係図。入力・判断・出力を、3D プリンターで作ったケースなどが囲む">
<rect x="-8" y="0" width="846" height="320" rx="20" class="bx"/><text x="20" y="298" class="l">試作<tspan dx="16" font-size="21" font-weight="500">3D プリンターなど</tspan></text>
<path class="wire" d="M190 110H320M510 110H640M405 180V240H870M870 220H425V180"/>
<path class="flow" d="M190 110H320M510 110H640M405 180V240H870M870 220H425V180"/>
<g class="hex"><path d="M100 20l87 50v80l-87 50l-87-50v-80z" class="hx sky"/><text x="100" y="105">入力</text><text x="100" y="140" class="s">センサー</text></g>
<g class="hex"><path d="M415 20l87 50v80l-87 50l-87-50v-80z" class="hx sun"/><text x="415" y="105">判断</text><text x="415" y="140" class="s">JavaScript</text></g>
<g class="hex"><path d="M730 20l87 50v80l-87 50l-87-50v-80z" class="hx coral"/><text x="730" y="105">出力</text><text x="730" y="140" class="s">LED・モーター</text></g>
<g class="hex"><path d="M965 125l87 50v80l-87 50l-87-50v-80z" class="hx leaf" transform="translate(0 -10)"/><text x="965" y="196" class="s b">Web (データ)</text><text x="965" y="230" class="s b">AI (推論)</text></g>
</svg>
</div>

自由に組み合わせてみよう！

---

## Slack と資料

<div class="two center">
<div>

![h:270](./assets/qrcode_webiotmakerschallenge.slack.com.webp)

**連絡・質問**
https://webiotmakerschallenge.slack.com

</div>
<div>

![h:270](./assets/qrcode_chirimen.org.webp)

**CHIRIMEN チュートリアル**
https://chirimen.org/pizero/

</div>
</div>

困ったら手を挙げてください。

---

<!-- _class: dark chapter -->

# Day 1

<ul class="tl">
<li><time>13:00</time>オリエンテーション</li>
<li>座学 標準技術と OSS</li>
<li class="on"><b>① 光らせる</b> セットアップ・LED</li>
<li class="on"><b>② 読む</b> スイッチ・センサー</li>
<li class="on"><b>③ つなぐ</b> スマホから光らせる</li>
<li><time>17:30</time>終了</li>
</ul>

---

<!-- header: "**① 光らせる** ▸ ② 読む ▸ ③ つなぐ ▸ ④ 選ぶ ▸ ⑤ 考える" -->

<!-- _header: "" -->

## 用意するもの

![bg right:65%](https://chirimen.org/pizero/imgs/PartsList2.svg)

<!-- _footer: https://chirimen.org/pizero/chapter_2-1 -->

---

## Raspberry Pi Zero の起動

![h:300](https://chirimen.org/PiZeroWebSerialConsole/imgs/PiZeroW_OTG.JPG)

1. microSD カードを差し込む
1. 専用ケースに入れる (オプション)
1. パソコンと USB ケーブルで接続する (起動まで約 2 分)

---

## ターミナルに接続

https://chirimen.org/PiZeroWebSerialConsole/PiZeroWebSerialConsole.html

![bg right:30% 80%](./assets/qrcode_pizero-terminal.png)

1. **Chrome か Edge** で開く
2. [Connect and Login PiZero] を選択
3. [接続]

![h:170](https://d33wubrfki0l68.cloudfront.net/2521683e759f053b3a77eb7d91f3849f0711267b/84e41/pizero/imgs/serialdialog.png)

このような画面が出たら「接続」をクリック ✅

<!-- _footer: https://chirimen.org/pizero/chapter_2-2 -->

---

## Wi-Fi の設定

1. [wifi panel] > [SSID] [PASS PHRASE] を入力
2. [SET WiFi] を選択
3. [wifi Info] を選択して接続を確認

- 青字で <span style="color: blue">"Raspberry Pi's IP Address: \*\*\*"</span> が出たら OK ✅
- "Fail to connect chirimen.org." が出たら 1. からやり直す ❌

Pi Zero W の Wi-Fi は **2.4 GHz だけ**。5 GHz の SSID にはつながりません

---

## フリーズしたときは再起動

1. USB ケーブルを抜く (電源 OFF)
1. もう一度 USB ケーブルを接続して、約 2 分待つ
1. ターミナルの画面をリロード (`Ctrl`+`R`・`F5` キーなど)
1. [Connect and Login PiZero] > [接続]

<!-- _footer: https://chirimen.org/pizero/chapter_2-3 -->

---

<!-- _class: dark chapter -->
<!-- _header: "" -->

<div class="mark">1</div>

# 光らせる

GPIO の電圧を変えて LED を点滅させる

---

![](./assets/led-blink.excalidraw.svg)

---

## 回路の中で起きていること

<div class="fig">
<svg viewBox="0 0 1100 330" role="img" aria-label="GPIO26から抵抗、LEDを通ってGNDへ電流が流れる図">
<rect x="30" y="30" width="200" height="200" rx="14" class="board"/><text x="130" y="120" class="w">Pi Zero</text><text x="130" y="150" class="w s">3.3 V / 0 V</text>
<path class="wire" d="M230 70H900V190H230"/>
<path class="flow on2" d="M230 70H900V190H230"/>
<text x="290" y="50" class="s">GPIO 26</text><text x="280" y="225" class="s">GND</text>
<rect x="430" y="48" width="130" height="44" rx="10" fill="#f0dfb8" stroke="#343e46" stroke-width="3"/><g stroke-width="10"><path d="M452 49.5v41" stroke="#8b4513"/><path d="M476 49.5v41" stroke="#000"/><path d="M500 49.5v41" stroke="#d62828"/><path d="M538 49.5v41" stroke="#b8860b"/></g><text x="495" y="125" class="s">抵抗 1 kΩ</text>
<circle cx="900" cy="130" r="70" class="glow"/><circle cx="900" cy="130" r="32" class="bulb"/><text x="1010" y="137">LED</text><text x="965" y="85" class="s">＋ 長い足</text>
<path d="M60 310H200V260H360V310H520V260H680V310H840V260H1000V310H1080" class="sq"/><circle r="9" cx="60" cy="0" class="sqdot"/><text x="60" y="262" class="s">3.3V</text><text x="32" y="316" class="s">0V</text>
</svg>
</div>

赤色 LED の電圧を約 2 V とすると、電流は (3.3 − 2) ÷ 1000 ≒ **1.3 mA**
抵抗を忘れると電流が増えすぎて、LED や Pi を壊すことがあります

---

## プログラムを書く

[myApp] > [移動] > [Create New Text] > "hello.js" と入力

```js
import { requestGPIOAccess } from "node-web-gpio"; // ライブラリをインポート
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms)); // sleep 関数を定義

const gpioAccess = await requestGPIOAccess(); // GPIO を操作する
const port = gpioAccess.ports.get(26); // 26 番ポートを操作する

await port.export("out"); // ポートを出力モードに設定

while (true) {
  await port.write(1); // LED を点灯
  await sleep(1000); // 1000 ms (1 秒) 待機
  await port.write(0); // LED を消灯
  await sleep(1000);
}
```

コピー&ペースト > [Save] > `node hello.js` で実行 (止めるには `Ctrl`+`C`)

---

## 数字を変えてみよう

"hello.js" の `1000` を `200` に書き換える > [Save] > もう一度実行

<div class="leds">
<span><i class="led slow"></i><code>1000</code> ゆっくり</span>
<span class="arr">▶</span>
<span><i class="led fast"></i><code>200</code> 速い</span>
<span class="arr">▶</span>
<span><i class="led faster"></i><code>5</code> どう見える？</span>
</div>

<b class="ex">発展</b> 点灯 2 ms・消灯 8 ms にすると、明るさはどうなる？

<!-- NOTE: PWM (デューティ比) の話につなげる。JavaScript の sleep は正確ではないのでちらつく。 -->

---

## 動かないときは順番に切り分ける

<div class="steps">
<div class="step"><span class="num">1</span><span class="ttl">画面</span><span class="sub">エラーは出ている？<br>[Save] した？</span></div>
<span class="arr">▶</span>
<div class="step"><span class="num">2</span><span class="ttl">ピン</span><span class="sub">GPIO 26 と GND？<br>1 列ずれていない？</span></div>
<span class="arr">▶</span>
<div class="step"><span class="num">3</span><span class="ttl">向き</span><span class="sub">LED の長い足が<br>抵抗の側？</span></div>
<span class="arr">▶</span>
<div class="step"><span class="num">4</span><span class="ttl">交換</span><span class="sub">LED やワイヤーを<br>替えてみる</span></div>
</div>

**一度にひとつだけ**変える。配線を変えるときは USB ケーブルを抜く

---

<!-- _class: extra -->

## 発展: Arduino を触ったことがある人へ

| やること | Arduino | CHIRIMEN (JavaScript) |
| --- | --- | --- |
| 出力にする | `pinMode(26, OUTPUT)` | `await port.export("out")` |
| 光らせる | `digitalWrite(26, HIGH)` | `await port.write(1)` |
| 待つ | `delay(1000)` | `await sleep(1000)` |
| 繰り返す | `void loop() { }` | `while (true) { }` |

ちがいは `await` (**終わるまで待つ**) と、Web につなげやすいところ

---

<!-- _class: extra -->

## 発展: C を習った人のための JavaScript

| | C | JavaScript |
| --- | --- | --- |
| 変数 | `int n = 1;` | `let n = 1;` (変えないなら `const`) |
| 等しい | `a == b` | `a === b` |
| 表示 | `printf("%.1f\n", t);` | `console.log(t.toFixed(1));` |
| 文字に埋め込む | `sprintf(s, "%d ℃", n);` | `` `${n} ℃` `` |
| 関数を渡す | 関数ポインタ | `(e) => { … }` |

コンパイルは不要。保存して `node` で動かすだけ

---

## `await` を忘れると

<div class="fig">
<svg viewBox="0 0 1100 330" role="img" aria-label="awaitありは点灯と消灯を待ちながら繰り返し、なしは待たずに進む図">
<text x="20" y="40" class="l">await あり</text>
<rect x="20" y="60" width="190" height="60" rx="10" class="bx sun"/><text x="115" y="98" class="s">点灯</text>
<rect x="220" y="60" width="290" height="60" rx="10" class="bx"/><text x="365" y="98" class="s">1 秒待つ</text>
<rect x="520" y="60" width="190" height="60" rx="10" class="bx off"/><text x="615" y="98" class="s">消灯</text>
<rect x="720" y="60" width="290" height="60" rx="10" class="bx"/><text x="865" y="98" class="s">1 秒待つ</text>
<path d="M20 50V130" class="cursor slow"/>
<text x="20" y="200" class="l">await なし</text>
<rect x="20" y="220" width="40" height="60" class="bx sun"/><rect x="62" y="220" width="40" height="60" class="bx off"/><rect x="104" y="220" width="40" height="60" class="bx sun"/><rect x="146" y="220" width="40" height="60" class="bx off"/><rect x="188" y="220" width="40" height="60" class="bx sun"/><rect x="230" y="220" width="40" height="60" class="bx off"/><rect x="272" y="220" width="40" height="60" class="bx sun"/><rect x="314" y="220" width="40" height="60" class="bx off"/>
<text x="400" y="260" class="l s">待たずに次へ進む。点滅は見えず、プログラムが固まることも</text>
<path d="M20 210V290" class="cursor fast"/>
</svg>
</div>

`sleep` や `write` の前には `await` を書く

---

<!-- header: "① 光らせる ▸ **② 読む** ▸ ③ つなぐ ▸ ④ 選ぶ ▸ ⑤ 考える" -->
<!-- _class: dark chapter -->
<!-- _header: "" -->

<div class="mark">2</div>

# 読む

スイッチとセンサーの値をプログラムに入れる

---

## 見本の取り方 (これから何度も使う)

<div class="steps">
<div class="step"><span class="num">1</span><span class="ttl">探す</span><span class="sub">[CHIRIMEN Panel]<br>[Get Examples] で ID</span></div>
<span class="arr">▶</span>
<div class="step"><span class="num">2</span><span class="ttl">つなぐ</span><span class="sub">回路図のとおりに<br>配線する</span></div>
<span class="arr">▶</span>
<div class="step"><span class="num">3</span><span class="ttl">取る</span><span class="sub">[JS GET]<br>myApp に保存</span></div>
<span class="arr">▶</span>
<div class="step"><span class="num">4</span><span class="ttl">動かす</span><span class="sub"><code>node main-○○.js</code></span></div>
</div>

まず **動かす**。次に **1 か所だけ変える**
前のプログラムが動いていたら、先に `Ctrl`+`C` で止める

---

## スイッチ: 押すと 0、離すと 1

<div class="fig">
<svg viewBox="0 0 1100 360" role="img" aria-label="プルアップ抵抗とスイッチの回路。押すとGNDにつながり0になる">
<path class="wire" d="M300 50V90M300 150V240M300 190H560M300 310V340"/>
<text x="300" y="36" class="s">3.3 V</text>
<rect x="278" y="90" width="44" height="60" rx="8" fill="#d9b382" stroke="#343e46" stroke-width="3"/><text x="130" y="112" class="l s">プルアップ抵抗</text><text x="130" y="140" class="l s">(Pi の中にある)</text>
<circle cx="300" cy="240" r="8" class="dot"/><circle cx="300" cy="310" r="8" class="dot"/>
<path d="M300 310L350 245" class="lever"/><text x="375" y="285" class="l s">スイッチ</text><text x="300" y="358" class="s">GND (0 V)</text>
<rect x="560" y="150" width="190" height="80" rx="12" class="board"/><text x="655" y="200" class="w">GPIO 5</text>
<g class="v1"><text x="900" y="180" class="big">1</text><text x="900" y="230" class="s">離した (3.3 V)</text></g>
<g class="v0"><text x="900" y="180" class="big">0</text><text x="900" y="230" class="s">押した (0 V)</text></g>
</svg>
</div>

見本 `gpio-onchange`。押すまで 3.3 V に引き上げておくので、値がふらつきません

<!-- _footer: https://chirimen.org/pizero/chapter_4-3 -->

---

## やってみよう: 押している間だけ光る

LED (GPIO 26) とスイッチ (GPIO 5) を両方つなぐ

```js
import { requestGPIOAccess } from "node-web-gpio";

const gpioAccess = await requestGPIOAccess();
const sw = gpioAccess.ports.get(5);
const led = gpioAccess.ports.get(26);

await sw.export("in");
await led.export("out");

// 値が変わったときだけ呼ばれる
sw.onchange = async (e) => {
  await led.write(e.value === 0 ? 1 : 0);
};
```

<b class="ex">発展</b> 押すたびに点灯と消灯が切り替わるように変える

---

## I2C: 2 本の線を、みんなで使う

<div class="fig">
<svg viewBox="0 0 1100 350" role="img" aria-label="I2Cバスにアドレスの違うセンサーが3つつながり、0x44だけが返事をする図">
<rect x="20" y="90" width="180" height="150" rx="14" class="board"/><text x="110" y="160" class="w">Pi Zero</text><text x="110" y="192" class="w s">聞く側</text>
<path class="wire" d="M200 130H1050M200 190H1050M400 130V250M430 190V250M660 130V250M690 190V250M920 130V250M950 190V250"/>
<text x="225" y="118" class="l s">SDA (データ)</text><text x="225" y="220" class="l s">SCL (クロック)</text>
<g><rect x="330" y="250" width="170" height="80" rx="12" class="bx hit"/><text x="415" y="285" class="s">温湿度 SHT30</text><text x="415" y="317" class="s b">0x44</text></g>
<g><rect x="590" y="250" width="170" height="80" rx="12" class="bx"/><text x="675" y="285" class="s">明るさ BH1750</text><text x="675" y="317" class="s b">0x23</text></g>
<g><rect x="850" y="250" width="170" height="80" rx="12" class="bx"/><text x="935" y="285" class="s">距離 VL53L0X</text><text x="935" y="317" class="s b">0x29</text></g>
<circle cx="200" cy="130" r="13" class="pkt ask"/>
<g class="say1"><rect x="200" y="10" width="330" height="60" rx="14" class="bx sun"/><text x="365" y="48" class="s">0x44 さん、温度は？</text></g>
<g class="say2"><rect x="560" y="10" width="300" height="60" rx="14" class="bx sky"/><text x="710" y="48" class="s">0x44 です。21.3 ℃</text></g>
</svg>
</div>

住所 (**アドレス**) で呼び分けるので、同じアドレスの部品は一緒に使えません

<!-- _footer: https://chirimen.org/pizero/chapter_5-1 -->

---

## 温湿度センサーを動かす

![bg right:42% contain](https://chirimen.org/pizero/imgs/pizero_sht30.png)

1. 見本 ID: `sht30` の回路図どおりに配線
2. [i2c detect] を押す
   `44` が出たら OK ✅
   出なければ配線を見直す ❌
3. [JS GET] > 実行

```
node main-sht30.js
```

指であたためて、数字の変化を見る

<!-- _footer: https://chirimen.org/pizero/chapter_5-2 -->

---

## 温度で LED を光らせる

<div class="fig">
<svg viewBox="0 0 1100 300" role="img" aria-label="温度がしきい値を超えるとLEDが点灯するグラフ">
<path d="M80 20V260H860" class="axis"/><text x="60" y="290" class="l s">時間 →</text><text x="90" y="30" class="l s">温度</text>
<path d="M80 140H860" class="th"/><text x="100" y="128" class="l s">しきい値</text>
<path d="M80 230C200 225 260 210 330 160S450 60 540 60S680 130 730 180S820 225 860 228" class="curve" pathLength="1"/>
<circle cx="980" cy="130" r="80" class="glow temp"/><circle cx="980" cy="130" r="40" class="bulb temp"/><text x="980" y="250" class="s">LED</text>
</svg>
</div>

見本 `sht30_led` は **28 ℃** で光る設定。12 月は室温 ＋2 ℃ くらいに書き換える

```js
if (temperature > 28.0) { // ← ここを変える
```

<!-- _footer: https://chirimen.org/pizero/chapter_5-4 -->

---

<!-- _class: extra -->

## 発展: チカチカを止める

しきい値の近くでは、わずかな揺れで ON/OFF を繰り返す

<div class="fig">
<svg viewBox="0 0 1130 250" role="img" aria-label="しきい値が1つだと何度も切り替わり、2つだと1回で済む図">
<text x="130" y="30" class="l s">しきい値 1 つ</text><path d="M40 120H500" class="th"/><path d="M40 170L90 130L120 140L150 105L180 135L210 100L240 138L270 100L300 130L340 90L420 80L500 78" class="line"/><path d="M40 230H140V205H165V230H195V205H225V230H255V205H285V230H310V205H500" class="sq thin"/>
<text x="680" y="30" class="l s">しきい値 2 つ (ヒステリシス)</text><path d="M590 95H1050M590 145H1050" class="th"/><path d="M590 170L640 130L670 140L700 105L730 135L760 92L790 138L820 100L850 130L890 90L970 80L1050 78" class="line"/><path d="M590 230H760V205H1050" class="sq thin"/>
<text x="1060" y="102" class="l s">点ける</text><text x="1060" y="152" class="l s">消す</text>
</svg>
</div>

```js
if (temperature > 26) await gpioPort.write(1); // 点ける温度
else if (temperature < 25) await gpioPort.write(0); // 消す温度
```

---

<!-- _class: extra -->

## 発展: 届いた 6 バイトを計算する

<div class="fig">
<svg viewBox="0 0 1100 220" role="img" aria-label="SHT30から届く6バイト。先頭2バイトが温度、3バイト目がCRC、次の2バイトが湿度、最後がCRC">
<g class="by" style="--d:0"><rect x="30" y="40" width="150" height="80" rx="8" class="bx coral"/><text x="105" y="90">0x60</text></g>
<g class="by" style="--d:1"><rect x="200" y="40" width="150" height="80" rx="8" class="bx coral"/><text x="275" y="90">0xFD</text></g>
<g class="by" style="--d:2"><rect x="370" y="40" width="150" height="80" rx="8" class="bx off"/><text x="445" y="90">CRC</text></g>
<g class="by" style="--d:3"><rect x="540" y="40" width="150" height="80" rx="8" class="bx sky"/><text x="615" y="90">0x80</text></g>
<g class="by" style="--d:4"><rect x="710" y="40" width="150" height="80" rx="8" class="bx sky"/><text x="785" y="90">0x00</text></g>
<g class="by" style="--d:5"><rect x="880" y="40" width="150" height="80" rx="8" class="bx off"/><text x="955" y="90">CRC</text></g>
<text x="190" y="165" class="s">温度 (16 bit)</text><text x="700" y="165" class="s">湿度 (16 bit)</text>
</svg>
</div>

- 温度 = −45 + 175 × (値 ÷ 65535)　　湿度 = 100 × (値 ÷ 65535)
- `0x60FD` = 24829 なので、−45 + 175 × 24829 ÷ 65535 ≒ **21.3 ℃**

この計算は `readData()` がやってくれます。**データシート**を読めば、ライブラリのない部品も動かせます

---

<!-- header: "① 光らせる ▸ ② 読む ▸ **③ つなぐ** ▸ ④ 選ぶ ▸ ⑤ 考える" -->
<!-- _class: dark chapter -->
<!-- _header: "" -->

<div class="mark">3</div>

# つなぐ

スマホから LED を光らせる

---

## スマホから LED が光るまで

<div class="fig">
<svg viewBox="0 0 1100 310" role="img" aria-label="スマホから中継サーバーを通ってPi ZeroのLEDが光る図">
<path class="wire" d="M190 150H430M650 150H850"/>
<rect x="60" y="40" width="130" height="220" rx="20" class="board"/><rect x="74" y="64" width="102" height="160" rx="6" fill="#fff"/><rect x="86" y="120" width="78" height="46" rx="10" class="btn"/><text x="125" y="151" class="s b">ON</text><text x="125" y="300" class="s">スマホ / PC</text>
<path d="M460 200a50 50 0 0 1 10-98a75 75 0 0 1 142-6a55 55 0 0 1 12 104z" class="bx sky"/><text x="540" y="160" class="s">中継サーバー</text><text x="540" y="300" class="s">WebSocket</text>
<rect x="850" y="90" width="150" height="120" rx="14" class="board"/><text x="925" y="158" class="w s">Pi Zero</text><text x="925" y="300" class="s">main-remote_gpio_led.js</text>
<circle cx="1050" cy="90" r="46" class="glow net"/><circle cx="1050" cy="90" r="22" class="bulb net"/>
<circle cx="190" cy="150" r="15" class="pkt go"/>
</svg>
</div>

Pi もスマホも**自分からサーバーにつなぐ**ので、別々の Wi-Fi でも通信できます

<!-- _footer: https://chirimen.org/pizero/chapter_6 -->

---

<!-- _class: yellow -->

## そのままだと、全員の LED が光る

見本のチャンネル名は全員 `chirimenLED` で同じ

<div class="fig">
<svg viewBox="0 0 1100 315" role="img" aria-label="同じチャンネル名だと1人のボタンで全員のLEDが光る図">
<rect x="20" y="90" width="90" height="140" rx="14" class="board"/><rect x="34" y="140" width="62" height="40" rx="8" class="btn"/><text x="65" y="168" class="s b">ON</text>
<path class="wire" d="M110 160H300M470 160H560M560 40V270M560 40H640M560 155H640M560 270H640"/>
<path class="flow" d="M110 160H300M470 160H560M560 40V270M560 40H640M560 155H640M560 270H640"/>
<rect x="290" y="125" width="190" height="70" rx="12" class="bx"/><text x="385" y="168" class="s">chirimenLED</text>
<g><circle cx="670" cy="40" r="36" class="glow"/><circle cx="670" cy="40" r="18" class="bulb"/><text x="720" y="48" class="l s">わたし</text></g>
<g><circle cx="670" cy="155" r="36" class="glow"/><circle cx="670" cy="155" r="18" class="bulb"/><text x="720" y="163" class="l s">となりの人</text></g>
<g><circle cx="670" cy="270" r="36" class="glow"/><circle cx="670" cy="270" r="18" class="bulb"/><text x="720" y="272" class="l s">知らない人</text></g>
</svg>
</div>

Pi 側と PC 側の **両方**を、自分だけの同じ名前にする (英数字・本名は使わない)

```js
channel = await relay.subscribe("chirimenLED-yonago07"); // 例: 好きな言葉＋座席番号
```

---

## スマホから光らせる手順

配線は L チカと同じ (LED を GPIO 26 に)

1. 見本 ID: `remote_gpio_led` の [JS GET]
2. main-remote_gpio_led.js の **チャンネル名を変えて** [Save]
3. `node main-remote_gpio_led.js` を実行
4. 同じ行の [LiveCodes] を開き、[JS] タブの **チャンネル名も同じに**する
5. 右側の画面のボタンを押す。光ったら、上の共有アイコン > [QRコード] をスマホで読む

光らないときは、まず両方のチャンネル名が **1 文字もちがわないか** 見る

<!-- _footer: https://chirimen.org/pizero/chapter_6-3 -->

---

## やってみよう: 温度をスマホに送る

main-remote_gpio_led.js の **最後に**貼り付ける。PC 側はそのままで OK

```js
import { requestI2CAccess } from "node-web-i2c";
import SHT30 from "@chirimen/sht30";

const i2cAccess = await requestI2CAccess();
const sht30 = new SHT30(i2cAccess.ports.get(1), 0x44);
await sht30.init();

while (true) {
  const { temperature } = await sht30.readData();
  channel.send(`${temperature.toFixed(1)} ℃`); // スマホの画面に表示される
  await sleep(5000); // 5 秒ごと (送りすぎない)
}
```

この中継サーバーは誰でも使えるので、**秘密の情報は流さない**

---

## パソコンなしで動かす

<div class="steps">
<div class="step"><span class="ico">🖥️</span><span class="ttl">登録</span><span class="sub">[CHIRIMEN Panel]<br>[Resident App Conf.] で選ぶ</span></div>
<span class="arr">▶</span>
<div class="step"><span class="ico">⏻</span><span class="ttl">切る</span><span class="sub"><code>sudo shutdown -h now</code></span></div>
<span class="arr">▶</span>
<div class="step"><span class="ico">🔋</span><span class="ttl">バッテリーへ</span><span class="sub">電源を入れると<br>自動で動き出す</span></div>
</div>

作品を好きな場所に置けるようになります (常駐化)。解除は [STOP ALL APPS]

<!-- _footer: https://chirimen.org/pizero/chapter_7 -->

---

<!-- _class: yellow -->

## Day 1 のまとめ

<div class="steps">
<div class="step in"><span class="ico">🌡️</span><span class="ttl">読む</span><span class="sub">スイッチ・センサー</span></div>
<span class="arr">▶</span>
<div class="step mid"><span class="ico">❓</span><span class="ttl">もし〜なら</span><span class="sub">しきい値で判断する</span></div>
<span class="arr">▶</span>
<div class="step net"><span class="ico">📡</span><span class="ttl">つなぐ</span><span class="sub">スマホと通信する</span></div>
<span class="arr">▶</span>
<div class="step out"><span class="ico">💡</span><span class="ttl">動かす</span><span class="sub">LED</span></div>
</div>

明日は、これを使って **だれのために何を作るか** を考えます

---

<!-- header: "" -->
<!-- _class: dark chapter -->

# Day 2

<ul class="tl">
<li><time>10:00</time>Day 1 のまとめ</li>
<li class="on"><b>④ 選ぶ</b> 好きな部品を試す・AI に書いてもらう</li>
<li><time>11:20</time>片付け・チーム分け発表</li>
<li class="on"><b>⑤ 考える</b> テーマと作品の条件</li>
<li><time>13:00</time>アイデアワークショップ・チーム作戦タイム</li>
<li><time>17:00</time>終了</li>
</ul>

---

<!-- _header: "" -->
<!-- _class: yellow -->

## Day 1 のまとめ

<div class="steps">
<div class="step in"><span class="ico">🌡️</span><span class="ttl">読む</span><span class="sub">スイッチ・センサー</span></div>
<span class="arr">▶</span>
<div class="step mid"><span class="ico">❓</span><span class="ttl">もし〜なら</span><span class="sub">しきい値で判断する</span></div>
<span class="arr">▶</span>
<div class="step net"><span class="ico">📡</span><span class="ttl">つなぐ</span><span class="sub">スマホと通信する</span></div>
<span class="arr">▶</span>
<div class="step out"><span class="ico">💡</span><span class="ttl">動かす</span><span class="sub">LED</span></div>
</div>

今日は、これを使って **だれのために何を作るか** を考えます

---

<!-- header: "① 光らせる ▸ ② 読む ▸ ③ つなぐ ▸ **④ 選ぶ** ▸ ⑤ 考える" -->
<!-- _class: dark chapter -->
<!-- _header: "" -->

<div class="mark">4</div>

# 選ぶ

応用センサーキットから、気になる部品を動かす

---

## 何を試す？

<div class="cards">
<div><b>🤖 動かす</b><span>サーボモーター <code>pca9685</code></span><span>DC モーター <code>hbridge1</code></span><span>スマホで走らせる <code>remote_hbridge1</code></span></div>
<div><b>🌱 はかる</b><span>明るさ <code>bh1750</code></span><span>距離 <code>vl53l0x</code></span><span>土の水分・水位 <code>ads1x15</code></span></div>
<div><b>🌈 見せる</b><span>カラー LED <code>neopixel-i2c</code></span><span>温度の分布 <code>amg8833</code></span></div>
<div><b>🚶 気づく</b><span>人の動き <code>gpio-onchange</code></span><span>表面の温度 <code>mlx90614</code></span></div>
</div>

見本を動かす → **数字を 1 つ変える** → LED や温度と組み合わせる

キットはみんなで共有 / [使い方](https://chirimen.org/pizero/chapter_8-1)

---

<!-- _backgroundImage: url("./assets/partslist-overview.webp") -->
<!-- _backgroundSize: contain -->
<!-- _backgroundPosition: right -->
<!-- _backgroundColor: "#fafaf8" -->
<!-- _header: "" -->
<!-- _footer: 一覧を拡大して見る<br>https://chirimen.org/partslist -->

---

## ロボットも「読む・判断・動かす」の繰り返し

<div class="fig">
<svg viewBox="0 0 1100 300" role="img" aria-label="距離センサーで近づくものを見つけ、サーボモーターの腕が上がる図">
<rect x="40" y="180" width="150" height="90" rx="12" class="board"/><text x="115" y="234" class="w s">距離センサー</text>
<path d="M200 190a60 60 0 0 1 0 70M225 170a95 95 0 0 1 0 110M250 150a130 130 0 0 1 0 150" class="wave"/>
<text x="330" y="230" class="robotobj">🐗</text>
<path class="wire" d="M115 180V100H560"/><path class="flow" d="M115 180V100H560"/>
<rect x="430" y="60" width="200" height="80" rx="12" class="bx sun"/><text x="530" y="108" class="s">30 cm 未満なら</text>
<path class="wire" d="M630 100H850V180"/><path class="flow" d="M630 100H850V180"/>
<rect x="790" y="190" width="130" height="80" rx="12" class="board"/><text x="855" y="238" class="w s">サーボ</text>
<path d="M855 195L1000 195" class="arm"/>
</svg>
</div>

モーターは GPIO に**直接つながない** (電流が足りず、Pi を壊すことがある)
サーボは PCA9685、DC モーターは MX1508 などのドライバーを間に入れる

---

## 配線: ワイヤー 9 本で組む

<div class="fig wiring">
<svg viewBox="0 0 1200 640" role="img" aria-label="配線図。左に縦向きの Raspberry Pi Zero、中央にミニブレッドボード、右に PCA9685 とサーボ、ブレッドボードの上に距離センサー VL53L0X。ワイヤーは Pi から 5 本、距離センサーから 4 本">
<rect x="20" y="22" width="246" height="596" rx="24" fill="#1f7a43"/>
<circle cx="48" cy="50" r="14" fill="#d8c27a"/><circle cx="48" cy="50" r="8" fill="#f1efe8"/>
<circle cx="238" cy="50" r="14" fill="#d8c27a"/><circle cx="238" cy="50" r="8" fill="#f1efe8"/>
<circle cx="48" cy="590" r="14" fill="#d8c27a"/><circle cx="48" cy="590" r="8" fill="#f1efe8"/>
<circle cx="238" cy="590" r="14" fill="#d8c27a"/><circle cx="238" cy="590" r="8" fill="#f1efe8"/>
<rect x="90" y="16" width="100" height="44" rx="4" fill="#b9bcc0" stroke="#8d9094" stroke-width="2"/>
<text x="140" y="46" style="font-size:16px;font-weight:700;fill:#555;text-anchor:middle" >SD</text>
<rect x="10" y="122" width="34" height="66" rx="4" fill="#b9bcc0" stroke="#8d9094" stroke-width="2"/>
<rect x="10" y="362" width="34" height="56" rx="4" fill="#b9bcc0" stroke="#8d9094" stroke-width="2"/>
<rect x="10" y="472" width="34" height="56" rx="4" fill="#b9bcc0" stroke="#8d9094" stroke-width="2"/>
<rect x="90" y="252" width="90" height="90" rx="4" fill="#2b2b2b"/>
<rect x="90" y="588" width="100" height="24" rx="3" fill="#e8e2c8"/>
<text x="130" y="477" style="font-size:20px;font-weight:700;fill:#fff;text-anchor:middle" transform="rotate(-90 130 477)">Raspberry Pi Zero</text>
<rect x="204" y="99.0" width="46" height="442" fill="#1b1b1b"/>
<rect x="212" y="107.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="107.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="129.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="129.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="151.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="151.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="173.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="173.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="195.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="195.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="217.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="217.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="239.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="239.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="261.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="261.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="283.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="283.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="305.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="305.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="327.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="327.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="349.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="349.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="371.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="371.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="393.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="393.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="415.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="415.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="437.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="437.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="459.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="459.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="481.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="481.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="503.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="503.0" width="8" height="8" fill="#d8c27a"/>
<rect x="212" y="525.0" width="8" height="8" fill="#d8c27a"/>
<rect x="234" y="525.0" width="8" height="8" fill="#d8c27a"/>
<rect x="209" y="104.0" width="14" height="14" fill="none" stroke="#fff" stroke-width="2"/>
<text x="198" y="117.0" style="font-size:15px;font-weight:700;fill:#fff;text-anchor:end" >①3.3V ②5V</text>
<text x="198" y="139.0" style="font-size:15px;font-weight:700;fill:#fff;text-anchor:end" >③SDA</text>
<text x="198" y="161.0" style="font-size:15px;font-weight:700;fill:#fff;text-anchor:end" >⑤SCL ⑥GND</text>
<rect x="370" y="150" width="290" height="410" rx="10" fill="#fafaf7" stroke="#d6d2c4" stroke-width="3"/>
<rect x="508.0" y="160" width="14" height="390" rx="4" fill="#e9e6dc"/>
<rect x="528.0" y="300" width="110" height="20" rx="6" fill="#f3eed9"/>
<rect x="528.0" y="322" width="110" height="20" rx="6" fill="#f3eed9"/>
<rect x="528.0" y="344" width="110" height="20" rx="6" fill="#f3eed9"/>
<rect x="528.0" y="366" width="110" height="20" rx="6" fill="#f3eed9"/>
<rect x="528.0" y="388" width="110" height="20" rx="6" fill="#f3eed9"/>
<rect x="528.0" y="410" width="110" height="20" rx="6" fill="#f3eed9"/>
<rect x="398" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="174" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="196" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="218" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="240" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="262" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="284" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="306" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="328" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="350" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="372" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="394" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="416" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="438" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="460" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="482" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="504" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="398" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="420" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="442" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="464" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="486" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="535.0" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="557.0" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="579.0" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="601.0" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<rect x="623.0" y="526" width="8" height="8" rx="1" fill="#6f6b62"/>
<text x="515.0" y="590" style="font-size:18px;font-weight:500;fill:#343e46;text-anchor:middle" >ミニブレッドボード</text>
<rect x="690" y="244" width="510" height="240" rx="12" fill="#1f5fae"/>
<circle cx="712" cy="266" r="11" fill="#d8c27a"/><circle cx="712" cy="266" r="7" fill="#f1efe8"/>
<circle cx="1178" cy="266" r="11" fill="#d8c27a"/><circle cx="1178" cy="266" r="7" fill="#f1efe8"/>
<circle cx="712" cy="462" r="11" fill="#d8c27a"/><circle cx="712" cy="462" r="7" fill="#f1efe8"/>
<circle cx="1178" cy="462" r="11" fill="#d8c27a"/><circle cx="1178" cy="462" r="7" fill="#f1efe8"/>
<rect x="627.0" y="307" width="77.0" height="6" fill="#d8c27a"/>
<circle cx="704" cy="310" r="6" fill="#d8c27a"/>
<text x="718" y="316" style="font-size:14px;font-weight:700;fill:#fff;text-anchor:start" >GND</text>
<rect x="627.0" y="329" width="77.0" height="6" fill="#d8c27a"/>
<circle cx="704" cy="332" r="6" fill="#d8c27a"/>
<text x="718" y="338" style="font-size:14px;font-weight:700;fill:#fff;text-anchor:start" >OE</text>
<rect x="627.0" y="351" width="77.0" height="6" fill="#d8c27a"/>
<circle cx="704" cy="354" r="6" fill="#d8c27a"/>
<text x="718" y="360" style="font-size:14px;font-weight:700;fill:#fff;text-anchor:start" >SCL</text>
<rect x="627.0" y="373" width="77.0" height="6" fill="#d8c27a"/>
<circle cx="704" cy="376" r="6" fill="#d8c27a"/>
<text x="718" y="382" style="font-size:14px;font-weight:700;fill:#fff;text-anchor:start" >SDA</text>
<rect x="627.0" y="395" width="77.0" height="6" fill="#d8c27a"/>
<circle cx="704" cy="398" r="6" fill="#d8c27a"/>
<text x="718" y="404" style="font-size:14px;font-weight:700;fill:#fff;text-anchor:start" >VCC</text>
<rect x="627.0" y="417" width="77.0" height="6" fill="#d8c27a"/>
<circle cx="704" cy="420" r="6" fill="#d8c27a"/>
<text x="718" y="426" style="font-size:14px;font-weight:700;fill:#fff;text-anchor:start" >V+</text>
<rect x="664" y="299" width="20" height="132" fill="#1b1b1b"/>
<circle cx="810" cy="288" r="28" fill="#2a2a2a" stroke="#777" stroke-width="3"/>
<rect x="905" y="256" width="64" height="44" rx="3" fill="#3aa655"/>
<circle cx="921" cy="278" r="9" fill="#9bc9a6"/><circle cx="953" cy="278" r="9" fill="#9bc9a6"/>
<rect x="890" y="316" width="96" height="40" rx="3" fill="#202020"/>
<text x="938" y="341" style="font-size:13px;font-weight:700;fill:#ddd;text-anchor:middle" >PCA9685</text>
<rect x="1020" y="260" width="12" height="22" fill="#e9e6dc"/>
<rect x="1038" y="260" width="12" height="22" fill="#e9e6dc"/>
<rect x="1056" y="260" width="12" height="22" fill="#e9e6dc"/>
<rect x="1074" y="260" width="12" height="22" fill="#e9e6dc"/>
<rect x="1092" y="260" width="12" height="22" fill="#e9e6dc"/>
<rect x="1110" y="260" width="12" height="22" fill="#e9e6dc"/>
<rect x="766" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="773" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="766" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="773" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="766" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="773" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="776" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >0</text>
<rect x="788" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="795" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="788" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="795" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="788" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="795" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="798" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >1</text>
<rect x="810" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="817" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="810" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="817" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="810" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="817" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="820" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >2</text>
<rect x="832" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="839" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="832" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="839" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="832" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="839" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="842" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >3</text>
<rect x="860" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="867" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="860" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="867" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="860" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="867" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="870" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >4</text>
<rect x="882" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="889" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="882" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="889" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="882" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="889" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="892" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >5</text>
<rect x="904" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="911" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="904" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="911" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="904" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="911" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="914" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >6</text>
<rect x="926" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="933" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="926" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="933" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="926" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="933" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="936" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >7</text>
<rect x="978" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="985" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="978" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="985" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="978" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="985" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="988" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >8</text>
<rect x="1000" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="1007" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="1000" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="1007" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="1000" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="1007" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="1010" y="404" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >9</text>
<rect x="1022" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="1029" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="1022" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="1029" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="1022" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="1029" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="1032" y="404" style="font-size:11px;font-weight:700;fill:#fff;text-anchor:middle" >10</text>
<rect x="1044" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="1051" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="1044" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="1051" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="1044" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="1051" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="1054" y="404" style="font-size:11px;font-weight:700;fill:#fff;text-anchor:middle" >11</text>
<rect x="1072" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="1079" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="1072" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="1079" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="1072" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="1079" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="1082" y="404" style="font-size:11px;font-weight:700;fill:#fff;text-anchor:middle" >12</text>
<rect x="1094" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="1101" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="1094" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="1101" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="1094" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="1101" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="1104" y="404" style="font-size:11px;font-weight:700;fill:#fff;text-anchor:middle" >13</text>
<rect x="1116" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="1123" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="1116" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="1123" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="1116" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="1123" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="1126" y="404" style="font-size:11px;font-weight:700;fill:#fff;text-anchor:middle" >14</text>
<rect x="1138" y="410" width="20" height="20" fill="#f2c230"/>
<rect x="1145" y="417" width="6" height="6" fill="#d8c27a"/>
<rect x="1138" y="432" width="20" height="20" fill="#e0524a"/>
<rect x="1145" y="439" width="6" height="6" fill="#d8c27a"/>
<rect x="1138" y="454" width="20" height="20" fill="#1b1b1b"/>
<rect x="1145" y="461" width="6" height="6" fill="#d8c27a"/>
<text x="1148" y="404" style="font-size:11px;font-weight:700;fill:#fff;text-anchor:middle" >15</text>
<text x="962.0" y="424" style="font-size:10px;font-weight:700;fill:#fff;text-anchor:middle" >PWM</text>
<text x="962.0" y="446" style="font-size:10px;font-weight:700;fill:#fff;text-anchor:middle" >V+</text>
<text x="962.0" y="468" style="font-size:10px;font-weight:700;fill:#fff;text-anchor:middle" >GND</text>
<path d="M776 420 H758 V484 C758 565 750 585 790 585" fill="none" stroke="#f08a24" stroke-width="5" stroke-linejoin="round"/>
<circle cx="776" cy="420" r="5" fill="#f08a24" stroke="#fff" stroke-width="1.5"/>
<path d="M776 442 H752 V484 C752 565 750 591 790 591" fill="none" stroke="#d23a2c" stroke-width="5" stroke-linejoin="round"/>
<circle cx="776" cy="442" r="5" fill="#d23a2c" stroke="#fff" stroke-width="1.5"/>
<path d="M776 464 H746 V484 C746 565 750 597 790 597" fill="none" stroke="#6b3d22" stroke-width="5" stroke-linejoin="round"/>
<circle cx="776" cy="464" r="5" fill="#6b3d22" stroke="#fff" stroke-width="1.5"/>
<rect x="763" y="407" width="26" height="70" rx="4" fill="none" stroke="#fff" stroke-width="2.5" stroke-dasharray="5 3"/>
<rect x="805" y="555" width="140" height="18" rx="4" fill="#1d6fd1"/>
<rect x="790" y="565" width="170" height="60" rx="6" fill="#1d6fd1"/>
<circle cx="930" cy="565" r="16" fill="#e8e8e8"/>
<rect x="860" y="557" width="80" height="16" rx="8" fill="#fff" stroke="#bbb" stroke-width="2"/>
<text x="860" y="607" style="font-size:18px;font-weight:700;fill:#fff;text-anchor:middle" >サーボ</text>
<text x="980" y="607" style="font-size:15px;font-weight:500;fill:#343e46;text-anchor:start" >茶色が GND (黒) 側</text>
<rect x="420" y="10" width="180" height="110" rx="10" fill="#3b3a8f"/>
<circle cx="438" cy="30" r="9" fill="#d8c27a"/><circle cx="438" cy="30" r="5" fill="#f1efe8"/>
<circle cx="582" cy="30" r="9" fill="#d8c27a"/><circle cx="582" cy="30" r="5" fill="#f1efe8"/>
<rect x="486.0" y="26" width="48" height="28" rx="3" fill="#111"/>
<circle cx="500.0" cy="40" r="5" fill="#555"/><circle cx="520.0" cy="40" r="5" fill="#555"/>
<rect x="446.0" y="96" width="20" height="20" fill="#1b1b1b"/>
<rect x="452.0" y="102" width="8" height="8" fill="#d8c27a"/>
<text x="456.0" y="86" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >VIN</text>
<rect x="482.0" y="96" width="20" height="20" fill="#1b1b1b"/>
<rect x="488.0" y="102" width="8" height="8" fill="#d8c27a"/>
<text x="492.0" y="86" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >GND</text>
<rect x="518.0" y="96" width="20" height="20" fill="#1b1b1b"/>
<rect x="524.0" y="102" width="8" height="8" fill="#d8c27a"/>
<text x="528.0" y="86" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >SCL</text>
<rect x="554.0" y="96" width="20" height="20" fill="#1b1b1b"/>
<rect x="560.0" y="102" width="8" height="8" fill="#d8c27a"/>
<text x="564.0" y="86" style="font-size:13px;font-weight:700;fill:#fff;text-anchor:middle" >SDA</text>
<text x="616" y="60" style="font-size:17px;font-weight:500;fill:#343e46;text-anchor:start" >距離センサー</text>
<text x="616" y="84" style="font-size:17px;font-weight:500;fill:#343e46;text-anchor:start" >VL53L0X</text>
<path d="M238 111.0 C388 111.0 369.0 420 539.0 420" fill="none" stroke="rgba(0,0,0,.35)" stroke-width="11" stroke-linecap="round"/>
<path d="M238 111.0 C388 111.0 369.0 420 539.0 420" fill="none" stroke="#f08a24" stroke-width="7" stroke-linecap="round"/>
<rect x="229" y="102.0" width="18" height="18" rx="2" fill="#111" stroke="#f08a24" stroke-width="3"/>
<circle cx="539.0" cy="420" r="6" fill="#f08a24" stroke="#111" stroke-width="2"/>
<path d="M216 111.0 C366 111.0 369.0 398 539.0 398" fill="none" stroke="rgba(0,0,0,.35)" stroke-width="11" stroke-linecap="round"/>
<path d="M216 111.0 C366 111.0 369.0 398 539.0 398" fill="none" stroke="#e0482f" stroke-width="7" stroke-linecap="round"/>
<rect x="207" y="102.0" width="18" height="18" rx="2" fill="#111" stroke="#e0482f" stroke-width="3"/>
<circle cx="539.0" cy="398" r="6" fill="#e0482f" stroke="#111" stroke-width="2"/>
<path d="M216 133.0 C366 133.0 369.0 376 539.0 376" fill="none" stroke="rgba(0,0,0,.35)" stroke-width="11" stroke-linecap="round"/>
<path d="M216 133.0 C366 133.0 369.0 376 539.0 376" fill="none" stroke="#2e9d4f" stroke-width="7" stroke-linecap="round"/>
<rect x="207" y="124.0" width="18" height="18" rx="2" fill="#111" stroke="#2e9d4f" stroke-width="3"/>
<circle cx="539.0" cy="376" r="6" fill="#2e9d4f" stroke="#111" stroke-width="2"/>
<path d="M216 155.0 C366 155.0 369.0 354 539.0 354" fill="none" stroke="rgba(0,0,0,.35)" stroke-width="11" stroke-linecap="round"/>
<path d="M216 155.0 C366 155.0 369.0 354 539.0 354" fill="none" stroke="#e5b400" stroke-width="7" stroke-linecap="round"/>
<rect x="207" y="146.0" width="18" height="18" rx="2" fill="#111" stroke="#e5b400" stroke-width="3"/>
<circle cx="539.0" cy="354" r="6" fill="#e5b400" stroke="#111" stroke-width="2"/>
<path d="M238 155.0 C388 155.0 369.0 310 539.0 310" fill="none" stroke="rgba(0,0,0,.35)" stroke-width="11" stroke-linecap="round"/>
<path d="M238 155.0 C388 155.0 369.0 310 539.0 310" fill="none" stroke="#262626" stroke-width="7" stroke-linecap="round"/>
<rect x="229" y="146.0" width="18" height="18" rx="2" fill="#111" stroke="#262626" stroke-width="3"/>
<circle cx="539.0" cy="310" r="6" fill="#262626" stroke="#111" stroke-width="2"/>
<path d="M456.0 106 C456.0 166 561.0 278 561.0 398" fill="none" stroke="rgba(0,0,0,.35)" stroke-width="11" stroke-linecap="round"/>
<path d="M456.0 106 C456.0 166 561.0 278 561.0 398" fill="none" stroke="#e0482f" stroke-width="7" stroke-linecap="round"/>
<rect x="447.0" y="97" width="18" height="18" rx="2" fill="#111" stroke="#e0482f" stroke-width="3"/>
<circle cx="561.0" cy="398" r="6" fill="#e0482f" stroke="#111" stroke-width="2"/>
<path d="M564.0 106 C564.0 156 583.0 266 583.0 376" fill="none" stroke="rgba(0,0,0,.35)" stroke-width="11" stroke-linecap="round"/>
<path d="M564.0 106 C564.0 156 583.0 266 583.0 376" fill="none" stroke="#2e9d4f" stroke-width="7" stroke-linecap="round"/>
<rect x="555.0" y="97" width="18" height="18" rx="2" fill="#111" stroke="#2e9d4f" stroke-width="3"/>
<circle cx="583.0" cy="376" r="6" fill="#2e9d4f" stroke="#111" stroke-width="2"/>
<path d="M528.0 106 C528.0 146 605.0 254 605.0 354" fill="none" stroke="rgba(0,0,0,.35)" stroke-width="11" stroke-linecap="round"/>
<path d="M528.0 106 C528.0 146 605.0 254 605.0 354" fill="none" stroke="#e5b400" stroke-width="7" stroke-linecap="round"/>
<rect x="519.0" y="97" width="18" height="18" rx="2" fill="#111" stroke="#e5b400" stroke-width="3"/>
<circle cx="605.0" cy="354" r="6" fill="#e5b400" stroke="#111" stroke-width="2"/>
<path d="M492.0 106 C492.0 136 605.0 220 605.0 310" fill="none" stroke="rgba(0,0,0,.35)" stroke-width="11" stroke-linecap="round"/>
<path d="M492.0 106 C492.0 136 605.0 220 605.0 310" fill="none" stroke="#262626" stroke-width="7" stroke-linecap="round"/>
<rect x="483.0" y="97" width="18" height="18" rx="2" fill="#111" stroke="#262626" stroke-width="3"/>
<circle cx="605.0" cy="310" r="6" fill="#262626" stroke="#111" stroke-width="2"/>
</svg>
</div>

**PCA9685 はブレッドボードに直接挿す**。Pi から 5 本、センサーから 4 本

---

## やってみよう: 近づいたら腕が動く

配線は前のページ。サーボは PCA9685 の 0 番に挿す

```js
import { requestI2CAccess } from "node-web-i2c";
import VL53L0X from "@chirimen/vl53l0x";
import PCA9685 from "@chirimen/pca9685";
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const i2cAccess = await requestI2CAccess();
const port = i2cAccess.ports.get(1);
const distance = new VL53L0X(port, 0x29);
const servo = new PCA9685(port, 0x40);
await distance.init();
await servo.init(0.001, 0.002, 30);
while (true) {
  const mm = await distance.getRange();
  await servo.setServo(0, mm < 300 ? 30 : -30); // 30 cm 未満で腕を上げる
  await sleep(200);
}
```

---

## AI に書いてもらう

<div class="two">
<div class="chat">
<p class="me">温度センサーで LED を光らせて</p>
<p class="ai">部品もピンも分からないので、想像で書きますね</p>
<p class="me good"><b>GitHub の chirimen-oh/chirimen-deepwiki を読んで</b>、Raspberry Pi Zero の CHIRIMEN (Node.js)。<b>SHT30</b> の温度が <b>28 度</b>を超えたら <b>GPIO 26</b> の LED を点滅させて</p>
<p class="ai">コードはこちらです。(まず動かして確かめよう)</p>
</div>
<div>

**型番・ピン番号・数字**を書く

[DeepWiki](https://deepwiki.com/chirimen-oh/chirimen-deepwiki) に聞く


- エラーは全文を貼る
- 配線は自分の目で確かめる
- 人に**説明できる**コードだけ残す

</div>
</div>

<!-- _footer: https://chirimen.org/pizero/using-ai-assistant -->

---

## AI プロバイダー一覧

1. [DeepWiki](https://deepwiki.com/chirimen-oh/chirimen-deepwiki)
2. [Gemini](https://www.google.com/search?udm=50&q=GitHub%20%E3%81%AE%20chirimen-oh%2Fchirimen-deepwiki%20%E3%82%92%E8%AA%AD%E3%82%93%E3%81%A7%E3%80%81Raspberry%20Pi%20Zero%20%E3%81%AE%20CHIRIMEN%20%28Node.js%29%20%E3%81%A7%E3%80%81SHT30%20%E3%81%AE%E6%B8%A9%E5%BA%A6%E3%81%8C%2028%20%E5%BA%A6%E3%82%92%E8%B6%85%E3%81%88%E3%81%9F%E3%82%89%20GPIO%2026%20%E3%81%AE%20LED%20%E3%82%92%E7%82%B9%E6%BB%85%E3%81%95%E3%81%9B%E3%82%8B%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E6%9B%B8%E3%81%84%E3%81%A6)
3. [ChatGPT](https://chatgpt.com/?hints=search&q=GitHub%20%E3%81%AE%20chirimen-oh%2Fchirimen-deepwiki%20%E3%82%92%E8%AA%AD%E3%82%93%E3%81%A7%E3%80%81Raspberry%20Pi%20Zero%20%E3%81%AE%20CHIRIMEN%20%28Node.js%29%20%E3%81%A7%E3%80%81SHT30%20%E3%81%AE%E6%B8%A9%E5%BA%A6%E3%81%8C%2028%20%E5%BA%A6%E3%82%92%E8%B6%85%E3%81%88%E3%81%9F%E3%82%89%20GPIO%2026%20%E3%81%AE%20LED%20%E3%82%92%E7%82%B9%E6%BB%85%E3%81%95%E3%81%9B%E3%82%8B%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E6%9B%B8%E3%81%84%E3%81%A6)
4. [Brave](https://search.brave.com/ask?q=GitHub%20%E3%81%AE%20chirimen-oh%2Fchirimen-deepwiki%20%E3%82%92%E8%AA%AD%E3%82%93%E3%81%A7%E3%80%81Raspberry%20Pi%20Zero%20%E3%81%AE%20CHIRIMEN%20%28Node.js%29%20%E3%81%A7%E3%80%81SHT30%20%E3%81%AE%E6%B8%A9%E5%BA%A6%E3%81%8C%2028%20%E5%BA%A6%E3%82%92%E8%B6%85%E3%81%88%E3%81%9F%E3%82%89%20GPIO%2026%20%E3%81%AE%20LED%20%E3%82%92%E7%82%B9%E6%BB%85%E3%81%95%E3%81%9B%E3%82%8B%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E6%9B%B8%E3%81%84%E3%81%A6)

<small class="note">※ [Claude](https://claude.ai/new?q=GitHub%20%E3%81%AE%20chirimen-oh%2Fchirimen-deepwiki%20%E3%82%92%E8%AA%AD%E3%82%93%E3%81%A7%E3%80%81Raspberry%20Pi%20Zero%20%E3%81%AE%20CHIRIMEN%20%28Node.js%29%20%E3%81%A7%E3%80%81SHT30%20%E3%81%AE%E6%B8%A9%E5%BA%A6%E3%81%8C%2028%20%E5%BA%A6%E3%82%92%E8%B6%85%E3%81%88%E3%81%9F%E3%82%89%20GPIO%2026%20%E3%81%AE%20LED%20%E3%82%92%E7%82%B9%E6%BB%85%E3%81%95%E3%81%9B%E3%82%8B%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E6%9B%B8%E3%81%84%E3%81%A6) はログインすれば使える</small>

---

<!-- header: "" -->
<!-- _class: yellow -->

## 片付けの前に: 大事なこと

- テーマは **Web×IoT で鳥取の課題を解決！** (AI・ロボティクスも活用)
- 作品の条件は 4 つ: **Web 標準技術・CHIRIMEN・モノを作る・無線でつながる**
- 材料費は 1 チーム **25,000 円 (税込) まで**。**12/20 ごろまでに注文**、レシートか領収書を残す
- 書いたコードは、機材を返す前にパソコンへ保存

このあと、片付けをしてからチーム分けを発表します

---

## ⚠ 片付け

借りた機材を返却しましょう

![bg right:48%](./assets/pizero.webp)

- Raspberry Pi・USB ケーブル
- SD カード (抜き忘れに注意)
- 応用センサーキットの中身

**返す前に** 自分で書いたコードをコピーして、パソコンに保存する

---

<!-- header: "① 光らせる ▸ ② 読む ▸ ③ つなぐ ▸ ④ 選ぶ ▸ **⑤ 考える**" -->
<!-- _class: dark chapter -->
<!-- _header: "" -->

<div class="mark">5</div>

# 考える

テーマと条件を確かめて、午後のワークショップで作るものを決める

---

<!-- _class: yellow chapter -->

テーマ

# Web×IoT で<br>鳥取の課題を解決！

AI・ロボティクスも活用してみよう！

---

## 作品の条件と審査基準

<div class="two">
<div>

**条件** (4 つとも必要)

- Web 標準技術を使う
- CHIRIMEN をどこかで使う
- ハードウェア (モノ) を作る
- 無線でネットワークとつながる

</div>
<div>

**審査基準**

- ソフト・ハードの実装力
- アイデアの独創性、ユースケースの有用性
- デモや作品の完成度
- チームワーク

</div>
</div>

昨日の「③ つなぐ」を作品に入れれば、Web・CHIRIMEN・無線の 3 つを満たせます

---

## 鳥取の先輩たちの作品

<div class="works">
<figure><img src="https://webiotmakers.github.io/static/images/2025/tottori/team-f.webp" alt=""><figcaption><b>まもるくん</b> 2025 最優秀賞<small>災害時にペットの位置と体調を知らせる首輪</small></figcaption></figure>
<figure><img src="https://webiotmakers.github.io/static/images/2024/tottori/team-g.webp" alt=""><figcaption><b>カメラのキタ◯ラ 案山子 style</b> 2024 最優秀賞<small>遠隔操作で害獣を見張るかかし</small></figcaption></figure>
<figure><img src="https://webiotmakers.github.io/static/images/2023/tottori/team-b.webp" alt=""><figcaption><b>次、止まります。</b> 2023<small>バスに乗りたい人がいることを運転手に伝える</small></figcaption></figure>
</div>

ほかの作品 https://webiotmakers.github.io/gallery/

---

<!-- _class: dark -->

## ハッカソンまでにやること

<div class="road">
<div class="stop now"><i></i><time>今日</time><b>決める</b><small>だれの困りごと？<br>最初に動かす 1 つは？</small></div>
<div class="stop"><i></i><time>〜12/20 ごろ</time><b>買う</b><small>年末年始は配送が遅い<br><strong>早めに注文</strong></small></div>
<div class="stop"><i></i><time>年末年始</time><b>試す</b><small>届いた部品を確かめる<br>Slack で相談</small></div>
<div class="stop"><i></i><time>1/9–10</time><b>作る</b><small>鳥取大学に集合<br>2 日目に発表</small></div>
</div>

材料費は 1 チーム **25,000 円 (税込) まで**。レシートか領収書を必ず残す
[材料を買うときのヒント](https://gist.github.com/elie-j/8a27e7a65a40371e0cda5754ce0a063d)

---

<!-- header: "" -->

## 配布プリント・リンク

- [アイデアシート](./print/worksheet.pdf) (A4 両面) / [早見表](./print/cheatsheet.pdf) (A4 両面) / [部品の一覧](./print/parts.pdf) (A4 横)
- おまけ: [ペーパーランプの型紙](./print/paper-lamp.pdf) (A4)
- [CHIRIMEN チュートリアル](https://chirimen.org/pizero/) / [対応デバイスの一覧](https://chirimen.org/partslist)
- JavaScript が初めての人: [JavaScript 1 DAY 講習会資料](https://tutorial.chirimen.org/js/) / [Web 開発入門](https://kou029w.github.io/intro-to-web-dev/)

---

## 過去の資料

- [2026 年度 安来高校版](/chirimen-hands-on/2026/yasugi/)
- [2026 年度 秋田版](/chirimen-hands-on/2026/akita/)
- [2026 年度 岡山版](/chirimen-hands-on/2026/okayama/)
- [2025 年度 徳島版](/chirimen-hands-on/2025/tokushima/)
- [2025 年度 三重版](/chirimen-hands-on/2025/mie/)
- [2023 年度 岡山版](/chirimen-hands-on/2023/okayama/)
- [2022 年度 東京版](/chirimen-hands-on/2022/tokyo/)
- [2022 年度 岡山版](/chirimen-hands-on/2022/okayama/)
- [2022 年度 愛媛版](/chirimen-hands-on/2022/ehime/)

---

## フィードバック

[このスライドを編集する](https://github.com/kou029w/chirimen-hands-on/edit/main/README.md) / [問題を報告する](https://github.com/kou029w/chirimen-hands-on/issues/new)

![h:28](./assets/cc-by.svg)

<small class="tm">© 2026 渡邉浩平 / この資料は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) で利用できます (ロゴ・イベントの写真を除く)</small>
<small class="tm">WebDINO のロゴは一般社団法人 WebDINO Japan の登録商標です (商標登録第 6056882 号)</small>

<script type="module">
document.querySelectorAll("a").forEach(function (a) {
  Object.assign(a, {
    target: "_blank",
    rel: "noreferrer",
  });
});
</script>

<style>
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap");

/* 配色は https://webiotmakers.github.io/2026/ に合わせる */
:root {
  --sand: #f1efe8;
  --ink: #343e46;
  --dark: #262626;
  --yellow: #f5ce52;
  --blue: #0095dd;
  --link: #085c99;
  --sky: #a9d8f2;
  --leaf: #b5dcae;
  --coral: #f6a98b;
}

section {
  font-family: "Noto Sans JP", sans-serif;
  color: var(--ink);
  background: linear-gradient(90deg, var(--yellow) 0 1rem, transparent 1rem), var(--sand);
  padding: 2rem 2.2rem 2rem 3rem;
}

section.yellow { background: var(--yellow); }

section.dark {
  color: #eee;
  background:
    linear-gradient(90deg, var(--yellow) 0 1rem, transparent 1rem),
    url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="90" height="90"><path d="M45 36v18M36 45h18" stroke="%23444" stroke-width="4"/></svg>'),
    var(--dark);
}

h1 { font-size: 2.4rem; line-height: 1.3; }
h2 { font-size: 1.6rem; line-height: 1.3; }
section :is(h1, h2) { color: inherit; border: 0; margin: 0 0 0.6rem; }
section h2 { border-bottom: 0.2rem solid var(--yellow); padding-bottom: 0.2rem; width: fit-content; }
section.yellow h2 { border-color: var(--ink); }
section.dark :is(h1, h2) { color: var(--yellow); }
section.dark h2 { border-color: #fff; }

p, li { font-size: 1rem; }
li { margin: 0.1rem 0; }
a, a:visited { color: var(--link); }
section.dark a { color: #40afff; }

section strong { background: linear-gradient(transparent 62%, rgba(245, 206, 82, 0.75) 62%); padding: 0 0.15rem; }
section.yellow strong { background: linear-gradient(transparent 62%, rgba(255, 255, 255, 0.75) 62%); }
section.dark footer { color: #bbb; }
section.dark strong { color: var(--yellow); background: none; }

section code { background: #fff; border-radius: 0.25rem; padding: 0.05rem 0.35rem; color: var(--ink); }
section pre { background: #fff; border: 0; border-left: 0.35rem solid var(--yellow); border-radius: 0.28rem; font-size: 0.72rem; line-height: 1.4; padding: 0.6rem 0.9rem; margin: 0.4rem 0; }
section.yellow pre { border-color: var(--ink); }
section pre code { padding: 0; }
section table { font-size: 0.9rem; }
section :is(th, td) { background: #fff; border-color: #d9d5c8; }
section th { background: var(--ink); color: #fff; }

footer { left: 3rem; font-size: 0.5rem; }
footer img { vertical-align: middle; margin-right: 0.5rem; }
section::after { font-size: 0.55rem; color: inherit; }

/* 現在地 (右上) */
header { left: auto; right: 1.2rem; top: 0.5rem; font-size: 0.5rem; color: rgba(52, 62, 70, 0.6); }
section header strong { color: var(--ink) !important; background: var(--yellow) !important; border-radius: 0.28rem; padding: 0.1rem 0.5rem; }

header { white-space: nowrap; }
section.dark header { color: #bbb; }
section.yellow header { color: var(--ink); }
section.yellow header strong { background: #fff !important; }

/* 発展 (飛ばしてよい) */
section.extra { background: linear-gradient(90deg, var(--blue) 0 1rem, transparent 1rem), #e8f1f6; }
section.extra h2 { border-color: var(--blue); }
.ex { background: var(--blue); color: #fff; border-radius: 0.28rem; padding: 0.05rem 0.5rem; margin-right: 0.3rem; }

/* 表紙・章扉 */
section.title footer { color: var(--ink); background: #fff; padding: 0.3rem 0.8rem; border-radius: 0.28rem; right: auto; }
section.title footer a { color: var(--link); }
section.title h1 { font-size: 2.8rem; }
section.chapter { align-items: center; text-align: center; }
section.chapter header { display: none; }
section.chapter h1 { font-size: 3rem; margin: 0.3rem auto; }

.mark {
  display: grid;
  place-items: center;
  width: 7rem;
  height: 8rem;
  margin: 0 auto;
  clip-path: polygon(50% 0, 100% 25%, 100% 75%, 50% 100%, 0 75%, 0 25%);
  background: var(--yellow);
  color: var(--ink);
  font-size: 4rem;
  font-weight: 700;
  animation: pulse 3s ease-in-out infinite;
}

/* 時間割 */
.tl { list-style: none; margin: 0.6rem auto; padding: 0; width: 70%; text-align: left; }
.tl li { margin: 0.35rem 0; padding: 0.15rem 0.8rem; border-left: 0.35rem solid #666; background: rgba(255, 255, 255, 0.06); }
.tl li.on { border-color: var(--yellow); }
.tl time { display: inline-block; width: 4rem; font-weight: 700; color: var(--yellow); }

/* 横長の年表 (公式サイトの Step の線) */
.road { display: flex; margin: 1.5rem 0; position: relative; }
.road::before { content: ""; position: absolute; left: 0; right: 0; top: 0.55rem; height: 0.15rem; background: var(--yellow); }
.road::after { content: ""; position: absolute; top: 0.35rem; left: 0; width: 0.55rem; height: 0.55rem; border-radius: 50%; background: #fff; box-shadow: 0 0 1rem 0.3rem var(--yellow); animation: travel 8s linear infinite; }
.stop { flex: 1; display: flex; flex-direction: column; gap: 0.2rem; padding-right: 0.8rem; }
.stop i { width: 1.2rem; height: 1.2rem; border-radius: 50%; border: 0.25rem solid var(--yellow); background: var(--dark); z-index: 1; }
.stop.now i { background: #fff; }
.stop time { color: var(--yellow); font-weight: 700; margin-top: 0.4rem; }
.stop b { font-size: 1.15rem; }
.stop small { font-size: 0.75rem; line-height: 1.5; }

/* 2 段組み */
.two { display: grid; grid-template-columns: 1fr 1fr; gap: 1.2rem; align-items: start; }
.two.center { text-align: center; }
.two.center a { font-size: 0.85rem; }
.two > div > p { margin: 0.3rem 0; overflow-wrap: anywhere; }

/* カード */
.steps { display: flex; align-items: stretch; gap: 0.5rem; margin: 0.8rem 0; }
.step { flex: 1; display: flex; flex-direction: column; align-items: center; gap: 0.25rem; padding: 0.7rem 0.4rem; border-top: 0.4rem solid var(--yellow); border-radius: 0.28rem; background: #fff; text-align: center; }
.step.in { border-color: var(--sky); }
.step.out { border-color: var(--coral); }
.step.net { border-color: var(--leaf); }
.yellow .step.mid { border-color: var(--ink); }
.step .num { display: grid; place-items: center; width: 2rem; height: 2.2rem; clip-path: polygon(50% 0, 100% 25%, 100% 75%, 50% 100%, 0 75%, 0 25%); background: var(--yellow); font-weight: 700; }
.step .ico { font-size: 1.8rem; line-height: 1.2; }
.step .ttl { font-size: 1.15rem; font-weight: 700; }
.step .sub { font-size: 0.75rem; line-height: 1.5; }
.arr { align-self: center; justify-self: center; color: var(--ink); animation: nudge 1.6s ease-in-out infinite; }

.cards { display: grid; grid-template-columns: 1fr 1fr; gap: 0.7rem; margin: 0.6rem 0; }
.cards.five { grid-template-columns: repeat(5, 1fr); }
.cards > div { background: #fff; border-radius: 0.28rem; border-left: 0.35rem solid var(--yellow); padding: 0.5rem 0.8rem; display: flex; flex-direction: column; }
.cards.five > div { border-left: 0; border-top: 0.35rem solid var(--yellow); padding: 0.6rem; }
.cards b { font-size: 1.05rem; }
.cards.five b { font-size: 0.85rem; margin-bottom: 0.3rem; }
.cards span { font-size: 0.8rem; }
.cards.five span { font-size: 0.7rem; }

.works { display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.8rem; }
.works figure { margin: 0; background: #fff; border-radius: 0.28rem; overflow: hidden; }
.works img { width: 100%; height: 9rem; object-fit: cover; display: block; }
.works figcaption { padding: 0.4rem 0.6rem; font-size: 0.65rem; }
.works b { display: block; font-size: 0.8rem; }
.works small { display: block; font-size: 0.65rem; }

.bubble { width: fit-content; margin: 0.4rem 0 0.8rem; padding: 0.6rem 1rem; border: 0.18rem solid var(--yellow); border-radius: 0.8rem; background: #fff; font-size: 1.1rem; font-weight: 700; }
.bubble small { display: block; font-size: 0.75rem; font-weight: 400; }
.wish { margin: 0.3rem 0; }
.tm { display: block; font-size: 0.5rem; opacity: 0.8; }
.note { display: block; font-size: 0.65rem; }

.chat p { font-size: 0.75rem; margin: 0.35rem 0; padding: 0.45rem 0.8rem; border-radius: 0.6rem; width: fit-content; max-width: 88%; line-height: 1.5; }
.chat .me { background: var(--sky); margin-left: auto; }
.chat .good { background: var(--yellow); }
.chat .ai { background: #fff; }

/* LED の点滅 */
.leds { display: flex; align-items: center; gap: 1rem; margin: 1.2rem 0; }
.leds > span { display: flex; align-items: center; gap: 0.4rem; }
.led { width: 1.6rem; height: 1.6rem; border-radius: 50%; background: #ff4b3e; box-shadow: 0 0 1rem #ff4b3e; }
.led.slow { animation: blink 2s steps(1) infinite; }
.led.fast { animation: blink 0.4s steps(1) infinite; }
.led.faster { background: #c94d43; }

/* ぐるぐる回す図 */
.loop { display: grid; grid-template: "a ab b" auto "da hub bc" 2rem "d cd c" auto / 1fr 3rem 1fr; gap: 0.25rem; width: 85%; margin: 0.5rem auto; }
.loop .node { padding: 0.5rem; border: 0.18rem solid var(--yellow); border-radius: 0.28rem; background: #fff; text-align: center; animation: spot 8s linear infinite; animation-delay: calc(var(--i) * 2s); }
.loop .node b { display: block; font-size: 1.1rem; }
.loop .node small { font-size: 0.7rem; }

/* 図 (SVG) */
.fig { margin: 0.3rem 0; }
.fig svg { display: block; width: 100%; max-height: 13rem; overflow: visible; }
.fig.wiring svg { max-height: 460px; }
.fig text { font-size: 26px; font-weight: 700; fill: var(--ink); text-anchor: middle; }
.fig text.l { text-anchor: start; }
.fig text.s { font-size: 21px; font-weight: 500; }
.fig text.b { font-weight: 700; }
.fig text.w { fill: #fff; }
.fig text.big { font-size: 110px; }
.fig .wire { fill: none; stroke: var(--ink); stroke-width: 5; }
.fig .flow { fill: none; stroke: #ffb300; stroke-width: 7; stroke-linecap: round; stroke-dasharray: 2 26; animation: flow 1s linear infinite; }
.yellow .fig .flow { stroke: #fff; }
.fig .flow.on2 { animation: flow 1s linear infinite, half 2s steps(1) infinite; }
.fig .board { fill: var(--ink); }
.fig .bx { fill: #fff; stroke: var(--ink); stroke-width: 3; }
.fig .sun { fill: var(--yellow); }
.fig .sky { fill: var(--sky); }
.fig .leaf { fill: var(--leaf); }
.fig .coral { fill: var(--coral); }
.fig .off { fill: #cfcabc; }
.fig .hx { stroke: var(--ink); stroke-width: 4; }
.fig .dot { fill: var(--ink); }
.fig .btn { fill: var(--yellow); animation: press 3s infinite; transform-box: fill-box; transform-origin: center; }
.fig .bulb { fill: #ff4b3e; stroke: var(--ink); stroke-width: 3; }
.fig .glow { fill: #ff4b3e; opacity: 0.35; animation: half35 2s steps(1) infinite; }
.fig .sq, .fig .line { fill: none; stroke: var(--link); stroke-width: 5; }
.fig .sq.thin { stroke: #e0482f; stroke-width: 4; }
.fig .sqdot { display: none; }
.fig .axis { fill: none; stroke: var(--ink); stroke-width: 4; }
.fig .th { fill: none; stroke: #e0482f; stroke-width: 3; stroke-dasharray: 10 8; }
.fig .curve { fill: none; stroke: var(--link); stroke-width: 7; stroke-dasharray: 1; animation: draw 6s linear infinite; }
.fig .glow.temp { animation: temp35 6s steps(1) infinite; }
.fig .bulb.temp { animation: temp 6s steps(1) infinite; }
.fig .cursor { stroke: #e0482f; stroke-width: 6; }
.fig .cursor.slow { animation: run 4s linear infinite; }
.fig .cursor.fast { animation: run2 0.5s linear infinite; }
.fig .lever { stroke: var(--link); stroke-width: 8; stroke-linecap: round; transform-origin: 300px 310px; animation: lever 4s infinite; }
.fig .v1 { animation: half 4s steps(1) infinite; }
.fig .v0 { opacity: 0; animation: later 4s steps(1) infinite; }
.fig .pkt { fill: #e0482f; }
.fig .pkt.ask { animation: ask 6s linear infinite; }
.fig .hit { animation: hit 6s steps(1) infinite; }
.fig .say1 { animation: half 6s steps(1) infinite; }
.fig .say2 { animation: later 6s steps(1) infinite; }
.fig .by { animation: hop 3s ease-in-out calc(var(--d) * 0.25s) infinite; }
.fig .pkt.go { animation: go 3s linear infinite; }
.fig .glow.net { animation: net35 3s steps(1) infinite; }
.fig .bulb.net { animation: net 3s steps(1) infinite; }
.fig .wave { fill: none; stroke: var(--blue); stroke-width: 5; animation: half 1s infinite alternate; }
.fig .robotobj { font-size: 70px; animation: boar 4s ease-in-out infinite; }
.fig .arm { stroke: var(--yellow); stroke-width: 22; stroke-linecap: round; transform-origin: 855px 195px; animation: arm 4s ease-in-out infinite; }

@keyframes flow { to { stroke-dashoffset: -28; } }
@keyframes half { 50%, 100% { opacity: 0; } }
@keyframes later { 0% { opacity: 0; } 50%, 100% { opacity: 1; } }
@keyframes hop { 10% { transform: translateY(-14px); } 20%, 100% { transform: none; } }
@keyframes half35 { 50%, 100% { opacity: 0; } }
@keyframes blink { 50% { opacity: 0.15; box-shadow: none; } }
@keyframes pulse { 50% { transform: scale(1.06); } }
@keyframes nudge { 50% { transform: translateX(0.2rem); } }
@keyframes travel { from { left: 0; } to { left: 100%; } }
@keyframes spot { 0%, 30%, 100% { background: #fff; } 4%, 24% { background: var(--yellow); } }
@keyframes draw { from { stroke-dashoffset: 1; } 90%, 100% { stroke-dashoffset: 0; } }
@keyframes temp { 0%, 100% { fill: #8a4a45; } 34% { fill: #ff4b3e; } 74% { fill: #8a4a45; } }
@keyframes temp35 { 0%, 100% { opacity: 0; } 34% { opacity: 0.35; } 74% { opacity: 0; } }
@keyframes run { to { transform: translateX(990px); } }
@keyframes run2 { to { transform: translateX(334px); } }
@keyframes lever { 0%, 48% { transform: rotate(0); } 52%, 98% { transform: rotate(-37deg); } }
@keyframes press { 8% { transform: scale(0.85); } 16% { transform: none; } }
@keyframes ask { 0% { transform: none; } 24%, 50% { transform: translateX(200px); } 74%, 100% { transform: none; } }
@keyframes hit { 24% { fill: var(--yellow); } 74% { fill: #fff; } }
@keyframes go { 0%, 12% { transform: none; opacity: 1; } 60% { transform: translateX(660px); opacity: 1; } 61%, 100% { transform: translateX(660px); opacity: 0; } }
@keyframes net { 0%, 60% { fill: #8a4a45; } 61%, 100% { fill: #ff4b3e; } }
@keyframes net35 { 0% { opacity: 0; } 61%, 100% { opacity: 0.4; } }
@keyframes boar { 0%, 100% { transform: translateX(90px); } 50% { transform: none; } }
@keyframes arm { 0%, 30%, 80%, 100% { transform: none; } 50%, 60% { transform: rotate(-60deg); } }

@media (prefers-reduced-motion: reduce) {
  section *, section::before { animation: none !important; }
}
</style>
