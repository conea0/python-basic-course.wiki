# Home

## 定義

### タスク番号とは

- [curriculum.md]()を参照する。
- part1の1(print)の場合は`1_001`とする。
- part1の場合は`1`とする。

### カリキュラムとは
- 学習のロードマップを示す。

## タスクの進め方

1. issueを見る。
2. vscodeを開いてpullする。
3. feature/<タスク番号>ブランチを作成してcheckoutする。以下のコマンドで作成と移動を同時に行うことができる。
```sh
git checkout -b feature/<タスク番号>
```
4. テンプレートに沿って作業を進める。
5. ファイル単位でコミットする。
6. feature/<タスク番号>にプッシュする。
7. feature/<タスク番号>からdevelopにプルリクエストを作成する。([レビューの依頼](https://github.com/conea0/python-basic-course/wiki/%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AE%E4%BE%9D%E9%A0%BC))
8. issueをクローズする。
  - プルリクエストのメッセージに`close #<issueのタイトル>`を含めるとissueがクローズされる。

### 進捗報告について
担当のissueで、その日の進捗を報告する。
やり方は[進捗報告の仕方](https://github.com/conea0/python-basic-course/wiki/%E9%80%B2%E6%8D%97%E5%A0%B1%E5%91%8A%E3%81%AE%E4%BB%95%E6%96%B9)を参照。