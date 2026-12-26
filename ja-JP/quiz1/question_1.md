## ふくしゅう

3つの問題に答えてください。正解にやくだつヒントがあります。

質問の後、**答えを確認する**を押してください。

がんばってね！

--- question ---
---
legend: Question 1 of 3
---

ゲームの動きを制御するために、多くの `if` ステートメントを使いました。中には、 `and` を使って一度にいくつもの条件を調べるなど、より複雑な条件を持ったものもありました。次の条件分岐コードを動かした場合、出力はどのようになると思いますか？

```python
score = 5000
lives = 2

if score >= 5000 and lives >= 3:
  print('素晴らしい飛行です!')

if score >= 5000: 
  print('よくできました!')
  if lives > 1:
    print('どんどん行きましょう!')
  else:
    print('でも気をつけてください!')

elif lives > 1:
  print('がんばりましょう!')

else:
  print('基地に向かいましょう!')
```

--- choices ---

- ( )
```
Great flying!
```
  --- feedback ---

`score >= 5000` は真ですが、 `and` 条件では両方の条件が真でなければならず、 `lives >= 3` は偽です。

  --- /feedback ---

- (x)
```
Doing well!
Keep going!
```
  --- feedback ---

正解です。 `score >= 5000` が真であり、ネストされた `if` ステートメントの `lives > 1` も真です。

  --- /feedback ---

- ( )
```
Doing well!
```
  --- feedback ---

おしい！プログラムが実行されたときに真であると判断される条件は `score >= 5000` だけではありません。

  --- /feedback ---

- ( )
```
Push harder!
```
  --- feedback ---

`lives > 1` は真です。 `if`/`elif`/`else` ステートメント内で最初に真と判断された条件のコードだけが実行されます。 `lives > 1` は真と判断される最初の条件ではありません。

  --- /feedback ---

--- /choices ---

--- /question ---
