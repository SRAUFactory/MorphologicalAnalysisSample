# Morphological Analysis Sample

Go の日本語形態素解析エンジンである [kagome](https://github.com/ikawaha/kagome) を利用した、シンプルな形態素解析のサンプルプログラムです。

## 概要
テキストファイルを読み込み、行ごとに日本語の文章を解析して、単語の表層形（Surface）と品詞などの素性（Features）をタブ区切りで出力します。

## 必要要件
- Go 1.27.4 以上

## 使い方

### 実行方法
解析対象のテキストファイルを指定してプログラムを実行します。

```bash
go run kagome.go <解析対象ファイルのパス>
```

#### 実行例
解析したいテキストファイル (`input.txt`)：
```text
すもももももももものうち。
```

実行コマンドと出力：
```bash
$ go run kagome.go input.txt
BOS
すもも	名詞,一般,*,*,*,*,すもも,スモモ,スモモ
も	助詞,係助詞,*,*,*,*,も,モ,モ
もも	名詞,一般,*,*,*,*,もも,モモ,モモ
も	助詞,係助詞,*,*,*,*,も,モ,モ
もも	名詞,一般,*,*,*,*,もも,モモ,モモ
の	助詞,連体化,*,*,*,*,の,ノ,ノ
うち	名詞,非自立,副詞可能,*,*,*,うち,ウチ,ウチ
。	記号,句点,*,*,*,*,。,。,。
EOS
```

## 使用ライブラリ
- [github.com/ikawaha/kagome/v2](https://github.com/ikawaha/kagome) (v2.11.1)
- [github.com/ikawaha/kagome-dict/ipa](https://github.com/ikawaha/kagome-dict) (v1.2.6、IPA 辞書)
