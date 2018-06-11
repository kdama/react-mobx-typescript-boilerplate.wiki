# Get Started

初めて開発を行う際に必要な作業を説明します。

## 環境構築

1. 以下をインストールします。
    
    - [Node.js](https://nodejs.org/) (8.9+)
      - LTS と書かれたバージョンを推奨します。
    - [Google Chrome](https://www.google.co.jp/chrome/browser/desktop/) (52+)

2. npm のネットワーク接続が正常であることを確認します。
     
    ```sh
    > npm view npm repository.url
    ```
    上のコマンドに対して次の出力が得られたことを確認してください。
    ```
    git+https://github.com/npm/npm.git
    ```

3. Yarn をインストールします。

    ```sh
    > npm i -g yarn
    ```

    備考: ウイルスバスターのインストールされている Windows 環境では、Yarn 公式の msi インストーラーから Yarn をインストールした場合に、`yarn` の実行に失敗するケースがあることを確認しています。そのため、ここでは npm 経由で Yarn をインストールしています。


4. リポジトリを `clone` します。

    ```sh
    > git clone https://github.com/ricoh/react-mobx-typescript-boilerplate
    > cd react-mobx-typescript-boilerplate
    ```

5. 依存パッケージをインストールします。ネットワークの状態によっては数十分掛かることがあります。

    ```sh
    > yarn
    ```

    - `error` メッセージが表示された場合、Yarn のキャッシュが壊れている可能性があります。次のようにすると修復できることがあります。
      1. `yarn cache clean` を実行します。
      1. `node_modules` ディレクトリを削除します。
      1. `yarn` を実行します。

    - それでも失敗した場合は、環境構築に失敗している可能性があります。1. 〜 4. を見直してください。

6. 環境構築の成功を確認するために、ビルドを実行します。

    ```sh
    > yarn build
    ```

    - ビルド後、`build/dist/bundle.js` ファイルの存在を確認してください。このファイルが生成または更新されていれば、ビルドに成功しています。
    - `error` メッセージが表示された場合、ビルドに失敗しています。

7. 環境構築の成功を確認するために、テストを実行します。

    ```sh
    > yarn test
    ```

    - テスト結果の示す `failed` 数が `0 failed` であれば、ビルドに成功しています。
    - テスト結果の示す `failed` 数が `1 failed` 以上であれば、テストに失敗しています。
    - `error` メッセージが表示された場合、テストに失敗しています。

# 開発

## エディタ

開発では主に TypeScript を扱います。特に拘りがなければ、TypeScript エディタとして [Visual Studio Code](https://code.visualstudio.com/) の利用を推奨します。

## コーディング

### TypeScript

このリポジトリには、[TSLint](https://palantir.github.io/tslint/) や [Prettier](https://prettier.io/) をベースとした TypeScript コーディングスタイルが存在します。
このコーディングスタイルは `tslint.json` および `.prettierrc` に記述され、ビルドまたはテストを行う度に検査されます。

TypeScript ソースコードやテストコードの一部がこのコーディングスタイルに違反すると、CI によるチェックに失敗します。

## 開発用サーバ

開発のために、ローカル PC 上にサーバを立てることができます。
コーディングの際には、この開発用サーバを起動させておくことをお勧めします。

```sh
> yarn start
```
