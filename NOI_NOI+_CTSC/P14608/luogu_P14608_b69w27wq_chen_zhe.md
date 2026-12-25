**这是官方题解的 AI 中文翻译**

我们将采用 **分治** 原则离线处理查询。具体来说，编写一个递归函数，接受 $1 \le \mathrm{lf} \le \mathrm{rg} \le n$，并在条件 $\mathrm{lf} \le l \le r \le \mathrm{rg}$ 下获取查询 $(l, r)$ 的答案。设 $\mathrm{m} = \lfloor\frac{\mathrm{lf}+\mathrm{rg}}{2}\rfloor$，则该函数递归地处理不包含 $m$ 的查询 $(l, r)$。剩下的问题是处理满足 $\mathrm{lf} \le l \le m \le r \le \mathrm{rg}$ 的查询 $(l, r)$。

为此，我们使用常规方法（通过二分搜索或线段树 / 树状数组）计算前缀 $[a_m, \ldots, a_{\mathrm{rg}}]$ 和后缀 $[a_{\mathrm{lf}}, \ldots, a_{m-1}]$ 上的最长递增子序列长度。假设区间 $(a_l, \ldots, a_r)$ 被分成两部分，且这两部分中的递增子序列长度分别为 $x, y \ge 1$。显然，该查询的答案位于区间 $[\max(x, y), x + y]$ 内。如果 $x = y = 1$，则需要检查子数组 $a_l, \ldots, a_r$ 是否严格递减；在所有其他情况下，$\lfloor\frac{\max(x, y) + (x + y)}{2}\rfloor$ 是一个足够好的近似值。

实际上，一方面有 $\lfloor\frac{\max(x, y) + (x + y)}{2}\rfloor \le \frac{\max(x, y) + (x + y)}{2} \le \frac{3}{2}\max(x, y)$，另一方面当 $\max(x, y) \ge 3$ 时：$\lfloor\frac{\max(x, y) + (x + y)}{2}\rfloor \ge \frac{\max(x, y) + (x + y) - 1}{2} \ge \frac{2}{3}(x+y)$；通过枚举情况可知，当 $\max(x, y) = 2$ 时也有 $\lfloor\frac{\max(x, y) + (x + y)}{2}\rfloor \ge \frac{2}{3}(x+y)$。

总的时间复杂度由公式 $T(n) = 2T(n/2) + \mathcal{O}(n\log n)$ 计算得出，因此算法的时间复杂度为 $\mathcal{O}(n\log^2 n)$。
