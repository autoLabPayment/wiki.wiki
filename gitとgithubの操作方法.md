## 初期設定
1. gitをインストールしてsshを設定する
2. 以下のコマンドを実行
```bash
git clone git@github.com:autoLabPayment/system.git
```

## 開発の流れ
以下の1~5を繰り返す

1. mainを最新にする
```bash
git switch main
git pull origin main
```

2. issueに対応したブランチを作成する
```bash
git checkout -b [issue番号]-[自分の名前]
# 例 git checkout -b 1-ryo
```

3.開発した内容をadd,commit
```bash
git add [反映させたいファイルのパス]
git commit -m "[コミットの内容]"
```

4.リモートに反映させる
```bash
git push origin [issue番号]-[自分の名前]
# 例 git push origin 1-ryo
```

5.githubでPRを作成

## その他
本当はbranchとかcommitの規則に従うべきだけど，今はサボってます．

下の内容を知ってると便利
* git status
* git reset
* git log
* git diff
* git grep
* git stash
* HEADとoriginについて