---
title: "インストール直後だけアプリが動かない原因は ProcessRedirectionTrustPolicy だった"
emoji: "🔊"
type: "tech"
topics: ["innosetup", "python", "uv", "windows"]
published: false
---

## 登場人物

先に、この記事に出てくるものを整理しておきます。

- **LocalTTSBridge**：筆者が個人開発している Windows 向け TTS ブリッジ。この記事の不具合の当事者。複数の TTS エンジンを内蔵サーバーとして起動し、統一した HTTP API で叩けるようにするアプリです
- **Irodori-TTS**：LocalTTSBridge が起動する TTS エンジンの1つ。Python 製で、今回はこのサーバーが立ち上がらなかった
- **Inno Setup**：LocalTTSBridge の配布インストーラを作っているツール。バージョン 6.3 以降の postinstall 起動（インストール直後の「起動する」）が、今回の引き金です
- **uv**：Python の環境構築ツール。LocalTTSBridge の `.venv` は uv で作っています。その `python.exe` が trampoline（実体へのランチャー）であることが、話の核になります
- **Hugging Face キャッシュ**：Irodori-TTS のモデル置き場（`%USERPROFILE%\.cache\huggingface\hub`）。内部がシンボリックリンクだらけで、2つ目の地雷になりました

## 何が起きたか

個人開発している Windows 向け TTS ブリッジ「LocalTTSBridge」の新バージョン（v0.3.0）を、公式配布インストーラでクリーンインストール検証していたときの話です。

- インストール直後、インストーラの「起動する」にチェックを入れてアプリを起動すると、内蔵の Irodori-TTS サーバーが立ち上がらず、設定画面のテスト再生が **WinError 10061**（接続拒否）で失敗する
- ところが、スタートメニューから普通に起動し直すと何事もなく動く
- アンインストール→再インストールしても、**「インストーラから起動した初回」だけ必ず再現する**

「インストール直後だけ動かない」という、配布者として一番踏みたくないタイプの不具合でした。

## 最初に疑ったこと（外れ）

最初は uv で構築した Python 仮想環境（`.venv`）の破損を疑いました。検証機で `.venv` を作り直してもらっても症状は変わらず、この仮説は外れでした。

決め手になったのは「通常起動では正常」という点です。ファイルが壊れているなら起動経路で差は出ないはずで、**プロセスの起動され方そのものに違いがある**と考えるべきでした。

## 真因：インストーラから起動したプロセスには「信頼ポリシー」が継承されていた

調査の結果、原因は3つの要素の組み合わせでした。

### 1. Inno Setup が有効化する ProcessRedirectionTrustPolicy

Inno Setup（6.3 以降）は、Setup 本体のプロセスに対して **ProcessRedirectionTrustPolicy**（Mitigation Policy の index 16、`EnforceRedirectionTrust`）を有効化します。そして非昇格インストーラの postinstall で起動した子プロセスには、このポリシーが**継承**されます。

このポリシーが有効なプロセスでは、ジャンクションやシンボリックリンクといった「リダイレクション」を辿るファイルアクセスが、信頼できないものとして弾かれます。

### 2. uv の trampoline はジャンクション経由で実体 Python を指している

uv が作る `.venv\Scripts\python.exe` は実体ではなく trampoline（ランチャー）で、PE リソースの中に実体 Python へのパスを埋め込んでいます。その実体は `%APPDATA%\uv\python\cpython-3.10-...` のような場所にあり、途中には **JUNCTION** が含まれます（なお trampoline は `pyvenv.cfg` を読みません）。

つまり、ポリシー有効なプロセスから trampoline を起動すると、ジャンクションを辿る段階で **WinError 448** になり、Python そのものが起動できませんでした。これが WinError 10061（サーバーがそもそもいない）の正体です。

### 3. 地雷はもう1つあった：Hugging Face キャッシュのシンボリックリンク

仮に Python が起動できたとしても、その先がありました。Irodori-TTS のモデルは Hugging Face キャッシュ（`%USERPROFILE%\.cache\huggingface\hub`）から読みますが、このキャッシュ内部はシンボリックリンクだらけ（実機で27件）です。ポリシー有効なプロセスではこれらも開けず、モデル読み込みが `OSError: [Errno 22]` で落ちます。

傍証として、NousResearch の hermes-agent にも同種の報告（Issue #61557）がありました。「Inno Setup 6.3+ × uv × シンボリックリンク/ジャンクション」は、踏む条件が揃うと誰でも踏む組み合わせのようです。

## 対策：2層防御（v0.3.1）

### 第1層：インストーラからの起動を explorer.exe 経由にする

`installer.iss` の `[Run]`（postinstall 起動）を、アプリ本体の直接起動から **explorer.exe 経由の起動**に変更しました。エクスプローラーを介することで、ポリシーの効いていない通常のデスクトップセッションから起動したのと同じ状態（policy[16]=0）になります。

### 第2層：trampoline を介さず、実体 python.exe を直接起動する

アプリ側（Irodori サーバーのセットアップ／起動処理）にも対策を入れました。`.venv\Scripts\python.exe` をそのまま起動するのではなく、

- trampoline が指す実体 Python のパスを解決する（`os.readlink` 優先、ダメなら `realpath` にフォールバック）
- 実体を、`__PYVENV_LAUNCHER__` と `VIRTUAL_ENV`、`PATH` を明示的に設定して直接起動する
- 解決に失敗したら従来方式にフォールバックする（`pyvenv.cfg` は書き換えない）

という処理で trampoline をバイパスします。インストーラ側の対策が効かない環境（ポータブル版など）でも自己防衛できるようにするための層です。

### 受け入れ条件は「発話が完了すること」まで

今回いちばんの教訓はここです。当初は「サーバーの /health が返れば OK」としそうになったのですが、地雷が2つある以上、ヘルスチェックだけでは2つ目を見逃します。受け入れ条件を **「インストーラから起動したプロセスのままで、テスト発話が最後まで完了すること」** に置き直して、実機で確認してからリリースしました。

## まとめ

- 「インストール直後だけ動かない」は、ファイルではなく**プロセスに継承される Mitigation Policy**が原因だった
- Inno Setup の postinstall 起動は、通常起動とは別物として扱うべき（特に uv 製 venv やシンボリックリンクを使うアプリ）
- 対策は「起動経路を通常化する（explorer 経由）」＋「アプリ側でも trampoline を介さない」の2層が効いた
- 検証の受け入れ条件は、ヘルスチェックではなくエンドツーエンド（発話完了）まで置く

同じ組み合わせ（Inno Setup × uv × HF キャッシュ）を使っている方の参考になれば幸いです。

---

対象製品：LocalTTSBridge（Irodori-TTS / VOICEVOX / OpenAI 互換 API を統一 HTTP API にまとめる Windows 向け TTS ブリッジ）
- GitHub: https://github.com/mowthow-works/LocalTTSBridge （Issue #15 に調査の経緯があります）
- 製品ページ: https://mowthow-works.com/local-tts-bridge/
- 修正版 v0.3.1 は同日リリース済みです
