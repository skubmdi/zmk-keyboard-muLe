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
### 2. keymapファイルで任意のレイアウトを設定
左右のキー数をそれぞれ連結して定義します。 
以下４パターンを組み合わせ可能です。  
 - 6列: 25キー
 - 5列: 21/19/18キー

`&layoutL[左キー数]R[右キー数]`  
```dts
/ {
	chosen {
    // 左右25キーの場合
		zmk,physical-layout = &layoutL25R25;
	};
};
```
