---
marp: true
theme: research
math: mathjax
paginate: true
---

<!-- _class: lead -->
<!-- _paginate: false -->

# 発表タイトル

氏名・所属
発表日

---

## 1自由度振動系でモデル化する

![bg right:45% contain](figures/model.svg)

$$
m\ddot{x} + c\dot{x} + kx = F(t)
$$

- $x$:変位 [m]、$F$:外力 [N]
- $m$:質量 [kg]
- $c$:減衰係数 [N·s/m]
- $k$:ばね定数 [N/m]

**成立条件**:微小変位、線形ばね

---

## 質量のみを変えて応答を比較する

| 条件 | 質量 $m$ [kg] | ばね定数 $k$ [N/m] | 減衰係数 $c$ [N·s/m] |
|---|---:|---:|---:|
| A | 1.0 | 100 | 2.0 |
| B | 2.0 | 100 | 2.0 |

初期変位と外力は両条件で同一とする
