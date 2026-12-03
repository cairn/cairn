<p align="center">
  <img src="https://raw.githubusercontent.com/cairn/cairn/main/banner.png" alt="Cairn" width="560">
</p>

# Cairn

<p align="center">
  <a href="https://github.com/cairn/cairn/blob/main/README.md">English</a> | <a href="https://github.com/cairn/cairn/blob/main/README_ZH.md">中文</a> | <strong>日本語</strong>
</p>

> **訳注：** このドキュメントは英語版 README の日本語訳です。内容に相違がある場合は、英語版が優先されます。

> **公式配布：** Cairn は、この GitHub リポジトリからのみ配布されています。配布方法は、Releases ページと以下のインストールスクリプト、Cairn 公式の Homebrew tap（`brew tap cairn/tap` の後に `brew install cairn`）、および npm の [`cairn-code`](https://www.npmjs.com/package/cairn-code)（0.3.6 以降）です。その他のパッケージマネージャーでは公開されていません。Cairn の名前を使った他のパッケージはすべて非公式であり、本プロジェクトとは無関係で、Cairn による承認も受けていません。

ターミナルで動作するコーディングエージェント。Cairn が開発しました。

Cairn は macOS、Linux、Windows で動作します。ターミナルに常駐し、複数の LLM プロバイダーにまたがって動作します。ファイルを読み取り、コードを書き、編集し、シェルコマンドを実行し、コードベースを検索して、自然言語の指示からタスクを遂行します。

## 機能

- **複数プロバイダーの LLM に対応**：Anthropic、OpenAI、OpenRouter、SpaceXSI、および Ollama 経由のローカルモデル。セッションごとに切り替え可能
- **エージェント型ツールループ**：ファイルの読み取り、コードの作成と編集、シェルコマンドの実行、コードベースの検索を、タスクが完了するまで自律的に行います
- **Skills + MCP**：オンデマンドのスキルパックと Model Context Protocol サーバーへの対応
- **リアルタイムストリーミング**：トークン単位の出力と、ツールの動作および推論過程のライブ表示
- **ターミナル UI**：プロバイダー/モデル選択機能とシンタックスハイライト付きのコード表示を備えた、高速でキーボード駆動のインターフェース
- **コスト管理**：セッションごとおよび呼び出しごとのトークン使用量
- **権限システム**：ツールごとに設定可能な自動承認、確認、拒否ルール
- **自動更新**：最新版を維持するための組み込み `cairn update` コマンド
- **非対話モード**：スクリプト化可能で、パイプラインでの利用に適した実行

## はじめに

最新リリースのバイナリをインストールします：

```sh
curl -fsSL https://raw.githubusercontent.com/cairn/cairn/v0.3.12/install.sh | sh
```

> **注：** 上記の URL のバージョンタグは、セキュリティのため固定されています。

Windows では、PowerShell で：

```powershell
irm https://raw.githubusercontent.com/cairn/cairn/v0.3.12/install.ps1 | iex
```

> **注：** その URL のバージョンタグも同様に固定されています。

Bun または npm を使う場合：

```sh
bun add -g cairn-code   # or: npm install -g cairn-code
```

または、[Releases](https://github.com/cairn/cairn/releases) ページからバイナリを直接ダウンロードすることもできます：
- **macOS (Apple Silicon)**：`cairn-code-macos-aarch64`
- **macOS (Intel)**：`cairn-code-macos-x86_64`
- **Linux (x86_64)**：`cairn-code-linux-x86_64`
- **Linux (ARM64)**：`cairn-code-linux-aarch64`
- **Windows (x86_64)**：`cairn-code-windows-x86_64.exe`

インストールスクリプトと Homebrew のフォーミュラは、バイナリを `agent` としてもリンクするため、`agent` を実行することでも Cairn が起動します。このリンクは、インストール先ディレクトリでその名前が未使用の場合にのみ作成されます。すでに他のツールのものである `agent` は、そのまま残されます。

### Ubuntu 24.04 以降

Ubuntu は非特権ユーザー名前空間（`apparmor_restrict_unprivileged_userns`）を制限していますが、Cairn のサンドボックスにはこれが必要です。例外がない場合、サンドボックス内のコマンドは `bwrap: setting up uid map: Permission denied` というエラーで失敗します。システム全体の設定を弱めるのではなく、Cairn のバイナリに限定した AppArmor プロファイルを与えてください。次の内容を `/etc/apparmor.d/cairn` として保存します：

```
abi <abi/4.0>,
include <tunables/global>

profile cairn /home/*/.local/bin/cairn flags=(unconfined) {
  userns,
  include if exists <local/cairn>
}
```

次に、読み込みます：

```sh
sudo apparmor_parser -r /etc/apparmor.d/cairn
```

プロファイル内のパスは、インストールスクリプトが通常のユーザーインストールでバイナリを配置する場所です。root としてインストールした場合、バイナリは `/usr/local/bin/cairn` にあります。その場合は、プロファイル内のパスをそちらに置き換えてください。`apparmor_restrict_unprivileged_userns` をシステム全体で無効化しないでください。上記のプロファイルは、Cairn にのみ権限を与えます。

## アップデート

組み込みの更新コマンドを実行します：

```sh
cairn update
```

Bun または npm でインストールした場合は、代わりにパッケージマネージャー経由で更新してください（`bun update -g cairn-code`）。

## ドキュメント

はじめ方やコマンド、設定については、[wiki](https://github.com/cairn/cairn/wiki) をご覧ください。

## コミュニティ

リリース情報やサポートを受けたり、Cairn が次に開発するものを知るには、[Cairn Discord サーバー](https://discord.gg/SXYP54EYC9) にご参加ください。

## フィードバックとバグ報告

このリポジトリは Cairn のソースコードをホストしていません。バグの報告、機能の要望、フィードバックは [GitHub Issues](https://github.com/cairn/cairn/issues) をご利用ください。

## ライセンス

プロプライエタリ。すべての権利は留保されます。[LICENSE](https://github.com/cairn/cairn/blob/main/LICENSE) をご覧ください。

これはオープンソースではありません。Cairn のソースコードはこのリポジトリでは公開されておらず、ここにあるものは、そのソースコードの使用、改変、配布を許可するものではありません。

公開済みのリリースバイナリをダウンロードし、自分のマシンで実行することができます。これにより、それらのバイナリを自分のコンピュータにコピーして使用することが書面により許可されます。それ以外の権利は付与されません。

© euxarist 2026。すべての権利は留保されます。
