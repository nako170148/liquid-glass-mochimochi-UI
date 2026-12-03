# Liquid Glass × Mochimochi UI

ガラスの質感（Liquid Glass）に、押すとつぶれる「もちもち」な弾力を組み合わせたUIデモです。
単一の HTML ファイル（依存ライブラリなし）で動きます。

**Demo:** https://nako170148.github.io/liquid-glass-mochimochi-UI/

## 含まれるコンポーネント

| コンポーネント | 動き |
| --- | --- |
| ぷにぷにボタン | 押すとつぶれ、離すとぷるんと揺れる |
| もちトグル | ノブが伸びながら移動してON/OFFを切り替える |
| ぷるぷるカード | 押すとつぶれ、離すと揺れ戻る |
| 水滴ドロップ | ドラッグすると液体のように伸びる |

## 使い方

`index.html` をブラウザで開くだけです。

## 技術メモ

- `backdrop-filter` によるすりガラス表現
- CSS の `@keyframes` と `cubic-bezier` によるジェリーのような弾力アニメーション
- Pointer Events によるマウス・タッチ両対応
