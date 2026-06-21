> **注意**
> ⚠️ このページは現在作成中です

# kaniwriter とは
<img src="https://github.com/user-attachments/assets/e4bd59d5-d784-43b9-9a00-1cd27f7d8aa3" width="400" />

kaniwriterは、ブラウザからマイクロコンピュータ(マイコン) に mruby プログラムを書き込むことのできるツールです。

kaniwriterそのものの使用にあたっては、対応するブラウザのみあれば特別な準備は不要です。

### 対応するブラウザ

- [Google Chorme](https://www.google.com/chrome/)
- [Microsoft Edge](https://www.microsoft.com/ja-jp/edge)
- [Mozilla Firefox](https://www.firefox.com/ja/)


# kaniwriter の使い方
## 関連する各種ツール

kaniwriter はプログラムをマイコンに書き込むツールで、プログラム自体は別のツールを用いて作成します。

kaniwriter が想定している代表的な2つのツールをここでは紹介します

### smt
<img width="400" src="https://github.com/user-attachments/assets/059a728a-70c2-4a01-8a60-f2bee1fb8561" />

松江高専が開発しているビジュアルプログラミングツールです。

プログラミングが初めての方向けに作成され、直感的でわかりやすいUIからmrubyプログラムを作成することができます。

- [使い方](https://www.shimane-oss.org/kani-robo/pdf/KANIROBOT_pg_tool-2025_20250925.pdf)

## VSCode( + 拡張機能)
<img width="400" src="https://github.com/user-attachments/assets/9db51b64-69d6-44f4-b3ae-8dfdc01f21b4" />

VSCodeはプログラムを作成できる無料のエディターツールです。

VSCodeで作成したプログラムを、専用の拡張機能を用いてkaniwriterで書き込めるようにします。

- [VSCode](https://code.visualstudio.com/)
- [拡張機能](https://marketplace.visualstudio.com/items?itemName=poporonnet.kaniwriter-vscode)

## 書き込むことのできるマイコン
kaniwriterがプログラムを書き込めるマイコンは現在3種類あります

| RBoard | ESP32 | Raspberry Pi Pico (RP2040) |
|--------|--------|--------|
| <img width="174" height="166" alt="Rboard" src="https://github.com/user-attachments/assets/ba290c4b-8397-4080-b873-5d2e56efa72a" /> |<img width="178" height="166" alt="ESP32" src="https://github.com/user-attachments/assets/50e77013-8e8f-4887-9348-dca7a8c548ae" /> | <img width="180" height="180" alt="rp2040" src="https://github.com/user-attachments/assets/35e164a7-d9a0-47de-b36d-123bcffa1302" /> |


## kaniwriter でプログラムを書き込む

ここでは、smtやVSCodeからkaniwriterを開いたところから説明します。

### プログラムを書き込む準備

まず、kaniwriterの左上部分を確認してください

kaniwriterは、ページを開いた時点で "コンパイル" という準備を行います。

もし失敗した場合は、エラーに応じて成功するよう対処してください

| 成功 | 失敗 (書き込むプログラムが見つからない) | 失敗 (プログラムが間違っている) |
|--------|--------|--------|
| <img width="242" height="128" alt="image" src="https://github.com/user-attachments/assets/216e78c9-99f1-4661-9a84-be2c18bb6df5" /> |<img width="248" height="182" alt="image" src="https://github.com/user-attachments/assets/0d6af7d9-1063-40eb-8093-860de580fd2a" /> | <img width="246" height="185" alt="image" src="https://github.com/user-attachments/assets/366b79d7-183e-4137-801b-a6451bc4e3a8" /> |
|  | smt または VSCodeに戻り、再度実行を行ってください | プログラムの修正を行い、再度実行してください。 <br/> "エラーの詳細を見る"から詳細を確認できます |

### 書き込むマイコンを選ぶ

"書き込みターゲットを選択" をクリックし、プログラムを書き込むマイコンを選択してください。

一度選ぶと、次にkaniwriterを開いと時に同じマイコンがあらかじめ選択されています。

| <img width="273" height="89" alt="image" src="https://github.com/user-attachments/assets/ef361ddb-2ee9-4c7e-948b-c05d34df3891" /> |  <img width="636" height="330" alt="image" src="https://github.com/user-attachments/assets/fe07bf86-9255-4d0b-937b-d500469ee50b" /> |
|--------|--------|

### マイコンと接続

kaniwriterを開いているPCとマイコンを、USBで接続してください。

接続できたら、青い"接続"ボタンをクリックします。

<img width="492" height="125" alt="image" src="https://github.com/user-attachments/assets/6fa0010c-d1fe-491d-9667-9649589f9160" />


開いた画面から、接続しているマイコンを選択し、"接続"をクリックしてください。

<img width="535" height="494" alt="image" src="https://github.com/user-attachments/assets/57711115-ac48-4e5a-9be6-d464cb85a201" />

もしここで右下に "ポートを取得できませんでした"と表示された場合、再度接続を試みてください。

適切に接続できると、画面に緑文字で `> try to enter command mode...` と表示されます。

<img width="388" height="480" alt="image" src="https://github.com/user-attachments/assets/0b20319d-7534-488c-90fc-735188ecb61f" />

この状態で接続しているマイコンのリセットボタンを押すと以下のように表示され、最終的に `+OK mruby/c` と表示されると、プログラムを書き込む準備が整います。

<img width="614" height="607" alt="image" src="https://github.com/user-attachments/assets/683d7bc4-4f16-40f4-a8cd-9ab2cae99de0" />

## プログラムの書き込み＆実行

"書き込み" ボタンが有効になっているので、クリックしてプログラムを書き込んでください。

<img width="514" height="148" alt="image" src="https://github.com/user-attachments/assets/ea67d7da-3ee6-4320-b7a7-652a7e16f154" />

ボタンを押して, `+DONE` と表示されたら書き込み完了です。 そのまま実行ボタンをクリックしてプログラムを動かしてみてください！

<img width="271" height="236" alt="image" src="https://github.com/user-attachments/assets/112ec860-0bca-4343-8640-be90786f8551" />

実行後の様子。 "Hello World"を表示するプログラムを書き込んだ例。

<img width="526" height="91" alt="image" src="https://github.com/user-attachments/assets/95cfddee-9cf2-4f27-9e01-e92c3feaf704" />

