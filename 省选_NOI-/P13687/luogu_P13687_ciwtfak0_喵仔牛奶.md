## Solution

设最优解的数列为 $a'$。考虑 $a_n$ 是否被操作。

---

如果 $a_n$ 没有被操作，说明 $a'_i\le a_n$。设 $f_{i,j}$ 为前 $i$ 个数进行操作后 $a'_i=j$ 的最少操作次数，转移：
$$f_{i,j}=\min_{k\le j}\{f_{i-1,k}+b_i\cdot[a_i\oplus j\neq a_{i-1}\oplus k]\}$$

使用观察到对于 $f_{i,j}$，只有 $f_{i-1,a_i\oplus a_{i-1}\oplus j}$ 满足后面那项为 $0$。因此使用前缀 min 优化即可做到 $\mathcal O(na)$。

---

如果 $a_n$ 被操作，那么序列可以被划分为若干连续段，每个连续段内部的数异或上的数相同。由于每个数都被异或，我们不需要在意不同连续段之间的大小关系，因为把第 $i$ 个连续段全体异或上 $2^{100i}$ 即可满足条件。

定义序列 $a$ 合法当且仅当存在一个数 $x$ 使得将所有 $a_i$ 异或上 $x$ 后 $a$ 变成不降序列。设 $g_{i}$ 为将 $[1,i]$ 划分为若干合法序列的最小代价。DP 转移容易，问题在如何快速判断一个序列是否合法。

令 $x_i$ 表示 $x$ 二进制下从低到高第 $i$ 位。

引理：对于 $a\neq b$，设 $k$ 为最高的使得 $a_k\neq b_k$ 的位，$a\oplus x\le b\oplus x$ 的充要条件 $x_k=a_k$。

证明：
- 考虑 $a\oplus x$ 和 $b\oplus x$ 最高的不同为也是 $k$。
- 而 $(a\oplus x)_k\neq(b\oplus x)_k$。因此需要 $(a\oplus x)_k=0$，也就是 $x_k=a_k$。

DP 时每次在序列开头加入一个数，然后需要判断序列是否合法。每次在开头加入数后，$(a_1,a_2)$ 就限制了可以异或的数 $x$ 的某一位。如果限制冲突则不合法，否则显然可以构造出一个合法的 $x$。

这部分复杂度 $\mathcal O(n^2)$。

总复杂度 $\mathcal O(n^2+na)$，可以通过此题。

---

![](https://cdn.luogu.com.cn/upload/image_hosting/383sfqm7.png?x-oss-process=image/resize,m_lfit,h_255,w_337)
