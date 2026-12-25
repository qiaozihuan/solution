前言：本来 vp 的时候不会，结果搞文化时发现式子写错了。

首先，答案为 $-1$ 就是 $u$ 为叶子。对每个 $u$ 单独考虑，其每个子节点的子树内肯定是等价的，设以 $u$ 为根其每个儿子为 $son_i$，子树大小为 $siz_i$，其期望步数为 $\mathbb{E}[i]$。根据题意有 $\mathbb{E}[i]=1+\frac{siz_i}{n-1}\times \mathbb{E}[i]+\sum_{j!=i}\frac{siz_j}{n-1}\times (1-p)\times \mathbb{E}[j]$，化简得 $\mathbb{E}[i]=\frac{n-1}{n-1-siz_i}+\sum_{j!=i}\frac{siz_j}{n-1-siz_i}\times (1-p) \times \mathbb{E}[j]$，发现所有儿子之间互相影响，不太能递推求，重新观察第一个式子，把 $j!=i$ 这个限制搞掉，那所有 $\mathbb{E}[i]$ 都可以写成 $k\times \mathbb{E}[i]=w$ 的形式，就可以用 $\mathbb{E}[i]$ 表示其它所有 $\mathbb{E}[j]$。于是 
$(1-\frac{siz_i}{n-1}\times p)\times \mathbb{E}[i]=1+\sum_{j}\frac{siz_j}{n-1}\times(1-p)\times \mathbb{E}[j]$，
后面是个常数，直接把所有 $\mathbb{E}[j]$ 换成 $\mathbb{E}[i]\times\frac{k_i}{k_j}$ 后可直接求 $\mathbb{E}[i]$，对于询问，按 dfn 序排序后双指针即可。
