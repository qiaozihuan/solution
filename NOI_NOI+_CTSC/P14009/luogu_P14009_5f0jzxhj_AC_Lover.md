### Part 0 前言

本做法来自 @lovely_nst。他写了一个看似是 $O(n\sqrt{V}\log n)$ 的解法，但是未经卡常直接来到了最优解第一页，出于好奇，询问 GPT 后发现这个解法其实是 $O(n\sqrt{V})$ 的厉害做法，并且非常的简洁。

### Part 1 初步分析

看到 $\gcd$ 套路地考虑 $\gcd$ 容斥，要求的柿子就是：

$$
f(l,r) = \sum_{b_1=1}^{a_1}\sum_{b_2=1}^{a_2}\dots\sum_{b_{m}=1}^{a_{m}} [d\mid \gcd(b_1,b_2,\dots,b_m)] = \sum_{d=1}^V \prod_{i=1}^m \left\lfloor\frac{a_i}{d}\right\rfloor \\

\Rightarrow \sum_{l=1}^n \sum_{r=l}^n f(l,r)=\sum_{d=1}^V \sum_{l=1}^n\sum_{r=l}^n \prod_{i=l}^r \left\lfloor\frac{a_i}{d}\right\rfloor
$$

由数论分块的结论每个 $a_i$ 的 $\left\lfloor\frac{a_i}{d}\right\rfloor$ 随着 $d$ 的变化只会产生 $O(\sqrt{V})$ 次变化。然后就可以对 $d$ 扫描线，预处理出所有在 $d$ 处 $\left\lfloor\frac{a_i}{d}\right\rfloor$ 会发生变化的位置，这样只会有 $O(n\sqrt{V})$ 次单点修改。在线段树上维护子区间乘积和可以做到 $O(n\sqrt{V}\log n)$。

### Part 2 优化？

注意到每次独立进行单点修改不是很优秀。令 $b_i=\left\lfloor\frac{a_i}{d}\right\rfloor$，考虑从小到大扫描 $d$ 时直接在线段树上维护序列 $b$。类似 KTT，我们引入一个**阈值 $lim_u$ 表示 $u$ 子树代表的区间中，使得任意 $b_i$ 发生变化的下一个 $d$**，那么如果递归到的区间有 $lim_u>d$ 说明这个修改不会作用到这个区间的任何一个数上，此时直接返回。直觉告诉我们，每个数最多变化 $O(\sqrt{V})$ 次，但是线段树修改到每个叶子要 $O(\log n)$ 的代价，所以这样的时间复杂度也是 $O(n\sqrt{V}\log n)$ 的吗？

### Part 3 证明

以下证明思路来自 GPT。

我们宣称，这样做的**时间复杂度是 $O(n\sqrt{V})$ 的**。

> **引理.** 如果一次全局修改操作涉及到 $k$ 个叶子节点的修改，那么这次操作遍历到的节点总数是 $f(k)=O\left(k\log \frac{n}{k}\right)$ 的。
> 
> **证明:** 其实就是分析这些叶子在原树上的最小斯坦纳树的大小。
> - 层数 $h\le \log_2 k$ 时这一层的节点数量只有 $2^h$ 个，即使全部占满求和后也只有 $O(k)$ 个节点，符合上界。
> - 层数 $h>\log_2 k$ 时，最坏情况是拉出 $k$ 条链，每条链的长度是 $\log_2 n-\log_2 k=\log\frac{n}{k}$ 的，因此这部分的点数是 $O(k\log\frac{n}{k})$ 的。

那么在枚举到 $d$ 进行修改时，涉及到的叶子节点数就是 $b_i$ 的值会在 $d$ 处发生突变的位置数，记其为 $k_d$，那么这部分的代价就是 $f(k_d)$。我们知道，对于所有 $d$，$b_i$ 发生的突变次数总和是 $O(n\sqrt{V})$ 级别的。问题转化成：限制 $k_d$ 之和为 $O(n\sqrt{V})$，求 $\sum\limits_{d=1}^V f(k_d)$ 的最大值。然后你发现这样求出来是错的。我们需要一个更紧的界。

- 当 $d<\sqrt{V}$ 时，放缩一下，不妨假设每个 $d$ 都取满上界修改了线段树上的总共 $O(n)$ 个结点，这部分是 $O(n\sqrt{V})$ 的。
- 当 $d\ge \sqrt{V}$ 时，考虑倍增分块，按照 $[2^k \sqrt{V},2^{k+1}\sqrt{V})$ 分成 $[\sqrt{V},2\sqrt{V})[2\sqrt{V},4\sqrt{V})\dots$ 这些块。对 $d\in [T,2T)$ 进行分析。此时每一块中 $b_i$ 发生突变次数的上界是：
  $$
  \frac{a_i}{T}-\frac{a_i}{2T}=\frac{a_i}{2T}\le \frac{V}{2T}=\boxed{O\left(\frac{V}{T}\right)}
  $$
  也就是说每一块中突变次数总和是 $O\left(\frac{nV}{T}\right)$ 的。
  
  问题转化成：限制 $k_d$ 之和为 $O\left(\frac{nV}{T}\right)$，求 $f(k_d)$ 之和的最大值。由于 $f(k_d)$ 是凸函数，根据琴声不等式当且仅当 $k_d$ 全部取等时和取到最大值，也就是：

  $$
  \sum_{d=1}^{T} f(k_d) \le T\cdot f\left(\dfrac{\sum_{i=1}^T k_d}{T}\right)=T\cdot f\left(\frac{nV}{T^2}\right)=\frac{nV}{T}\log \frac{T^2}{V}
  $$

  现在可以得出复杂度的表达式：

  $$
  \sum_{k=0}^{\log_2 n} \frac{nV}{2^k\sqrt{V}}\log \frac{2^{2k}V}{V}=n\sqrt{V}\cdot \sum_{k=0}^{\log_2 n} \frac{2k}{2^k}
  $$

  考虑后面的 $\sum\limits_{k=0}^{\log_2 n} \frac{k}{2^k}$，容易发现这个值是收敛，具体的：

  $$
  \sum\limits_{k=0}^{+\infty} \frac{k}{2^k}=\sum_{k=0}^{+\infty}\sum_{i=1}^{k} \frac{1}{2^k}=\sum_{i=1}^{+\infty} \sum_{k=i}^{+\infty}\frac{1}{2^k}=\sum_{i=1}^{+\infty}\frac{1}{2^{i-1}}\le 2
  $$

  因此 $n\sqrt{V}$ 的系数是一个常数！所以时间复杂度就是 $O(n\sqrt{V})$。

### Part 4 实现

直接加入 $lim_u$ 进行剪枝即可。时间复杂度 $O(n
\sqrt{V})$。

:::success[代码]
```cpp
#include <bits/stdc++.h>
#define psb push_back
#define lc (u<<1)
#define rc (u<<1|1)

using namespace std;

typedef long long ll;
const int mod=998244353;
inline int Mod(int x) { return x<0 ? x+mod : (x>=mod ? x-mod : x); }
inline void adm(int &x,int y) { x=Mod(x+y); }
const int N=70005;
int n; int a[N]; int ans[N];

int sum[N<<2], lp[N<<2], rp[N<<2], prod[N<<2], lim[N<<2];
void pushup(int u)
{
	sum[u]=((ll)sum[lc]+sum[rc]+1ll*rp[lc]*lp[rc]%mod)%mod;
	lp[u]=Mod(lp[lc]+1ll*prod[lc]*lp[rc]%mod);
	rp[u]=Mod(rp[rc]+1ll*prod[rc]*rp[lc]%mod);
	prod[u]=1ll*prod[lc]*prod[rc]%mod;
	lim[u]=min(lim[lc],lim[rc]);
}
void apply(int d,int u=1,int l=1,int r=n)
{
	if (d<lim[u]) return;
	if (l==r) 
	{
		int v=a[l]/d;
		sum[u]=lp[u]=rp[u]=prod[u]=v;
		lim[u]=(v ? a[l]/v : 1e9)+1;
		return;
	}
	int mid=(l+r)>>1;
	apply(d,u<<1,l,mid), apply(d,u<<1|1,mid+1,r);
	pushup(u);
}

int main()
{
	ios::sync_with_stdio(false); 
	cin.tie(0), cout.tie(0);
	
	cin >> n; int A=0;
	for (int i=1;i<=n;i++) cin >> a[i], A=max(A,a[i]);
	for (int d=1;d<=A;d++) apply(d), ans[d]=sum[1];
	for (int d=A;d;d--) for (int i=d+d;i<=A;i+=d) adm(ans[d], -ans[i]);
	cout << ans[1] << "\n";
	
	return 0;
}
```
:::
