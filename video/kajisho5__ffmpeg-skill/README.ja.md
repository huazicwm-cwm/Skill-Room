# ffmpeg-skill

**コーディング AI に、動画編集ソフトを。** Claude Code、Cursor、Codex など `SKILL.md` を読むエージェントと MCP クライアントが、手元の FFmpeg で映像を編集し、できたファイルを自分で確かめます。クラウド不要、API キー不要、Python の標準ライブラリだけです。何がインストールされ何に触れるかは [SECURITY.md](SECURITY.md#what-you-install-and-what-it-touches) を見てください。

[ウェブサイト](https://kajisho5.github.io/ffmpeg-skill/?lang=ja) · [クイックスタート](#quick-start) · [使い方の例](docs/use-cases/README.md) · [デモ](docs/demos.md) · [ツール](#tools) · [MCP](#mcp) · [npm](https://www.npmjs.com/package/ffmpeg-skill) · [English](README.md)

この README は [README.md](README.md)（英語）の日本語訳です。見出し、コマンド、ツールの数は英語版とテストで照合し（`tests/test_contract.py`）、食い違いがあれば英語版が正です。「Development」の節は英語版だけにあります。

```bash
npx ffmpeg-skill setup
```

エージェントに決まった手順（調べる → できるだけ劣化なしで編集する → 検査する → 確かめる）を教え、実際の作業を `ffmpeg` / `ffprobe` で行う **41 個のツール**を同梱しています。カット、結合、無音削除、尺と縦横比、字幕とカラオケ、重ね合わせとモーショングラフィックス、HDR → SDR と LUT、音声クリーンアップと型つきダイナミクス、ズレ補正つき同期、マルチカム、ラウドネス、納品チェック、プロジェクト書き出し、フォルダ一括処理です。`ffmpeg` と `python3` が PATH にあれば動き、オフラインやアップロードしたくない映像にも使えます。

- **元のファイルを守ります。** 入力と同じ出力先は拒否し、既存出力の置き換えには `--overwrite` が必要です（`batch --watch` は前回届けたファイルが変わっていなければ置き換えることがあります）。既定の出力名は `<input>_<operation>.<ext>` です。
- **型のあるツールを呼びます。** `--aspect 9:16` のような名前つきオプションを渡し、コマンドとフィルターグラフはツールが組み立てます。呼び出し側のフィルターグラフや ffmpeg オプションは受け付けず、シェルも通りません。
- **編集を確かめます。** 素材と出力の両方を調べ、実測してから成功を報告します。映像が変わったときは `look.py` の PNG を見て報告の `Look:` 行で名指し、音声だけなら `Look: not needed` と書きます。報告は `Done:` / `Failed:` のみで、一部だけの結果は `Done:` に `Notes:` を付けます。

> **SPEC**（Self-Producing Execution Contract）: 各ツールの `input_schema` は手書きせず、CLI を定義する `argparse` パーサーから実行時に作られます。ずれると CI が失敗します。

編集後は「レビューページを見せて」と頼むか `npx ffmpeg-skill review project.json --result run.json`（チェックアウトからなら `python3 scripts/_review.py`）で、素材、手順と検査、セーフエリアを重ねたスマホ枠の仕上がり、タイムラインのあるローカル HTML が 1 つできます。クリップや字幕を選んで直したいことを書くとエージェントへの指示文ができ、何もアップロードされません。英語、日本語、韓国語、中国語対応です。デモと実際のコマンドは [docs/demos.md](docs/demos.md) にあり `python3 demos/build.py` で作り直せます。映像は Google Veo の AI 生成（人物も場所も実在しません）とスマホ撮影が中心です。

<a id="standalone-and-in-an-ecosystem"></a>

## 単体で、そしてエコシステムの中で

**単体では**手元で動く FFmpeg エンジンで、`npx ffmpeg-skill` だけで、API キーもアカウントもほかのリポジトリもいりません。**[kajisho5](https://github.com/kajisho5) のエコシステムの中では**「手」です。切り、測り、書き出し、構造化 JSON で返します。どこを切るか、納品を承認するか、見どころ、字幕の文は決めず、利用者の字幕は書かれたとおり焼き込みます。計画と承認は `video-production-agent` / `AI-video-production-OS`、型のある編集グラフは `video-editing-skill` / `audio-production-skill`、Remotion 連携は `remotion-ffmpeg-skill`（測定はここの probe、silence、scenes から、検証は check と look、合成は overlay、書き出しは render）が担います。ほかの sibling skill はここの `contract --json`、各ツールの `--json`、`doctor` を読み、このリポジトリからそれらを呼ぶことはありません。依存は一方向です。Remotion や HyperFrames の出力もふつうの入力です。

<a id="why"></a>

## なぜ

エージェントはフレームレートを決めつけ、入らないコーデックを選び、コピーで済むファイルを再エンコードし、開かずに「できました」と報告しがちです。ここではどの作業も `probe.py` から始め、測った長さ、fps、解像度、色、音声レイアウトから判断し、操作は型のあるスクリプト、`contract --json` が入出力と必要な FFmpeg 部品と確かめ方を記述し、実行後は結果を調べ仕様と照らし、映像が変わればコンタクトシートで見ます。

音声認識は任意です。Parakeet か whisper があれば `caption.py --transcribe` と `silence.py --transcribe` が手元で文字起こしし、手元の文字起こしも受け取れます。無ければ推測せずインストール方法を示して断ります。`--engine` / `--model` と `FFMPEG_SKILL_ASR_ENGINE` / `FFMPEG_SKILL_ASR_MODEL` で既定を決め、音声はアップロードされません。初回にモデルの重みをダウンロードするエンジンがあります。

設計の規律は Kajiyama, S. (2026). *What Is Verification-Driven Coding?* Zenodo. https://doi.org/10.5281/zenodo.23720216 にあります。論文は ffmpeg-skill 自身を部分的にしか適合していないと評価しています。

<a id="quick-start"></a>

## クイックスタート

`npx ffmpeg-skill setup` は見つかったすべてのエージェント（`~/.claude`、`~/.cursor`、`~/.codex` または `~/.agents`。無ければ Claude Code）にスキルを入れ、`ffmpeg` が動かなければ FFmpeg を入れ（brew `ffmpeg-full`、winget `Gyan.FFmpeg`、apt `ffmpeg`。実行前に表示、`--no-ffmpeg` でパッケージマネージャーを使いません）、最後に `doctor` を実行してその終了コードを返します。使えるパッケージマネージャーが無ければスキルだけ入れ、FFmpeg が無いと伝えて 0 以外で終わります。Node 16 以上と Python 3.10 以上が必要で、どちらも入れません。

```bash
npx ffmpeg-skill setup
# 1 つずつ（Ubuntu/Debian の例）
sudo apt install ffmpeg
npx ffmpeg-skill                 # Claude Code（--cursor、--codex、--all）
npx ffmpeg-skill doctor
npx ffmpeg-skill contract --json | head -40
```

文字起こしには別途エンジンが 1 つ必要で、最簡単は `pip install faster-whisper` です。無くてもほかは動きます。再実行でインストール先は新しくなりますが、コピーは自動更新されません。`doctor` 全体の `ok` はどれかのツールの要件が 1 つでも欠ければ false になるので、ツールごとは `doctor --json` の `tools` の `usable` を見てください。「`interview.mp4` の 0:45–1:20 と 5:00–5:25 を残して 60 秒のリールにして」と頼むと、probe、cut、fit、export、check、look を実行し、コンタクトシートと実測値を報告します。

<a id="deliver-to-a-platform"></a>

### プラットフォームへ届ける

```bash
python3 $S/render.py talk.mp4 --template tiktok --cues cues.txt
```

テンプレートを埋め、9:16 クロップ、説明欄より上でいいね列にかからない字幕、−14 LUFS、プリセット、書き出しへの check を行います。字幕サイズが納品表由来なら `"fit_size": "on"` が書かれ、文を分ける代わりに収まるまで小さくします。テンプレートは tiktok、reels、shorts、youtube-shorts、youtube、x、linkedin、facebook、podcast、audiogram で、`--template all` は 7 つの動画届け先と `<name>_pack.md` の表を書きます。`--dry-run` は予定コマンド、`render.py --list-templates` はフレームと制限とセーフゾーンを示します。別名 ig=reels、twitter=x、fb=facebook、youtube-shorts=shorts が使えます。

```bash
S=~/.claude/skills/ffmpeg-skill/scripts
python3 $S/probe.py input.mp4 --compact
python3 $S/fit.py input.mp4 --duration 60 --method trim --aspect 9:16 --dry-run
python3 $S/export.py input.mp4 --preset reels --json
```

Windows の Git Bash では Python の入れ方により `python3` ではなく `python` のことがあります。インストーラーと doctor/contract は自動で扱います。例は [examples/README.md](examples/README.md) と [docs/use-cases/](docs/use-cases/README.md)（英語）、通しデモは `npm run demo` です。

<a id="how-it-works"></a>

## しくみと設計の原則

エージェントは `SKILL.md` を読み、型のあるツールを実行し、構造化結果を確認します。MCP は独自の表を持たず契約から同じツールを公開します。[構成図](references/architecture.ja.md)も見てください。

1. **まず調べる。** probe が長さ、fps（VFR 検出）、解像度、回転、ビット深度、HDR 形式、色タグ、全音声ストリームを測ります。
2. **できるだけ劣化なしで。** cut と loudness は触らないものをコピーし、再エンコードは正確なカット、フィルター、形式変更、遠いキーフレームのときだけです。join はクロスフェードと統一のため再エンコードし、`--copy --transition none` は合ったクリップをコピーします。
3. **書き出す前に計画する。** 全ツールが `--dry-run`、`--plan FILE`（指紋つき。入力が変われば render が断る。render と verify は受け付けない）、`--json`、`--fast`、`--progress`、`--timeout`（止まった ffmpeg を止め、Ctrl-C でも途中出力を消し `kind: interrupted`）、`--overwrite` を受け取ります。
4. **機械が読める契約。** contract は 41 ツールと別名 crop の入出力スキーマ、役割、必要機能、ドライラン対応、検証、目視の要否、`mutates_input: false`、Capability id を記述します。[docs/contract.md](docs/contract.md) を見てください。
5. **契約から作る MCP。** 名前、順番、`inputSchema` がスクリプトとずれないことをテストが保ちます。
6. **機能の検出。** doctor が encoders/decoders/filters/bsfs を読み、必要な部品を作業前に報告します。
7. **わからないことは無いことではない。** 読めない一覧は `unknown` で、`missing` にも `available` にもしません。
8. **結果を確かめる。** 「見る」のは呼び出したエージェントの視覚で、顔・商品・被写体・面白い場面の検出はありません。クロップ位置は PNG を見て選び、既定は中央です。scenes の見どころも音量か長さの代わり指標です。
9. **報告ラベルは 1 つ。** Done / Failed のみ、一部は Done に Notes。
10. **元のファイルを残す。** 入力を上書きするツールはありません。

<a id="tools"></a>

## ツール

41 個すべて Python 3.10 以上の標準ライブラリのみで、`--help`、`--dry-run`、`--json`、`--plan FILE` を持ち、失敗は 0 以外と stderr の理由です。`--json-brief` は結果を絞り約 3 分の 1 のバイト数です。export、render、batch 以外の再エンコードツールは `--codec h264|hevc|av1|prores`、`--quality N`、`--hw`/`--no-hw` を受け取ります。audio の開始時刻 2 フラグ（数値の秒のみ）以外の時間は秒、`mm:ss`、`hh:mm:ss.fff`、SMPTE と任意の `@fps` です。フラグごとの説明は [references/scripts.md](references/scripts.md)。太字が MCP 既定の安定版 12 個、残り 29 個はベータです。

**分析（2/3）**: **probe**（実測全般、Log 判別）、scenes（切れ目、ピーク、見どころ候補、ビート、ショット分類）、**look**（コンタクトシート、フレーム、比較、セーフエリア）。
**編集（3/23）**: **cut**（区間、コピー優先、正確・スマートカット、除去、ビート吸着）、join（xfade、統一、J/L カット）、**silence**（無音・フィラー削除、タイムマップ）、**fit**（尺、縦横比、正確な矩形、回転、反転。crop は別名）、cropdetect、deinterlace、denoise、redact（与えた矩形のみ、検出なし）、sphere、straighten、insert、background（透明キャンバス含む）、reverse、stabilize、sequence、waveform（オーディオグラム含む）、freeze、pad、speedramp、loop、broll、metadata、grid。
**音声（2/3）**: **audio**（クリーンアップ、型のあるダイナミクス、ダッキング、取り出し、複数トラックなど）、sync（相互相関でずれとドリフト。顔検出なし）、**loudness**（2 パス loudnorm、再測定して目標まで）。
**映像（2/4）**: **caption**（焼き込み、mux、フォント選択、カラオケ、fit-size、文字起こし）、overlay（PiP、クロマキー、アルファ）、**graphics**（ブランドキットのグラフィックス、libass 整形、絵文字素材）、color（HDR→SDR、LUT、一次補正、法定レベル、アルファ）。
**納品（2/4）**: **export**（各プラットフォーム、HDR、ProRes/DNxHR、アルファマスター、png-sequence、key-fill、gif、copy、repair）、proxy（分析用、納品用ではない）、**check**（PASS/WARN/FAIL、内容検査、比較、法定レベル）、report（HTML 納品レポート）。
**統括（1/4）**: **render**（project.json 全体、テンプレート、キャッシュ、編集タイムライン書き出し）、batch（フォルダ、キャッシュ、watch、並列）、multicam（音声でそろえ切り替え。energy は音量の代わりで話者識別ではない）、verify。ほかに `mcp/server.py` と `scripts/_contract.py` があります。

<a id="audio-is-a-first-class-input"></a>

## 音声も一人前の入力

WAV、FLAC、MP3、M4A/AAC、OGG、Opus、MKA は probe、cut、join、silence、loudness、audio、sync、check podcast を通ります。出力コーデックは拡張子で決まり（wav は PCM、aif/caf は 16 ビット PCM、flac/mka は FLAC、mp3 は MP3、m4a は AAC）、mka のコピーカットは元コーデックを残します。動画に音声拡張子を付けると取り出しになり、映像ツールは音声拡張子と音声入力を断ります。音声と動画は 1 回の join に混ぜられません。正確カットはサンプル単位で `precision` と `duration_error_ms` を報告します。ポッドキャストは −16 LUFS / −1.5 dBTP が目安です。scenes は音声を測れますが sheet と shots は断ります。

<a id="built-for-agents"></a>

## エージェントのために作られている

### SPEC と契約

`_contract.py` が各スクリプトの `parse_args()` を横取りして生きたパーサーを得て、`input_schema` を作ります。role、capabilities、inputs、outputs、output_schema は手書きの `TOOL_META` です。SKILL.md は 2 段構えで、長い説明は `references/` に置き必要なときだけ読みます。MCP は自分のスキーマを持たず、ドキュメントがコードとずれると CI が失敗します。フラグを足せばスキーマと MCP 定義が自動で更新されます。

```bash
npx ffmpeg-skill contract --json
npx ffmpeg-skill contract --json --static
npx ffmpeg-skill contract --json --tool cut   # 1 ツール分、約 60 KB
```

契約はツールごとに input/output スキーマ、role、capabilities、テストで測った supports 各種、verification、目視の要否、音声可否、`mutates_input: false`、stability（12 stable / 29 beta）、idempotency を記述します。`deprecated`（現在は空）と `removed`、`contract_version` 2.0（スキル版と別）もあります。失敗 JSON は `error.kind`（input、ffmpeg、output、missing_tool、timeout、verification、interrupted）と安定した `error.reason`、`error.details` を持ち、警告や代替は `diagnostics` です。シェルは動かさず、名指ししたスクリプトと ffmpeg/ffprobe 以外は実行しません。

<a id="mcp"></a>

### MCP

```json
{"mcpServers": {"ffmpeg-skill": {"command": "python3", "args": ["/Users/you/.claude/skills/ffmpeg-skill/mcp/server.py"],
  "env": {"FFMPEG_SKILL_ROOTS": "/Users/you/Videos"}}}}
```

`FFMPEG_SKILL_ROOTS` は任意ですが推奨で、挙げたディレクトリ（`:` 区切り、Windows は `;`、一時ディレクトリは許可）の外の入出力を断ります。Windows で起動しなければ command を `python` にしてください。`tools/list` は契約順で既定はコア 12 個（render、look、caption、export、check、fit、cut、audio、loudness、graphics、silence、probe）、`FFMPEG_SKILL_MCP_FULL=1` で全 41 個、`FFMPEG_SKILL_MCP_TOOLS=probe,cut,fit,export,check` で絞れます。並ばないツールも `tools/call` で呼べます。生 argv は互換用で正式ではありません。json/progress は通信路フラグでスキーマに並ばず、進み具合は progressToken で届きます。probe、check、cropdetect は readOnly で書き込まず、ほかは overwrite できるため destructive です。レシピ reel、podcast、multicam、delivery_check、hdr は prompts で頼めます。tools/list の実測は 12 個 75.4 kB、41 個 193.8 kB、5 個 26.4 kB です。

<a id="capability-detection"></a>

### 機能の検出（doctor）

```bash
npx ffmpeg-skill doctor
npx ffmpeg-skill doctor --json
npx ffmpeg-skill doctor --usage
```

機能は available / missing / unknown で、終了コードは全てあれば 0、欠ければ 1、欠けが証明されず不明があれば 2 です。フォントと文字体系ごとの可否、ツールごとの usable/missing/fix も出します。`gpu_encoders` はビルド組み込みを示すだけで実 GPU の受付は示しません。実際に使うのは VideoToolbox（Apple Silicon）と NVENC（macOS 以外、SDR）で、`--hw` で頼んだときだけです（`FFMPEG_SKILL_HW=1` は export プリセット以外で既定化。x264/x265 の無い LGPL ビルドだけ自動）。GPU が断れば CPU でやり直して報告し、結果は実際の encoder を名指しします。速い代わりに同じ画質でファイルが大きくなるため既定ではありません。

doctor は FFmpeg 版を CVE 表（ffmpeg.org/security.html、2026-10-22 確認）と比べ、修正版より古ければ警告します（現在 CVE-2026-8461、8.0.3 / 8.1.2 / 9.0 で修正）。助言のみで成否は変えず、バックポートも考え「影響を受ける」とは言いません。使用記録は既定で無効で、`FFMPEG_SKILL_USAGE_LOG=1` のときだけ、パスや値を含まない実行メタデータをローカルに追記します。

<a id="gotchas-and-best-practices"></a>

## 注意点とよいやり方

理由つきの版は [SKILL.md](SKILL.md)、全項目は詳細ファイルにあります。

- **VFR** は probe が見つけ、再エンコードは CFR にそろえ、cut は必要なら正確モードに切り替えます。**劣化なしカット**はキーフレームに最大 1 GOP 寄り、0.5 秒超で再エンコードします。mp4/mov はエディットリストで指定位置から始まります。H.264 は `--smart` が部分再エンコードです。
- **HDR は HDR のまま**残し、変換は `color.py --to-sdr` で意図して行います（zscale 必要、`--peak` はマスタリング明るさに合わせる）。export プリセットは SDR で HDR 入力に警告します。
- **ラウドネス**は SNS −14/−1、ポッドキャスト −16/−1.5、放送 −23 LUFS/dBTP。−40 LUFS 以下は部屋の音です。
- **アルファ**は `--keep-alpha` のときだけ保持して読み戻し、無ければ verified になりません。**法定レベル**は check で測り color で収めて再測します。
- **フレーム変更が先、文字はあと。** 16:9→9:16 は幅の 70% を捨てるので、シートを見て crop 位置かぼかしパッドを決めてください。顔・被写体の自動追跡はありません。
- **字幕**は句を意識して改行し、fit-size は文を分けず小さくし、文は書き換えません。非ラテン文字はフォントを選び無ければ失敗します。絵文字は素材 PNG 合成、インド系・タイ文字は libass です。
- **ビートとフィラー**は測れたものだけ使い、測れなければ断ります。無音が見つからなければ threshold のヒントと `--list` を。同期の確からしさ 0.3 未満は疑い、10 分超の別機器は `--fix-drift` です。
- **黙って起きることはありません。** 断り、代替、警告は reason/details/diagnostics に出ます。使えない入力や既存出力は実行前に断ります。
- **長いマスター**は `--timeout` を上げるか `--fast` を。既定 1800 秒は 1 時間の再エンコードに足りないことがあります。長い連鎖は render の計画にし、batch の jobs と render の cache で速くできます。

<a id="faq"></a>

## FAQ

**生の ffmpeg 引数は渡せますか？** 渡せません。必要なら外で直接動かすか、型のあるフラグとして issue で頼んでください。**なぜ 41 ツール？** 作業ごとに約束が違い実行後に測るためで、読めない値は not_measured で失敗します。MCP 既定は 12 個です。記録コマンドは `--json` の commands に引用つきで入ります（一時ファイルを名指しする行を除く）。

**verified の範囲は？** ファイルから測れることだけです。見た目や聞こえは分からず、測らなかった性質は unverified に並ぶので look と試聴で確かめてください。check --content は黒・静止・閃光・無音・音切れを探し、テンプレートは既定で実行します。

**Reels 縦型は？** 1920×1080 を fit crop で 608×1080 にし export reels で 1080×1920 へ。全体は render --template reels です。プリセットは既定でラウドネスを補正します。**無音と字幕は安定？** 最も使われ、PR と main push ごとに 3 OS と FFmpeg 6.1–9 でテストし、無音は既知 20 件で見逃し 0 でした。字幕は libass が必要で、配置と読みやすさはシートで確認してください。ベトナム語は fonts.scripts.vi と `--lang vi`、カラオケ単語時刻は ASR エンジン次第です。

**ドライランでグラフを検証しますか？** しません。ffmpeg を起動しないため解析は起きず、測定ツールは測ります。plan は指紋が合うときだけ予定 argv で再実行し、verify は dry-run を無視します。**焼き込みロゴは消せますか？** 静止した既知の矩形だけ delogo で埋められます。インペインティングではなく箱も見つけません。**GPU は？** VideoToolbox と NVENC のみ、頼んだときだけです。

<a id="ffmpeg-compatibility"></a>
<a id="tested-on-real-footage"></a>

## 互換性とテスト

FFmpeg 6.1 以上、Python 3.10 以上が必要です。古いと読める ffmpeg/ffprobe は断り、git ビルドは断りません。CI は FFmpeg 6.1、7.1、8.x、9.x、8.0.1 と Python 3.10 / 3.13 で動かします。FFmpeg 8 の `-filters` 形式変更に対応し、読めない一覧は unknown です。

テスト一式は PR ごとに Linux、macOS、Windows で動きます。実機コーパスは Linux と macOS で、Windows 全体と外部インストール再現は issue #143 で追っています。測定は検証 92/92、sync 40/40 が 10 ms 以内、silence 見逃し 0、scenes F1 0.97、エージェント評価 72/72 などです。再現は `python3 tests/corpus.py --fetch --verify`（約 1.4 GB）と bench スクリプトです。字幕納品は 29.97 CFR 対照で合格、実 VFR スマホ素材は未実施です。1 時間収録（2.17.0、2026-10-25）では書き出しが既定タイムアウトに収まらず、プロキシ、分析の保存、代表区間の計時が推奨です。

<a id="install"></a>
<a id="requirements"></a>

## インストール、更新、動作環境

| 方法 | コマンド |
|---|---|
| npm | `npx ffmpeg-skill`（--cursor、--codex、--all、--project、--dir、--uninstall、setup） |
| Claude Code | `/plugin install ffmpeg-skill --marketplace kajisho5/ffmpeg-skill`（2.1.275 以降） |
| Codex | `codex plugin marketplace add kajisho5/ffmpeg-skill --sparse .claude-plugin` 後 `codex plugin add ffmpeg-skill@ffmpeg-skill` |
| Gemini CLI | `gemini extensions install https://github.com/kajisho5/ffmpeg-skill`（全体約 28 MB） |
| MCP | `npx -y ffmpeg-skill mcp`、レジストリ `io.github.kajisho5/ffmpeg-skill` |
| GitHub | リリースの固定コピー |

まだディレクトリには載っておらず、Cursor Marketplace、Gemini ギャラリー、Glama は申請済みで審査・クロール待ちです。Node なしでは SKILL.md、package.json、LICENSE、scripts、templates、mcp、references と docs/contract.md だけをコピーします。templates が無いとテンプレート不可、package.json が無いと版は unknown です。

FFmpeg は macOS `brew install ffmpeg-full`、Ubuntu/Debian `sudo apt install ffmpeg`、Windows `winget install Gyan.FFmpeg` です。macOS の ffmpeg-full は keg-only ですが、PATH が Homebrew の軽い ffmpeg ならスキルが自動で ffmpeg-full を使います。ほかの PATH の ffmpeg はそのまま使います。素の Homebrew ffmpeg には subtitles、drawtext、zscale がありません。

更新は入れた方法に合わせます。npm は `npx ffmpeg-skill@latest setup`（管理機では先に `setup --preview`）、Claude はマーケットプレイス更新と plugin update 後再起動、Codex は marketplace upgrade、Gemini は extensions update 後再起動です。版固定は `npx ffmpeg-skill@4.1.3` のようにします。調査はスキルを動かす環境で、scripts のある場所から `python3 scripts/_contract.py doctor --json` を実行してください。npx doctor は npm パッケージ側を見ます。

要件は FFmpeg 6.1 以上、Python 3.10 以上、Node 16 以上はインストーラーだけです。必要な部品は doctor の capabilities.required に並び、apt と gyan.dev には全部入っています。doctor の確認は 10 秒、各ツールの処理は `--timeout` 既定 1800 秒（環境変数可、0 は無制限）で、`-nostdin` を常に渡します。

<a id="stability"></a>
<a id="docs"></a>

## 安定性、ドキュメント、ライセンス

4.x ではコア 12 個が名前、CLI 引数、JSON キー、終了コードを 5.0 まで保ち、29 個の beta は deprecated で 1 マイナー予告後に変わることがあります。詳細は [docs/contract.md](docs/contract.md#stability-guarantee-4x)。リリースはまとめて出すので main ではなくタグ版に固定してください。2.0、3.0、4.0 の破壊的変更は同文書と contract の removed にあります。

主な文書は [use-cases](docs/use-cases/README.md)、[CONTRIBUTING](CONTRIBUTING.md)、[roadmap](docs/roadmap.md)、[design-decisions](docs/design-decisions.md)（不具合報告前に必読）、[SECURITY](SECURITY.md)、[SKILL.md](SKILL.md)、[references/scripts.md](references/scripts.md)、[devices](references/devices.md)、[ci-platform-pitfalls](references/ci-platform-pitfalls.md)、[process-pitfalls](references/process-pitfalls.md)、[contract](docs/contract.md)、[examples](examples/README.md)、[CHANGELOG](CHANGELOG.md) です。支援は [GitHub Sponsors](https://github.com/sponsors/kajisho5)、issue と PR も歓迎します。ライセンスは [MIT](LICENSE) で、FFmpeg 本体は別実行ファイルとしてそのライセンスに従います。GPL 部品入りのビルドは GPL 条件、nonfree ビルドは再配布不可です。

## Detail Files

正確なフラグ、数値、手順は、節ごとの詳細ファイルにあります。必要なときに開いてください。

- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-readme-ja-intro-quickstart.md` — 概要、レビューページ、エコシステム、なぜ、論文、クイックスタート、プラットフォーム納品。導入と始め方の全文が必要なときに `muse.read` で開く。
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-readme-ja-principles-tools-audio.md` — 設計原則、41 ツールの全表、音声入力。個別ツールの正確な仕様を確かめるときに `muse.read` で開く。
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-readme-ja-spec-contract-mcp-doctor.md` — SPEC、契約、MCP、doctor の GPU・CVE・使用記録。正確な意味が必要なときに `muse.read` で開く。
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-readme-ja-gotchas-faq-1.md` — 注意点全項目と FAQ 前半。落とし穴の条件を正確に答えるときに `muse.read` で開く。
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-readme-ja-faq-2-compatibility.md` — FAQ 後半（verified、縦型、字幕、HDR、ドライラン、GPU など）。正確に答えるときに `muse.read` で開く。
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-readme-ja-testing.md` — FFmpeg 互換性、実映像テスト、字幕納品、1 時間収録、長い編集の計画。数値や再現コマンドが必要なときに `muse.read` で開く。
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-readme-ja-install-requirements.md` — インストール、更新、調査、要件、安定性、文書表、ライセンス。正確な手順が必要なときに `muse.read` で開く。
