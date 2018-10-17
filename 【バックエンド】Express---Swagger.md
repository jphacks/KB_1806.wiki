# Swagger とは
APIドキュメントを ”いい感じ” に表示してくれるいいやつ。

しかも、表示だけじゃなくて、**テストも可能**。

どうやって表示するAPIを決めるのかと言うと、
JSONもしくはYAML形式でAPIの仕様を定義してやるだけでいい。

> 参考サイト： [Swaggerの概要をまとめてみた。](https://qiita.com/gcyata/items/342073fa7607fd4082bd)

# Express に Swagger を導入
今回使うのは下記2つのライブラリ

- swagger-jsdoc （[公式リファレンス](https://www.npmjs.com/package/swagger-jsdoc)）
  - Express内にて、アノテーション形式でAPIの仕様を記述すると、サーバ起動時に自動でSwagger用のJSONファイルを出力してくれる。

- swagger-ui-express （[公式リファレンス](https://www.npmjs.com/package/swagger-ui-express)）
  - Swagger用のJSONファイルをもとにAPIドキュメントを表示してくれる。

上記2つのライブラリはそれぞれ
- Swagger用JSONファイル作成する役割
- Swagger用JSONファイルからAPIドキュメントを表示する役割

を担うライブラリであり、これら2つライブラリを組み合わせることで、簡単にAPIドキュメントを作成できる。