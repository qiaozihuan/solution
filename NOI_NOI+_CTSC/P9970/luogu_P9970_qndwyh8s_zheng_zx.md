## P9970 [THUPC 2024 初赛] 套娃

[题目传送门](https://www.luogu.com.cn/problem/P9970)

### 分析

---

~~在我把脑子烧掉之前~~，得到了一个神奇的结论：对于 $(l,r)$ 为 $\operatorname{mex}_{l,r}$ 的矩形，其中按颜色分割得到的矩形数是 $O(n)$ 级别的。

**证明**：我们考虑找出这些矩形的过程，可以先求出每个后缀的 $\operatorname{mex}$，再考虑删点，删点过程是对 $\operatorname{lst}_{a_i}$ 到 $i$ 的位置和 $a_i$ 取 $\operatorname{min}$，又由于 $\operatorname{mex}$ 序列是单调不增的，于是最多只会改变一段后缀，前面不会改变，所以每次操作只会新增 $1$ 个区间，实现同理用 $\operatorname{odt}$ 维护即可。
