# Siv3D: AIコーディングの二歩目

## はじめに

今年はClaude Codeを使ったAIコーディングに挑戦して、
最初は以下のような手順で進めていた。
(1) AIが実装
(2) Visual Studio からビルド・実行
(3) エラーはコピペでAIに報告

「ビルドボタンを押すだけ」「コピペで伝達するだけ」のような雑用をさせられており、
想像していたAI開発の形になっていない。

AIが自走するためにもう一歩試したことをこの記事に書いてみる。

## 環境
* OS: Windows 11
* Siv3D: v0.6.16
* AI: Claude Code
* シェル: Git Bash
* ビルド: MSBuild
  * Visual Studio 2022 同梱
* デバッガ: WinDbg
  * `winget install Microsoft.WinDbg`
* その他の前提
  * `Game` という名前でソリューションをリポジトリのルート直下に作成
  * Visual Studioの起動は不要、Claude Codeを動かすターミナルがあればOK
  * 記事中のスクリプトは実際に使っているものより簡略化している

## ビルドをAIに渡す
> * Visual Studio を開かずにビルドしたい
> * ビルドエラーをコピペなしでAIに伝えたい

ビルド用のツールとビルドエラーを確認する方法をAIに渡す。
全てskillに書くこともできるが、権限管理や作業漏れ防止がしやすいのでスクリプトにまとめる。
```bash:build.sh
#!/bin/bash
set -euo pipefail
REPO_ROOT=$(git rev-parse --show-toplevel)

# （略）Resource.rc の更新

VSWHERE="C:/Program Files (x86)/Microsoft Visual Studio/Installer/vswhere.exe"
MSBUILD=$("$VSWHERE" -latest -requires Microsoft.Component.MSBuild -find "MSBuild\**\Bin\MSBuild.exe" | tr -d '\r' | head -1)

mkdir -p "$REPO_ROOT/logs"
"$MSBUILD" "$REPO_ROOT/Game/Game.sln" -p:Configuration=Debug -p:Platform=x64 -m -v:minimal -nologo \
  -fl "-flp:logfile=$REPO_ROOT/logs/build.log;verbosity=detailed;encoding=utf-8"

echo "Build SUCCEEDED"
```

MSBuildを探して実行。
定型作業もここに書けば漏れなく作業ができ、トークンも節約できる。
例）画像や音声アセットを[Resource.rc](https://siv3d.github.io/ja-jp/tutorial3/resource/#5721-windows)に追記する

これをCLAUDE.mdや実装用skillなどに教えておく。
実装後のビルドを自動化でき、エラーが出ればAIが拾って調査や修正までしてくれる。

```md:SKILL.md
実装後は `./tools/build.sh` を使ってビルドする。
ビルドエラーが発生した場合は修正して再ビルド。
調査に詳細が必要な場合は logs/build.log を確認
```

v0.8のリリース後、AIがv0.6とv0.8の書き方を混同してもビルド時に気づいて自動で修正されるはず。

## テストプレイ時の例外をAIに渡す
> * 実行時に例外が起きたら自動でAIの調査が始まるようにしたい
> * Visual Studio を開かずデバッガを使えるようにしたい

### cdbを使った調査

Visual Studio同梱のデバッガにコマンドライン版はないらしいので、
同じMicrosoft製の **cdb**（WinDbg のコマンドライン版）を使ってみる。

https://learn.microsoft.com/ja-jp/windows-hardware/drivers/debugger/cdb-command-line-options

cdbコマンドでデバッグ実行し、例外が発生したらダンプを保存するスクリプトを作る。
今回は例外の検知だけに使うので、細かくブレークポイントを配置するようなことはしない。
```bash:testplay.sh
#!/bin/bash
set -euo pipefail

REPO_ROOT=$(git rev-parse --show-toplevel)
EXE="$REPO_ROOT/Game/App/Game(debug).exe"
PDB_DIR="$REPO_ROOT/Game/Intermediate/Game/Debug"
LOG_DIR="$REPO_ROOT/logs"
DUMP="$LOG_DIR/crash.dmp"

mkdir -p "$LOG_DIR"
rm -f "$DUMP"

CONFIG=$(mktemp)
trap 'rm -f "$CONFIG"' EXIT
ON_CRASH=".lastevent; .dump /ma /o $DUMP; q"

cat > "$CONFIG" <<EOF
sxi out
sxi ld
sxe -c "$ON_CRASH" av
sxe -c "$ON_CRASH" dz
sxe -c "$ON_CRASH" bpe
sxe -c "$ON_CRASH" eh
sxe -c "$ON_CRASH" -c2 "$ON_CRASH" sbo
sxe -c "$ON_CRASH" sov
sxe -c "$ON_CRASH" ii
sxe -c "$ON_CRASH" *
g
q
EOF

cdbX64.exe -G -y "$PDB_DIR;srv*" -cf "$(cygpath -m "$CONFIG")" "$EXE" 2>&1 | iconv -f CP932 -t UTF-8

if [[ -f "$DUMP" ]]; then
  echo "ERROR: ダンプ: $DUMP"
  exit 1
fi
echo "OK"
```

次にダンプを使った原因調査用のスクリプトを作る。
```bash:read-dump.sh
#!/bin/bash
set -euo pipefail

REPO_ROOT=$(git rev-parse --show-toplevel)
DUMP="$REPO_ROOT/logs/crash.dmp"
PDB_DIR="$REPO_ROOT/Game/Intermediate/Game/Debug"

run_cdb() {
  cdbX64.exe -z "$DUMP" -y "$PDB_DIR;srv*" -c ".lines -e; .echo @@@; $1; q" < /dev/null 2>&1 \
    | iconv -f CP932 -t UTF-8 | sed -n '/^@@@/,$p' | sed '1d; /^quit:/d; /NatVis script/d'
}

if [[ $# -gt 0 ]]; then
  run_cdb "$1"
  exit 0
fi

RECORD=$(run_cdb ".exr -1")
echo "$RECORD"

# 例外メッセージ（dx の書式指定子で文字コードを指定する）
E='@$exr_param1'
if [[ $RECORD == *"s3d::Error"* ]]; then
  S="((s3d::Error*)$E)->m_what.m_string._Mypair._Myval2"
  run_cdb "dx -r0 $S._Myres > 3 ? $S._Bx._Ptr : (char32_t*)$S._Bx._Buf,s32"
elif [[ $RECORD == *"std::exception"* ]]; then
  run_cdb "dx -r0 ((std::exception*)$E)->_Data._What,s8"
fi

run_cdb "kn"
```

テストプレイ用のskillに組み込んでダンプの確認方法をAIに教える。
プレイ中もAIに仕様確認などがしたいので、バックグラウンドで起動させる。
```md:SKILL.md
`run_in_background: true` を指定して `./tools/testplay.sh` を Bash で起動する。
ダンプのパスが出力されたら `./tools/read-dump.sh` を使い、掘り下げたいときは引数にcdbコマンドを指定する。
（例：`.frame <番号>; dv /t` で指定フレームのローカル変数）
```

### AIに調査を投げる
原則として「例外=調査すべき異常」であり、
「異常があれば例外が投げられ、正常なときに例外は投げない」を徹底する。
下記のようなルールをCLAUDE.mdなどに書いておく。

```md
* 想定外の例外は `throw` で投げる
* `try-catch` されたとしても調査の対象にする
  * リカバリ用のみ許容して、正常系に組み込まない
  * 開発中は例外発生0件を目指し続ける
* assertを使ってもいいが、ダイアログが出て「再試行」を選んだときだけ例外が発生する
  * ユーザの操作待ちが発生し、「再試行」を選ばないとAIが調査できないので注意
* 正常系では `Optional` や `std::expected` を使う
  * 異常系を上記の戻り値で返す形式にすると、失敗した瞬間のダンプが取れない
  * 正常系で `throw` すると調査が始まってしまう
```

コードのNG・OKの例
```cpp
// NG例 設定ファイルがおかしいのに Optional で処理している
Optional<double> GetHp(const TOMLValue& toml) {
  double hp = toml[U"hp"].get<double>();
  if (hp <= 0) {
    return None;
  }
  return hp;
}

// OK 通常プレイで起こるべきでないことは throw でAIに調査を投げる
double GetHp(const TOMLValue& toml) {
  double hp = toml[U"hp"].get<double>();
  if (hp <= 0) {
    throw Error{U"hpが正の数でない"};
  }
  return hp;
}
```

外部ライブラリにも `throw` と `try-catch` を使っているものがあるので、そこは回避するための工夫が必要になってしまう。

<details>
<summary> Siv3D: TOMLValueでの問題と回避策 </summary>

設定ファイルでデフォルト値を設定しようとしたときの例（v0.6.16）

```toml:setting.toml
[Hero]
attack = 2.0
speed = 1.5

[Murabito]
speed = 1.0
```

```cpp:Person.hpp
struct Person {
  double attack;
  double speed;

  static Person FromToml(const TOMLValue& toml) {
    return Person{
      .attack = toml[U"attack"].getOr<double>(0.0),
      .speed = toml[U"speed"].getOr<double>(1.0),
    };
  }
};
```

`attack` が設定されていない場合は `0.0` としておきたい。
しかしこの `toml[U"attack"]` が内部で `std::out_of_range` の `throw` を行い、
それを `try-catch` して空の `TOMLValue` を返すような仕様になっている。
村人を作る度に調査が始まってしまう状態であり、これは避けたい。

事前に確認するラッパー関数を作るのがシンプルで楽な回避策だと思う。
`hasMember` 関数を使うと例外なしでキーの有無を確認できる。
（必須キーがなければ例外にしたい場合などはもう少し凝った作りが必要になる。）

```cpp
TOMLValue Member(const TOMLValue& toml, const String& key) {
  if (toml.hasMember(key)) {
    return toml[key];
  }
  return TOMLValue{};
}
```

```cpp
.attack = Member(toml, U"attack").getOr<double>(0.0),
```

なお、現在開発中の v0.8 を覗いてみると上記の問題が解決しており、
`toml[U"attack"]` だけでは例外が発生しなくなっていた。

</details>

## テストプレイ時のスクショをAIに渡す
> * スクショをAIに確認してもらいたい
> * AIにスクショを撮ってほしい

Siv3Dでは特定のキーを押すとスクリーンショットを撮ることができる。
以下2点は注意。
* デフォルトでは F12 と PrintScreen だが、環境次第ではどちらも動かない
  * F12 はデバッガが反応し、ブレークポイント例外が発生する
  * PrintScreen はWindowsが反応し、キャプチャツールが起動する
* 保存先のディレクトリを決めておく必要がある
  * 未設定だと起動時のカレントディレクトリ直下の `Screenshot/` になるが、AIの作業場所次第で変わってしまう
  * 設定されるとexeからの相対パスになり、exeが決まった位置にあれば保存先が固定できる

```cpp
ScreenCapture::SetShortcutKeys({ KeyP }); // ゲーム操作と衝突しないキー
ScreenCapture::SetScreenshotDirectory(U"Screenshot/"); // Game/App/Screenshot/
```

古いスクリーンショットを残しておく必要がないのであればcdb実行前に消す。
```bash:testplay.sh
# cdb実行の手前
rm -f "$REPO_ROOT/Game/App/Screenshot/"*
```

テストプレイ用のskillにスクショの確認方法も書いておく。
```md:SKILL.md
（testplay.shの説明の後）
テストプレイ後、またはスクリーンショットについて指摘があったとき、Game/App/Screenshot/ にスクリーンショットがあれば確認する。
```

AIによる自動撮影（起動→撮影→終了）も作る。
```cpp:Main.cpp
void Main() {
  ScreenCapture::SetShortcutKeys({ KeyP });
  ScreenCapture::SetScreenshotDirectory(U"Screenshot/");

  const bool captureMode = System::GetCommandLineArgs().contains(U"--capture");
  bool captured = false;
  while (System::Update()) {
    if (captured) { break; } // キャプチャの保存のため1フレーム待つ

    // 略（ゲーム本体の更新）

    if (captureMode && 1.0 <= Scene::Time()) {
      ScreenCapture::SaveCurrentFrame();
      captured = true;
    }
  }
}
```

```bash:capture.sh
#!/bin/bash
set -euo pipefail

REPO_ROOT=$(git rev-parse --show-toplevel)
SCREENSHOT_DIR="$REPO_ROOT/Game/App/Screenshot"
EXE="$REPO_ROOT/Game/App/Game(debug).exe"

rm -f "$SCREENSHOT_DIR/"*
"$EXE" --capture
ls "$SCREENSHOT_DIR/"*.png
```

capture.shをskillに教えることで、AIが自分で画面を撮影して確認することができる。
ただ、ゲームを起動したら撮りたいシーンにすぐに飛べることが前提になっているため、別途その仕組みも作る必要がある。
（私は[去年の記事](https://qiita.com/mori08/items/8f140932a0b89b74b1e5)のような設計を応用して起動直後に好きな場面へ飛べるようにした）

「自分の攻撃が敵に当たった時」等は上の仕組みでの自動化が難しいので、手動での撮影も併用するか、諦めて人間の確認で妥協する。

## おわりに

下のリポジトリで試したことを記事化してみました。
https://github.com/mori08/Ash2

開発サイクルにAIを組み込んでいくのは、ゲームでより良い自動周回を考えているようで楽しかったです。
面倒で手を出していなかったもの（フォーマッタ、静的解析、自動テストなど）も
AIに手伝ってもらいながら全て導入することができました。

ただ、上記のような整備やリファクタリングが手軽になってしまうのも考えもので、
「個人開発でそこまで必要か」
「ゲームを完成させることより、AIでの最適化そのものが目的化していないか」
あたりは注意しないといけないと感じています。

記事内のやり方はまだまだ試行錯誤中のものなので、指摘等あればお願いします。

<details>
<summary> 余談 </summary>

ゲーム制作においてAIを何に使うか・どのように使うか・どこまで使うか、今考えていることを書いてみる。

---
**■ ゲームデザイン**
AIの役割：ラバーダック

AIに「こんなゲームが作りたい」ということを捲し立てている。
面白さの言語化や新しいアイデアのきっかけ作りのためにとにかく話す。

「他人が理解できるくらい言語化しないと」という感覚が欲しいのであって、
AIの意見に流されたいわけではない。何か提案されても9割蹴る。

---
**■ コーディング**
AIの役割：エンジニア

ソースコードを全てAIに書かせ始めている。設計も細かい箇所であればAIに任せる。
私は土台となる設計やissueを進める順番の決定、AIの書いたplanや実装のレビューなどを行う。
コードはほぼ全て読んでいるが、それがボトルネックになっている感覚もあり、どこまで人間が関与すべきかはまだ悩んでいる。

コーディングは他作業より少し特殊で、個性や作家性が最も評価されづらい。
読みやすくて安全なコードは、より一般的で無個性でベストプラクティスに則ったものだと思う。
このあたりは人間よりAIの方が得意なので助かる。

---
**■ グラフィック**
AIの役割：動かすだけ

画像素材はAIに作らせていない。理由は沢山ある。
* Claudeでは画像生成AIのように絵や写真を直接作ることができない
* 知識不足で「もっとこうしてほしい」をうまく説明できない
* 低解像度のドット絵の場合、欲しい絵を説明するより描いた方が速い
* AIが生成するものと自分が好きなものにずれがある
* 描きたい

あまり良いアドバイスが返ってこないので、レビューもさせていない。

グラフィックに一切AIが関わっていないかと言われるとそうでもない。
「フワフワ動かして」と言ったとき数式を提案してくれるのはAIであり、
それらもグラフィックを構成する一つの要素だと思っている。

---
**■ サウンド**
AIの役割：教師

音素材もAIに作らせていない。
『「もっとこうしてほしい」をうまく説明できない』が特に強い分野で、
知識もセンスもないのでAIに指摘できないし、他人への依頼も難しい。
フリーBGMはどう選べばいいのかも分からないので無音のゲームを作り続けていた時期もあった。

今は作曲の易しい本を読んだ上で、Dominoを使って曲作りに挑戦している。
AIにコード進行などのアドバイスをもらいながら進めているが、
上記の問題を解決するために人間が主体となって頑張る。

---
**■ シナリオ**
AIの役割：校正

全て自分で考えて書いている。
AIには後から読ませて誤字脱字・分かりづらい表現・矛盾などがないか確認させている。
（この記事もこの形で書いた。）

文章を書くことに苦手意識があるのでコーディングのように任せたいが、
AIが出力する日本語には違和感のようなものがある気がしている。
自分用ドキュメント程度であれば別にいいが、シナリオにそれが混ざるのは嫌なので自分で書く。

---
**■ どう向き合うか**
そもそもAIについては思うところがあり、ゲーム制作に使うのかは結構悩んだ。
複数の軸があるため、前述の通り使い方も一貫していない。

AIは重めの問題をいくつか抱えている。
資源、著作権、雇用、不正アクセスあたりが最近でも話題になっており、
AIは人間を総合的には良い方向に持っていかないのでは？とも思っている。

それはそれとして、仕事ではAIを使っていて、開発スピードは確実に上がっている。
周りに置いていかれないために趣味のゲーム制作を練習の場に選んだという背景もある。
ロボット・AI・アンドロイド系SFが好きなので、機械と対話しながら開発が進んでいく体験は本当に楽しかった。

健康に悪いと知っているが、酒は飲む。
環境に悪いと知っているが、電気は使う。
私のAI利用の感覚はこのあたりに近いかもしれない。

</details>
