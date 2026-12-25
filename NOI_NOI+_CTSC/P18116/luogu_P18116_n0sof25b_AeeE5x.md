## 前言

提供一个很优雅的 $O(q\log V\log \log V)$ 做法。

不知道复杂度假没假，感觉是对的，大样例 10 跑了 1.7s。

## Solution

注意到只会转向 $O(\log V)$ 次。

考虑两次连续的转向，若第一次时攻击力为 $x$，碰到 $x < b_i$ 转向，则在下一次转向回来 $x > b_i$ 时，$x$ 相比两轮前的 $x$ 至少要翻倍。

显然 $x > a$ 之后就随便走了，所以转向至多 $O(\log V)$ 次。

---

考虑预处理 $\operatorname{left}_{i, j}$ 表示从 $i$ 出发（即来到了 $i$，但是并没有打过 $i$ 这个怪），出发时攻击力为 $j$，向左走到 $\operatorname{left}_{i, j}$ 时会进行转向。

$\operatorname{right}_{i, j}$ 同理。

询问维护下面几个量：

- 当前坐标 $x$。
- 已经击败的怪 $[tl, tr]$。
- 当前攻击力 $g$。
- 剩余时间 $t$。
- 当前方向 $\operatorname{flag}$。

一个小技巧是可以先把起点坐标 $x$ 挪到小于 $x$ 的最大的那个怪上，同时给 $t$ 加上二者的距离，显然不影响答案。

考虑向左走：

显然此时 $x$ 在 $tr + 1$ 的位置，因为上一轮走到的怪打不死导致了转向。

此时可以不消耗攻击力地走到 $tl$，然后再根据预处理的 $\operatorname{left}_{tl, g}$ 看能继续往前走到哪里，需要注意时间 $t$ 的限制，也就是：

- 找到第一个位置 $\operatorname{nxt}$，使得 $\operatorname{left}_{tl, g} \le nxt$，同时 $x$ **不能**在 $t$ 时刻内走到它。

直接找能走到的也可以，但是由于预处理的是本身不包括 $i$ 怪，所以写成不能不需要处理边界。

如果 $\operatorname{nxt} + 1 \ge tl$，也就是能走到的最远位置如果还不到之前走过的，如果出现两次这种情况，就说明走不动了：接下来就是要么时间不够继续走，走一半停下来，要么就是以后一直在两个怪之间来回碰。

否则 $x\gets \operatorname{nxt}$，$tl\gets \operatorname{nxt} + 1$，同时更新 $g$ 和 $t$。

向右走对称一下即可。

---

然后说一下如何处理 $\operatorname{left}$ 和 $\operatorname{right}$。

我们能观察到的一个性质是 $\operatorname{left}_{i, j}$ 和 $\operatorname{right}_{i, j}$ 在 $j$ 这一维上只有 $O(\log a)$ 个颜色段。

为什么？因为考虑如果在某个 $j$ 存在一个断点，走不过去一个位置，那么能走过这个位置的断点 $j$ 在走过这个位置以后一定会翻倍，下一个断点至少是 $j$ 的两倍。

从 $1\to n+1$ 处理所有 $\operatorname{left}_{ i, j}$。

- $j < a_{i - 1}$，则 $\operatorname{left}_{i, j} = i - 1$。
- $j\ge a_{i - 1}$，则 $\operatorname{left}_{i, j} = \operatorname{left}_{i - 1, j + a_{i - 1}}$。

观察到每次形如把 $\operatorname{left}_{i - 1}$ 下移 $a_{i - 1}$ 位，然后再截断，因为有 $\log $ 段的限制，所以直接处理 $O(n\log V)$ 就可以。

而每次询问只需要在 $\operatorname{left}$ 上二分，但是这个序列只有 $\log V$ 个元素，所以二分是 $O(\log \log V)$ 而不是 $O(\log V)$。

总复杂度 $O(q\log V\log\log V)$。

代码等公布或者晚上我回去重写再贴上来。
