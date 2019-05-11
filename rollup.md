## 概要





## セットアップ
nodeのモジュールを読めるようにするため プラグインの導入は必須
```
npm i -D rollup rollup-plugin-node-resolve rollup-plugin-commonjs
```
以下のように設定ファイル `rollup.config.js` を作っておくと `$ npx rollup -c` で実行できる

```a.js
import nodeResolve from 'rollup-plugin-node-resolve';
import commonjs from 'rollup-plugin-commonjs';
export default {
  input: './main.js',
  output: { file: './bundle.js', format: 'cjs' },
  plugins: [nodeResolve(), commonjs()],
};
```
