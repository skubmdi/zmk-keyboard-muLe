# zmk-keyboard-muLe
このリポジトリは自作キーボード [skubmdi/muLe](https://github.com/skubmdi/muLe) のZMK Shield定義です。  
ビルドやキーマップのカスタマイズを行う場合は、リポジトリ [zmk-config-muLe](https://github.com/skubmdi/zmk-config-muLe) をフォークして使用してください。

## 使用方法
### 1. ZMKモジュールとして追加
```yaml
# west.yml
manifest:
  remotes:
    - name: skubmdi
      url-base: https://github.com/skubmdi
  projects:
    - name: zmk-keyboard-muLe
      remote: skubmdi
      revision: [任意のバージョン]
      import: west.yml
  self:
    path: config
```
