# 関連サイト

- [ジャパンサーチAPIを利用したWebアプリケーション作成チュートリアル](https://lab.ndl.go.jp/data_set/tutorial/app_tutorial/)
- [Japan Search 非公式サポートページ - ジャパンサーチ [利活用スキーマ] unofficial support page](https://www.kanzaki.com/works/ld/jpsearch/)

# 初級編

## クエリ集

### タイトルに"富士山"を含むアイテム

https://jpsearch.go.jp/rdf/sparql/easy/?query=SELECT+DISTINCT+*+WHERE+%7B%0D%0A%09%3Fs+rdfs%3Alabel+%3Flabel+.+%0D%0A%09%3Flabel+bif%3Acontains+%22%27%E5%AF%8C%E5%A3%AB%E5%B1%B1%27%22%0D%0A%7D%0D%0ALIMIT+10

### ジャパンサーチ利活用スキーマからサムネイル画像とコンテンツのURLを取得する

- [Snorql](https://jpsearch.go.jp/rdf/sparql/easy/?query=PREFIX%20jps%3A%20%3Chttps%3A//jpsearch.go.jp/term/property%23%3E%0APREFIX%20schema%3A%20%3Chttp%3A//schema.org/%3E%0APREFIX%20chname%3A%20%3Chttps%3A//jpsearch.go.jp/entity/chname/%3E%0ASELECT%20%3Fcho%20%3Fimage%20%3FassociatedMedia%20WHERE%20%7B%0A%20%20%20%20%3Fcho%20schema%3Aimage%20%3Fimage%3B%0A%20%20%20%20%20%20%20%20jps%3AsourceInfo/schema%3Aprovider%20chname%3A%E6%B0%B4%E7%A0%94%E6%A9%9F%E6%A7%8B%E5%9B%B3%E6%9B%B8%E8%B3%87%E6%96%99%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E3%82%A2%E3%83%BC%E3%82%AB%E3%82%A4%E3%83%96%20.%0A%20%20%20%20optional%20%7B%0A%20%20%20%20%20%20%20%20%3Fcho%20jps%3AaccessInfo/schema%3AassociatedMedia%20%3FassociatedMedia%20.%0A%20%20%20%20%7D%0A%7D%20limit%201000%20offset%200&format=json&output=json&results=json)
- [Google Colab](https://colab.research.google.com/github/nakamura196/ndl_ocr/blob/main/%E3%82%B8%E3%83%A3%E3%83%91%E3%83%B3%E3%82%B5%E3%83%BC%E3%83%81%E5%88%A9%E6%B4%BB%E7%94%A8%E3%82%B9%E3%82%AD%E3%83%BC%E3%83%9E%E3%81%8B%E3%82%89%E3%82%B5%E3%83%A0%E3%83%8D%E3%82%A4%E3%83%AB%E7%94%BB%E5%83%8F%E3%81%A8%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%81%AEURL%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B.ipynb)


# 中級編（主にGoogle Colabによる実行）

- [ジャパンサーチのRDFストアを対象したSPARQLチュートリアル](https://colab.research.google.com/github/nakamura196/ndl_ocr/blob/main/%E3%82%B8%E3%83%A3%E3%83%91%E3%83%B3%E3%82%B5%E3%83%BC%E3%83%81%E3%81%AERDF%E3%82%B9%E3%83%88%E3%82%A2%E3%82%92%E5%AF%BE%E8%B1%A1%E3%81%97%E3%81%9FSPARQL%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB.ipynb)

- [rdf:type（とrdf:subClassOf）を主対象にしたジャパンサーチへの問い合わせ例](https://colab.research.google.com/github/nakamura196/ndl_ocr/blob/main/%E4%BE%8B%EF%BC%88%E3%82%BF%E3%82%A4%E3%83%97%EF%BC%89.ipynb)

  - [デモ動画](https://user-images.githubusercontent.com/5351691/169182132-f5e34040-19fa-47de-8cd7-2e2aec219529.mp4)

- [日英対訳データを作成する](https://colab.research.google.com/github/nakamura196/ndl_ocr/blob/main/%E6%97%A5%E8%8B%B1%E5%AF%BE%E8%A8%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B.ipynb)

# 上級編（ウェブアプリケーション）

- [Gallery · nakamura196/jpsearch Wiki](https://github.com/nakamura196/jpsearch/wiki/Gallery)

- [JPS自動ギャラリー](https://nakamura196.github.io/jpsearch2/)
  - ジャパンサーチ利活用スキーマを用いたギャラリーの自動生成の試み

# その他
- [Snorqlのカスタマイズ方法](https://github.com/nakamura196/ndl_ocr/wiki/Snorql%E3%81%AE%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E6%96%B9%E6%B3%95)




