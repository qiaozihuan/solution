# 题目链接

[P6782 [Ynoi2008] rplexq](https://www.luogu.com.cn/problem/P6782)

# 解题思路

tag：根号分治，扫描线，分块，容斥。

考虑一个简单的容斥，我们设 $f(u,l,r)$ 为 $u$ 子树内点编号的二元组 $(i,j)$ 满足 $l \le i < j \le r$ 且节点 $x$ 是节点 $i,j$ 的祖先（包括本身）。

那么答案即为 $F(u,l,r) - \sum_{i \in son_u} F(i,l,r)$，考虑怎么维护这个东西。

分讨一下：

- 若 $sz_u \le \sqrt{n}$，显然直接暴力做就是对的。
- 若 $sz_u > \sqrt{n}$，我们把询问拆成 $F(u,1,r) - F(u,1,l-1)$，扫描线即可。
- 若 $sz_v > \sqrt{n}$，我们把询问拆成 $F(v,1,r) - F(v,1,l-1)$，扫描线即可，不过这里直接拆可能会爆，所以我们存一下这个节点的父亲就行了，那么这样要求做到 $O(\sqrt{n})$ 单点加 $O(1)$ 查询前缀和，值域分块即可。
- 若 $sz_v \le \sqrt{n}$，由于节点 $v$ 的父亲要满足 $sz_u > \sqrt{n}$，因此 $\sum sz_v \le n$，可得 $\sum sz_v^2 \le n \sqrt{n}$，这个的具体证明就是 $\max sz_v \times \sum sz_v \le \sqrt{n} \times \sum sz_v \le n \sqrt{n}$，于是这部分可以直接暴力做，这样要求做到 $O(1)$ 单点加 $O(\sqrt{n})$ 区间求和，值域分块即可。

时间复杂度 $O(q \sqrt{n})$，空间复杂度 $O(n+q)$。
