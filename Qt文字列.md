# Qtの文字列操作の基本
+ Qt4からソースファイルの文字コードはUTF-8がデフォルト.

## 文字列リテラルのQStringへの変換
+ tr()
+ QString::fromLocal8bit()
+ QString::fromLatin1()
+ QString::fromUtf8()
```
QString str1 = tr("日本語など");
QString str2 = QString::fromLocal8bit("日本語など"); // Systemロケールで定義された文字コード (WindowsだとShift-JIS, その他は, UTF-8)
QString str3 = QString::fromLatin1("inoue.shinichi.1800"); // Ascii文字コード
QString str4 = QString::fromUtf8("こんにちは"); // UTF-8文字コード
```

## UTF-8文字コードで渡すべきQt関数
+ QString(const char*)
+ QDebug::operator<<(const char*)
```
QDebug::operator << QString::fromUtf8("日本語のUTF-8文字列");
```

## VisualStudioでコーディングする場合の文字列リテラルについて
Windowsの`VisualStudio`を使用する場合, ソースファイルにハードコードされた文字列リテラルは<br>
ソースファイルの文字コードが`Shift-JIS`または`UTF-8`であるかに関わらず, <br>
Shift-JIS(ロケールの文字コード@システムレベルでUTF-8にもできる)に変換されてコンパイルされる. <br>
そのため, Qt5で文字化けする場合が多々ある.
+ 対策方法は, 下記.

### 1. `#pragma execution_character_set("utf-8")`を使用する
+ コンパイル時のソースコードの文字コードをロケール文字コード(=Shift-JIS)ではなく, UTF-8にできる.

### 2. QString::fromLocal8bit()を使用する
+ 文字列リテラルを適切なQStringに変換しておけば, その後の処理で心配する必要はない.
+ 記述量が増えるが, 短いマクロで対応可能.

### 3. `\x`でエンコーディングする
+ 面倒だが `\x`でエンコードしておけば, 文字列リテラルの内容がShift-JISへ変換されることはない.
+ ただし, 直接`\u`でUnicodeのコードポイントを指定した場合, Shift-JISに変換されてしまう.
```
const char* str1 = "あいう"; // to Shift-JIS
const char* str2 = "\u3042\u3044\u3046"; // to Shift-JIS
const char* str3 = "\xE3\x81\x82\xE3\x81\x84\xE3\x81\x86"; // to UTF-8
```

## QtCreatorとUTF-8
+ VisualStudiodeでUTF-8なソースファイルのビルドにはファイルの先頭にBOM(いわゆるBOM付きUTF-8)が埋め込まれている必要がある.
+ QtCreatorのソースファイルはファイルの先頭にBOMはつかない(純粋なUTF-8ファイル)
```
「ツール」→「オプション」でオプションダイアログを表示し、
「テキストエディタ」→「動作」タブの「ファイルの文字コード」のところを変更する。
「UTF-8 BOM」で BOM を UTF-8 のファイルでは常に追加するような設定が可能である。

また、編集中のファイルに対しては右クリックからコンテキストメニューを表示して、
「保存時に UTF-8 BOM を追加」を選択することで UTF-8 BOM を追加することができる。
```