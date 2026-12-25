本题解算是对 [I_am_Accepted](https://www.luogu.com.cn/user/101868) 老哥 [题解](https://www.luogu.com.cn/blog/ShaoJia/solution-p8380#) 的细化（对我等蒟蒻友好一点。

首先有如果 $y^x = x^z$ 那么 $x, y$ 一定可以表示为 $x = p^a, y = p^b$。

此时存在 $(p^a)^{p^b} = p^{bz}$，可以得到 $ap^b = bz$，注意特判一下 $p = 1$ 的情况，此时答案就是 $C$，于是后文默认 $p \gt 1$。

（这里 $x, y$ 含义有变化）于是式子化为：

$$
C + \sum_{p > 1} \sum_{x = 1}^{\log_d A} \sum_{y = 1}^{\log_dB} [x \bot y] \sum_{z = 1}^C [yp^x = xz]
$$

之所以需要 $[x \bot y]$ 是因为会在 $(\frac x {\gcd(x, y)}, \frac y {\gcd(x, y)})$ 的时候算到，所以需要互质保证不重复计数。

发现如果 $x, y, p$ 确定，那么 $z$ 也将确定，稍稍将 $p^x \le A$， $p^y \le B$ 和 $z \le C$ 的限制加上，可以得到：

$$
C + \sum_x \sum_y [x \bot y] \sum_p [x | p^x] [p^x \le A][d^y \le B][z = y \frac {p^x}x \le C]
$$

再化简一下

$$
C + \sum_x \sum_y [x \bot y] \sum_p [x | p^x] [p^x \le \min(A, \frac {Cx}{y})][p^y \le B]
$$
其实到这里就可以求出答案了。

考虑 $x = 1$ 时，后面的式子可以转化为 $\sum_p [p \le \min(A, \frac {C}{y})][p^y \le B]$。枚举 $y$，这在每一次都可以二分快速求解，注意 $p \gt 1$。

考虑 $x = 2$ 时，同理，转化为 $\sum_{y \equiv 1 \bmod 2} \sum_{p \equiv 0 \bmod 2} [p^2 \le \min(A, \frac {2C}y)][p^y \le B]$。同样 $p$ 的上界可以很容易的二分求出，此时只有一半的有用，故假定上界为 $k$，那么对答案的贡献为 $\lfloor \frac k2 \rfloor$。

剩下的时候考虑到 $A \le 10^{18}$，所以 $p$ 至多可以到达 $10^6$，于是预处理，对于每一个 $x$，枚举 $p$，判断是否满足 $[x | p^x]$，如果满足，加入一个数组中（注意是有序的），在求解的时候在这个数组中二分满足 $[p^x \le \min(A, \frac {Cx}{y})][p^y \le B]$ 的个数即可，注意 $\frac {Cx}{y}$ 可以爆 `long long`，这边建议使用 `double` 对 $10^{18}$ 取 $\min$。

接下来，如果发现 TLE，那么可以尝试如下卡常操作：

- 记忆化 $\gcd(x, y) = 1$，由于当 $x, y$ 很大的时候实际上的操作没有多少，而 $\gcd$ 可以高达 $10$ 次操作，所以很不优秀（能 $O(1)$ 就别 $O(\log)$
- 在预处理的时候，可以另开一个数组保存 $p^x$，这样在 $p \ge 3$ 二分的时候就不用计算 $p^x$ 了。
- 在 $p \ge 3$ 二分的时候，观察到如果 $x \ge y$ 并且 $p^x \le B$，那么一定有 $p^y \le B$，所以可以大胆的剪枝优化常数。

所以这种写法复杂度是 $O(T \log^3 V \log \log V)$ 的，但是能过……于是可以愉快的 $\texttt{\colorbox{#52C41A}{\textcolor{white}{AC}}}$ 本题了。

~~常数巨大且十分丑陋的~~代码链接：[洛谷云剪切板](https://www.luogu.com.cn/paste/bzv8uko9)
