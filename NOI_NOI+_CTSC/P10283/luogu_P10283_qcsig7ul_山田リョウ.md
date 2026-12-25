## [「USACO 2024 US Open Platinum」Identity Theft](https://www.luogu.com.cn/problem/P10283)

### 题意：

给定 $n$ 个 $01$ 串 $s_1,s_2,\cdots,s_n$，求最少添加几个 $0/1$ 字符能使其任意两个 $01$ 串不存在前缀关系。

$1\leq n\leq 10^5, 1\leq m=\sum\limits_i|s_i|\leq 10^6$。

### 题解：

显然要建 trie 树，然后考虑一个简单贪心，自下向上考虑，对于每个字符串贪心选取增加字符数最少的一种方案，容易证明贪心是正确的。

直接做复杂度是平方级的，不可接受。考虑优化，对于每个子树维护下增加串且不造成前缀关系的最小代价，然后可以用可并堆胡乱做。

但是太过复杂。不难观察到最短增加数  $\operatorname{cost}_u$ 是类似于左偏树中 $\operatorname{dist}_u$ 的，于是也容易证明 $O(\operatorname{cost}_u)=O(\log |\operatorname{subtree}(u)|)$ 的，且对于每个串贪心增加时也最多在 trie 树上增加两个结点，因此在此基础上暴力向子树中查找并维护的复杂度是正确的 $O((n+m)\log (n+m))$。

[code.](https://paste.ubuntu.com/p/bfp9HqQxgS/)
