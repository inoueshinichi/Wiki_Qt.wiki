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
