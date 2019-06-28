## develop flow
### 

<details><summary>develop flow start</summary>

<br>新たな開発用ブランチを `develop branch` をベースとして作成し、開発用ブランチにスイッチします。 <br>

```
git checkout -b feature/<branch_name>#{issue_no}
```
```
git flow feature start <branch_name>#{issue_no}
```
<img width="310" alt="スクリーンショット 2019-04-04 11 36 28" src="https://user-images.githubusercontent.com/2672655/55526451-2080a980-56d0-11e9-9ffb-c3e5512588a9.png">

</details>

<details><summary>develop flow finish</summary>


<br>開発が終了したら `feature branch` を `develop` にマージします。<br>
この作業は `pullrequest` より 行います。<br>

<img width="309" alt="スクリーンショット 2019-04-04 11 36 36" src="https://user-images.githubusercontent.com/2672655/55526452-21194000-56d0-11e9-89a2-77b7ce427220.png">

</details>

## release flow

<details><summary>release flow start</summary>

<br>リリース作業を開始するには、`develop branch` から `release branch` を作成します<br>

```
git checkout -b release/#{revision_no}
```
```
git flow release start #{revision_no}
```

changelogを取得し `CHANGELOG.md` を更新<br>

```
git log `git describe --tags --abbrev=0`..HEAD --pretty=format:"  * %s"
```

<img width="314" alt="スクリーンショット 2019-04-04 11 36 48" src="https://user-images.githubusercontent.com/2672655/55526453-21194000-56d0-11e9-9f2f-a104c8d1a340.png">
<br>

</details>

<details><summary>release flow finish</summary>

<br>リリース準備の終了作業は、gitのリポジトリが大きく変化します。<br>
`release branch` を `master branch` にマージします。<br>
`release branch` を `develop branch` にマージします。<br>
この作業は `pullrequest` より 行います。<br>
`master branch` にリリース用のタグをつけます。<br>

<img width="318" alt="スクリーンショット 2019-04-04 11 37 00" src="https://user-images.githubusercontent.com/2672655/55526454-21194000-56d0-11e9-99e6-1dedd59fbc35.png">
<br>

</details>

## hotfix flow

<details><summary>hotfix flow start</summary>

<br>緊急対応の開始(緊急な不具合対応)<br>
リリース作業を開始するには、`master branch` から `hotfix branch` を作成します<br>

```
git checkout -b hotfix/#{revision_no}
```
```
git flow hotfix start #{revision_no}
```

changelogを取得し `CHANGELOG.md` を更新<br>

```
git log `git describe --tags --abbrev=0`..HEAD --pretty=format:"  * %s"
```

<img width="318" alt="スクリーンショット 2019-04-04 11 40 13" src="https://user-images.githubusercontent.com/2672655/55526455-21b1d680-56d0-11e9-8063-f9129512b997.png">

</details>

<details><summary>hotfix flow finish</summary>

緊急対応の終了作業は、'develop'と'master'のブランチをマージします。<br>
加えて、'master'ブランチは緊急対応のタグが付けられます。<br>
この作業は `pullrequest` より 行います。<br>
`master branch` にリリース用のタグをつけます。<br>

<img width="321" alt="スクリーンショット 2019-04-04 11 40 22" src="https://user-images.githubusercontent.com/2672655/55526456-21b1d680-56d0-11e9-9f9a-2db54cf875d5.png">

</details>

<br>

## Branch name

| feature | release | hotfix |
|:-----------|:-----------|:-----------|
|feature/{branch-name}#{issue-no}|release/{revision-no}|hotfix/{revision-no}|

## Versioning（Semantic Versioningとは違う方針）

X.Y.Zと言った .で区切られた3つの数字を使いVersioningを行う<br>

| X | Y | Z |
|:-----------|:-----------|:-----------|
|メジャーバージョン|マイナーバージョン|パッチバージョン|
|Xが0の時は開発段階。1以降で正式リリース|releaseブランチマージによりインクリメントされる|hotfixブランチマージによりインクリメントされる|

<br><br>
***
## Git flowイメージ
<img width="700" alt="スクリーンショット 2019-04-04 11 40 22" src="https://user-images.githubusercontent.com/2672655/55536946-0659c200-56f6-11e9-86f5-ab67782d224e.png">

<br><br>

***
## 実運用イメージ
<img width="1000" alt="スクリーンショット 2019-04-04 11 40 22" src="https://user-images.githubusercontent.com/2672655/55934886-17ae4b80-5c6d-11e9-9c68-4ef7d7adb02c.png">
