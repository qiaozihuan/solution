[P9212](https://www.luogu.com.cn/problem/P9212)

看到除法相关容易想到根号分治。

先对 $x,y$ 进行讨论，不妨令 $0\le x,y<m$。

$x<y$ 时，当满足 $a_i+y < m$ 或 $a_i+x\ge m$ 时，即当 $a_i<m-y$ 或 $a_i\ge m-x$ 满足 $(a_i+x)\bmod m<(a_i+y)\bmod m$，即 $a_i \bmod m\in [0,m-y-1]\bigcup[m-x,m-1]$。

$x=y$ 时，无解。

$x>y$ 时，满足 $a_i+x\ge m$ 且 $a_i+y<m$ 时成立，即 $a_i\bmod m\in[0,m-y-1]\bigcap[m-x,m-1]$。也可以交换  $x,y$ 后按照方案一计算，然后用总方案数减去它即可。

这时候问题可以转化为每次求当前区间模 $m$ 小于 $x$ 的数的个数，先将区间容斥一下，$w(l,r,u,d,m)=w(1,r,u,d,m)-w(1,l-1,u,d,m)$。

设定阈值 $B$。

当 $m\le B$ 时，由于 $m$ 的取值只有 $B$ 个。可将 $w$ 看作一个询问，按 $w$ 的第二维排序，变为插入一个数 ，查询小于 $x$ 的数的个数，共有 $\mathcal{O}(nB)$ 次插入，$\mathcal{O}(q)$ 次查询,若直接使用树状数组维护，复杂度为 $\mathcal{O}(m\log B+nB\log B)$。但这样显然是不可以接受的。发现两边差异较大，可以使用分块来平衡。

当 $m>B$ 时，先按 $w$ 的第二维排序。每次插入一个数或查询一段区间的和。但是查询是通过枚举商，即会查询 $\dfrac{qm}{B}$ 次。同理可以使用分块维护块内及块间的前缀和，即可做到修改 $\mathcal{O}(\sqrt{n})$，查询 $\mathcal{O}(1)$ 了。

第一个块长取 $20$，第二个块长取 $320$，$B$ 取 $500$ 可过。

时间复杂度：$\mathcal{O}(nB+n\sqrt{n}+\dfrac{qm}{B})$。

[评测记录](https://www.luogu.com.cn/record/123368221)
