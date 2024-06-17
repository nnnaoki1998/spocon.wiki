## コンポーネント分類

### Atoms

- これ以上分けられない単位
- ex. ボタン、テキストフィールドなど

### Molecules

- Atoms を複数個使った再利用性のあるコンポーネント
- ex. 入力フォーム（ラベル+テキストフィールド）、チャットのメッセージフィールド、セレクトフィールド
    - セレクトフィールドは複数のmuiのパーツを使って表現するが、これもMoleculesにする？
        - 複数の部品を扱うのであればMoleculesにする
        - そのためセレクトフィールドもMolecules

### Organism

- MoleculesやAtomsを組み合わせて１つの明らかな機能を持つコンポーネント
- コンポーネントに必要なデータを取得して、MoleculesやAtomsに渡す
- ex. チーム情報入力欄（チーム編集画面、チーム登録画面）、ヘッダー、サイドバー

### Templates

- OrganismsやMoleculesを組み合わせてページの枠組みを構成するコンポーネント
- レイアウトやコンポーネントの配置に焦点を当てる
- ex. Header, Footer, Sidebar, MainContentAreaなどのOrganismsを含むページの骨組み

### Pages

- ページのエンドポイントになるコンポーネント
- ページで必要なデータを取得して下位コンポーネントに渡す
- ex. Templatesを囲むタグとTemplatesに必要なデータを渡す骨組み

## ロジックを呼び出すコンポーネント

各コンポーネントの責務を区別して、コンポーネントの再利用性を高めるため、Atoms、Molecules、Templatesにはロジックは書かず、Pages、Organismsにロジックを持つように設計する。

> Atoms, Molecules, Templates は**レイアウトとしてのまとまり**、Organisms と Pages は**コンテンツベースでのまとまりとする。**
Atoms, Molecules, Templates は**ユーザーインターフェース**や、親コンポーネントから渡された**データをどう表示するかに専念**する。
Organisms と Pages はコンテンツに関心が高い。API や store など**データの取得・変更の責務を持つ。**
> 

参考記事

https://qiita.com/d2cid-kimura/items/4aee84da42131f40b808