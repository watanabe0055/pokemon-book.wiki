Welcome to the pokemon-book wiki!
icon
https://github.com/duiker101/pokemon-type-svg-icons


```mermaid
sequenceDiagram
    participant User
    participant TypeFilter
    participant useModel
    participant API
    participant Jotai

    User->>TypeFilter: タイプを選択
    TypeFilter->>useModel: 選択されたタイプを渡す
    useModel->>API: タイプに基づきPokémonデータを取得
    API-->>useModel: Pokémonデータを返す
    useModel->>Jotai: タイプリストPokémonを更新
    Jotai-->>TypeFilter: 更新された状態を反映
```