[题目](https://www.luogu.com.cn/problem/P7511)

---

观察题目的限制 $\pi_i < \pi_{\pi'_i}$，显然下标 $i$ 的变换就是在置换环上走。

显然，置换环之间是独立的，置换环内只关注相对大小。

于是可以假设对于一个大小为 $n$ 的置换环 $C$，恰有 $k$ 个位置满足限制的方案数为 $F_{n}(k)$。

假设 $\pi'$ 中的置换环集合为 $C=\{c_1,c_2,\cdots,c_m\}$，则答案即为 $\binom{n}{|c_1|,|c_2|,\cdots,|c_m|}\sum_{\sum b_i = k}\prod F_{|c_i|}(b_i)$。

考虑 $F_n(k)$ 是什么。显然，环最小值的前驱一定不满足条件，我们可以在此处断环为链，则 $F_n(k)$ 就是这个序列的上升段恰为 $k$ 的方案数。由于环最小值一定满足条件，所以考虑下最小值所在的位置就得到：
$$
F_{n}(k)=n\left\langle\begin{matrix}n-1\\k-1\end{matrix}\right\rangle
$$
所以答案就是：
$$
\binom{n}{|c_1|,|c_2|,\cdots,|c_m|}\sum_{\sum b_i = k}\prod |c_i|\left\langle\begin{matrix}|c_i|-1\\b_i-1\end{matrix}\right\rangle
$$
然后剩下的就是如何求这个式子的值了。

---

暴力求欧拉数可以做到 $O(n^2+nk^2)$。估计有 `40pts`。

---

考虑优化，显然不同大小的置换环至多 $O(\sqrt{n})$ 种，用 $O(n\log{n})$ 求一行欧拉数就可以做到预处理部分 $O(n\sqrt{n}\log{n})$。

然后直接暴力做多项式乘算 $\sum_{\sum b_i = k}\prod |c_i|\left\langle\begin{matrix}|c_i|-1\\b_i-1\end{matrix}\right\rangle$，就可以做到 $O(n\sqrt{n}\log{n}+n^2\log{n})$。

看起来非常不优秀，但是我们可以适当剪枝来使得这个做法变得优秀一点。

- 将 NTT 的 SZ 固定，那么做完 DFT 后可以在全部的乘法做完之后再做 IDFT。
- 同类置换环的多项式是相同的，可以做完 DFT 后直接使用快速幂完成多个同类置换环的乘法。

第一点只是常数优化，使得一部分乘法的时间降到 $O(n)$，第二点使得理论复杂度降低至 $O(n\sqrt{n}\log{n})$。

看起来时间复杂度非常的不对，但是数据太水放过去了……

代码在[这](https://www.luogu.com.cn/paste/2rgaj8fs)，跑了 `3.86s`。

很容易就能 Hack 掉，让每种环出现次数少一点，种类多一点即可。

生成器在[这](https://www.luogu.com.cn/paste/p4jtqx7k)，本地跑了 `2.5min`。

---

考虑套个分治 NTT 优化这个乘法过程，丢掉第一个剪枝，第二个可以保留，时间复杂度是 $T(n)=2T(\frac{n}{2})+O(n\log{n})=O(n\log^2{n})$，应该会小一点，可以通过。

代码在[这](https://www.luogu.com.cn/paste/gxfz4le2)，只跑了 `700ms`，好像是最优解（完隐看不到）。
