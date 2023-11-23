# lint について
[eslint](https://eslint.org/)を使用しています  
/admin と /user の両方に入っています

## コマンドについて

```
$ yarn run lint
show problems

$ yarn run lint-check
Automatically fix problems without saving the changes to the file system

$ yarn run lint-fix
Automatically fix problems
```

circleciで`yarn run lint` が実行されるようになっています。

## auto fix できないエラーについて
`yarn run lint-fix` で、自動でコードの修正ができますが、導入時にいくつか auto fix できないエラーがあり、同じところで時間を取られないようにいくつかまとめておきました

### jsファイル
- `1:1   error  'require' is not defined                  no-undef`  
グローバルに定義された require などが not defined となった場合、`.eslintrc.json` の globals に定義をする

- `error  Unexpected console statement              no-console`  
`console.log` や `console.error` を使用するとeslint上ではエラーとなる。デバッグログの消し忘れを防ぎたいので無効にはしていない。  
このエラーを無視する場合には上の行に `/* eslint-disable no-console */` と記載をすればルールが無効化される

### [vueファイル](https://eslint.vuejs.org/)
- [`warning  Prop "id" should define at least its type                     vue/require-prop-types`](https://eslint.vuejs.org/rules/require-prop-types.html)  
props には型を定義しないといけなく、且つ `required/default value` が必要  

- [`error    Elements in iteration expect to have 'v-bind:key' directives  vue/require-v-for-key`](https://eslint.vuejs.org/rules/require-v-for-key.html)  
`v-for` を使用する場合にはidなど一意となる key をつける必要がある。`<template>` には key をつけられないので注意。  

### 参考
[eslintの導入と各JSファイルのフォーマットの修正](https://github.com/MarketingApplications/otonari/pull/767)にて導入をしてエラーの解消を個別行なった  
そのほか細かいエラーなどでわからないことがあれば参考になるかもしれない