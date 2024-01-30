# インストール方法
_※ .NET Framework 4.7.2 がインストールされていない場合、別途そのインストールが必要です。Windows Update等で .NET Framework 4.7.2 をインストールしてください。_

適当なフォルダに展開してください。
展開して出てくる以下のファイルが、最低限必要なファイルです。他は消しても問題ありません。

| wptscs.exe | 実行ファイル |
| ---------- | ---------- |
| ja/wptscs.resources.dll | 日本語リソースdll |
| hmlib.dll | 共通ライブラリdll |
| wptscs.exe.config | デフォルト値やプログラム的な設定ファイル |
| Wikipedia.xml | Wikipedia用の設定ファイル |
| Wikitravel.xml | Wikitravel用の設定ファイル |
| Wiktionary.xml | Wiktionary用の設定ファイル |

アプリケーション上で設定した内容は、上記設定ファイルには反映されません。ユーザーごとのフォルダに出力されます。  
設定ファイルを直接修正、または削除して初期値に戻したい場合は、下記のようなパスにあるファイルを更新してください（以下はVistaの例）。

* `C:\Users\[ユーザー名]\AppData\Roaming\Honememo\Wikipedia 翻訳支援ツール\[バージョン番号]\Wikipedia.xml`
* `C:\Users\[ユーザー名]\AppData\Local\Honememo\wptscs.exe_[～]\[バージョン番号]\user.config`

# 警告が表示される場合
Windows 10などの場合、wptscs.exeの実行時に「[WindowsによってPCが保護されました](https://faq.nec-lavie.jp/qasearch/1007/app/servlet/qadoc?QID=020594)」という警告メッセージが表示される可能性があります。この場合、ダウンロードしたファイルが信用できるかをご自身で判断した上で、「詳細情報」→「実行」で実行してください。

# バージョンアップ方法
インストールしたファイルを上書きしてください。  
設定ファイルの互換性がある場合、初回起動時に古い設定ファイルを自動的に読み込みます。  
互換性が無い場合は、引き継がずそのまま起動します。

# アンインストール方法
展開したファイルと必要ならユーザーごとの設定ファイルを削除してください。レジストリ等は一切いじりません。
