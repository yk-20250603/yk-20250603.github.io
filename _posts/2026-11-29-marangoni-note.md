---
title: "マランゴニ数のメモ（数式とコードのサンプル）"
summary: "数式（MathJax）とコードブロックの表示例。"
tags: [研究メモ, マイクロ波]
math: true
---

数式を使う記事は、先頭に `math: true` を書きます。

界面張力の温度依存性によって駆動される流れの強さは、マランゴニ数

$$
Ma = -\frac{\partial \sigma}{\partial T}\,\frac{\Delta T\, L}{\mu\, \alpha}
$$

で評価できます。ここで $$\sigma$$ は界面張力、$$\mu$$ は粘度、$$\alpha$$ は熱拡散率、$$L$$ は代表長さです。

（kramdown の仕様で、文中の数式も `$$...$$` で囲みます。段落として独立させると別行立て数式になります。）

## Python で見積もる

```python
dsigma_dT = -1.5e-4   # N/(m K)  水の概略値
dT, L = 5.0, 1.0e-2   # K, m
mu, alpha = 1.0e-3, 1.4e-7

Ma = -dsigma_dT * dT * L / (mu * alpha)
print(f"Ma = {Ma:.2e}")
```

## Fortran90 の例

```fortran
program marangoni
  implicit none
  real(8) :: dsigma_dT, dT, L, mu, alpha, Ma
  dsigma_dT = -1.5d-4; dT = 5.0d0; L = 1.0d-2
  mu = 1.0d-3; alpha = 1.4d-7
  Ma = -dsigma_dT*dT*L/(mu*alpha)
  print '(a,es10.3)', 'Ma = ', Ma
end program marangoni
```
