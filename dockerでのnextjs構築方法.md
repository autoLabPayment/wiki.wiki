
# 構築の手順
大体は下の参考資料通りに構築すればよい．
**ただし二箇所の修正点がある．**

[参考資料](https://zenn.dev/tkakmtst/articles/44d857610165d8)

この資料で修正する場所

docker-compose.yml
```
version: '3'

services:
  app:
    build: ./
    volumes:
      - ./src:/usr/app
    command: sh -c "cd my-app && yarn dev"
    ports:
      - "3000:3000"
```

typescriptを利用するときのコマンド
```
docker-compose run --rm app yarn create react-app my-app --template typescript
```