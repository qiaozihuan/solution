# [P15688 [ICPC 2023 Jakarta R] Grid Game 2](https://www.luogu.com.cn/problem/P15688)

## 题目描述

有一个 $10^9 \times 10^9$ 正方形网格，第 $i$ 行第 $j$ 列记为 $(i, j)$。  
现有 $n$ 个互不相同的格子 $\{(x, y)_n\}$，每个格子初始都为黑色。  
有两个人轮流操作，一次操作可以选定一个黑格 $(r, c)$，然后对所有 $0 \leq i, j < \min\{r, c\}$ 反转 $(r - i, c - j)$ 的颜色。不能操作者输。  
假设两人足够理智，求最后谁会赢。

## 解法说明

把每个黑色格子都视为一个子游戏，容易发现两个相同的子游戏没有效果，这对应了“黑格翻转颜色变为白格”的过程。因此，不同子游戏间互不干扰，只需分别求出其 SG 值。

记黑格 $(r, c)$ 的 SG 值为 $\operatorname{SG}(r, c)$，归纳可知值不超过 $1$，因此有如下递推式：
$$$
\displaystyle
\operatorname{SG}(r, c)=\lnot\bigoplus_{i=0}^{\min\{r, c\}-1}\bigoplus_{j=[i=0]}^{\min\{r, c\}-1} \operatorname{SG}(r - i, c - j)
$$$
并定义 $\operatorname{SG}(r, 0) = \operatorname{SG}(0, c) = 0$。

若再记 $\operatorname{SG}$ 二维前缀和为 $pre_{r, c}$，化简后有如下关系：
$$$
pre_{r, c} = \lnot pre_{\min\{r, c\}, |r - c|} \\
\operatorname{SG}(r, c) = pre_{r, c} \oplus pre_{r - 1, c} \oplus pre_{r, c - 1} \oplus pre_{r - 1, c - 1}
$$$

若我们递归地求 $pre_{r, c}$，则该过程实为更相减损法。优化为辗转相除法，时间复杂度为 $\Theta(n\log V)$，可以通过本题。

## 代码实现

```cpp line-numbers
#include <bits/stdc++.h>

using std::cin;
using std::cout;

bool Q(int x, int y) {
  bool res = false;
  while (x) {
    res ^= ((y / x) & 1);
    auto t = y % x;
    y = x;
    x = t;
  }
  return res;
}

int n;

int main() {
  cin.tie(nullptr)->sync_with_stdio(false);
  cin >> n;
  bool SG = false;
  for (int i = 1, x, y; i <= n; ++i) {
    cin >> x >> y;
    SG ^= Q(x - 1, y - 1) ^ Q(x - 1, y) ^ Q(x, y - 1) ^ Q(x, y);
  }
  cout << (SG ? "FIRST" : "SECOND");
}
```
