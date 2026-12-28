LinkForge C
C プロジェクト（.c / .h）の依存関係スキャン、関数抽出、呼び出し元の集約、循環参照の検出、依存グラフの可視化、およびヘッダファイル（.h）の自動／ブロック更新出力を行うネイティブ Windows GUI ツールです。外部の必須 INI ファイルを持たず、単一 EXE での軽量運用を前提としています。

主な機能
非同期プロジェクトスキャン（重複起動防止と上限制御：最大 10,000 ファイル、深度 64、8 MiB/ファイル）

ローカル インクルード解析、関数抽出、呼び出し元集約、反復型 DFS による循環参照検出

依存グラフ操作（左ドラッグでノード移動・エッジ選択、中ドラッグでパン、ホイールでズーム 0.5x〜2.0x）

ヘッダ出力（AUTO_BLOCK / OVERWRITE / CREATE_ONLY、extern "C" ガード対応）

表示切替（.c / .h フィルタ、ディレクトリ別グルーピング、行番号・利用元ペイン・グラフ・循環強調、フォントサイズ 9pt / 11pt / 13pt、Aero / Classic テーマ、日本語／英語切替）

使い方
LinkForge.exe を起動します。

パス入力欄にプロジェクトディレクトリを指定するか、「参照...」または「ファイル > 開く」からディレクトリを選択します。

「スキャン」を押して依存関係を解析します。

左の一覧からファイルを選ぶと、中央に関数一覧、下に呼び出し元、右に依存グラフが表示されます。

関数一覧をダブルクリックするか「全選択」「全解除」で出力対象を絞り込み、「ヘッダ出力...」から出力モードと保存先を選んで .h を生成します。

設定保存（条件付きレジストリ方式）
HKEY_CURRENT_USER\Software\LinkForgeC\Settings が存在するときだけ設定を読み書きします。キーが存在しない場合は自動作成せず、メモリ上の既定値のみで動作します。

有効化：reg add "HKCU\Software\LinkForgeC\Settings" /f

確認：reg query "HKCU\Software\LinkForgeC\Settings"

削除（一時利用へ戻す）：reg delete "HKCU\Software\LinkForgeC" /f

保存される値：

lang（REG_DWORD）：0 = JA、1 = EN

theme（REG_DWORD）：0 = Aero、1 = Classic

font_pt（REG_DWORD）：9 / 11 / 13

group_by_dir（REG_DWORD）：0 / 1

show_line_numbers（REG_DWORD）：0 / 1

show_usage_pane（REG_DWORD）：0 / 1

show_graph_pane（REG_DWORD）：0 / 1

highlight_cycles（REG_DWORD）：0 / 1

last_dir（REG_SZ）：前回保持したディレクトリパス

注意点
#ifdef などのプリプロセッサ条件分岐や関数ポインタ経由の呼び出しは、静的解析から漏れる場合があります。

.git、.vs、.vscode、build、out、bin、obj、node_modules、third_party、appdata、windows、programdata とシンボリックリンクは走査対象外です。

雑なところもありますが、どうかよろしくお願いします。

Copyright
Copyright (c) 2026 葛野将輝