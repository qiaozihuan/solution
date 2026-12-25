既然不能记录下来数轴上的整个局面，不妨考虑记录一些关键的信息。如果在某个位置放入了一个物品，会将原本的连续段切断成两个互相独立的部分，只需要关注这个连续段的长度。不妨先枚举 $U\subseteq [n]$ 表示最终成功放入的物品集合。

令 $F_{i,S}(k)$ 表示考虑到第 $i$ 个物品，能否恰好将物品集合 $S\subseteq U$ 中的所有物品塞进一个长度为 $k$ 的连续段中。若 $i\not\in U$，那么 $i$ 是不能被放下的，因此要求 $k<a_i$。对于 $i\in S$，放入这个长度为 $a_i$ 的物品会将割裂出两个新的独立连续段，枚举 $j\in \mathbb{R}_0,j\le k-a_i$ 表示左端的长度，同时为两端分配放入的物品。这样显然是爆炸的，因为 $k$ 的取值范围是全体非负实数，根本无法组织起有效的转移。

考虑找 $F_{i,S}(k)$ 这个函数的性质。由于 $S$ 中的所有物品能够被放入，所以要求 $k\ge \sum\limits_{i\in S}a_i=\ell$，我们声称 $k$ 在 $ [\ell,+\infty)$ 中具有**单调性**，也就是如果连续段长度为 $k$ 时可以放下，那么连续段长度 $\le k$ 的所有取值都可以放下。证明考虑调整法，找到上界 $k_{\max}$ 的一组构造方案，将任意两个物品之间的空隙缩减后，原来的物品仍然可以放下，并且不应被放入的物品由于限制变得更紧也保持不被放下。也就是说我们只需要记录 $k_{\max}$ 即可。也就是我们将一个判定性问题转化成了最优化问题。

令 $f_{i,S}$ 表示考虑到第 $i$ 个物品，想要将物品集合 $S\subseteq U$ 中的所有物品塞进一个连续段中，**这个连续段的长度上界是多少**，此时连续段长度的取值范围就是 $[\sum\limits_{k\in S}a_k,f_{i,S}]$。分讨一下：

- 若 $i\not\in U$：那么 $i$ 是不应当被选择的，需要满足 $m<a_i$，合法区间收缩成 $[\sum\limits_{k\in S}a_k,\min(a_i-\epsilon,f_{i,S})]$，注意特判此处 $a_i\le \sum\limits_{k\in S}a_k$ 的无解。得到转移：

$$
f_{i,S}\leftarrow \min(a_i-\epsilon,f_{i+1,S})
$$

- 若 $i\in S$：枚举如何分配左右两部分，得到转移：

$$
f_{i,S}=a_i+\max\limits_{S^{\prime}\subseteq (S\setminus\set{i})} \set{f_{i+1,S^{\prime}}+f_{i+1,(S\setminus\set{i})\setminus S^{\prime}}}
$$

做完之后，就可以知道满足要求的连续段长度 $k$ 的取值范围就是 $[\sum\limits_{i\in U}a_i, f_{1,U}]$。只需要判断 $m$ 在不在这个区间中即可知道放入的物品总长度 $\sum\limits_{i\in U}a_i$ 是不是一组合法的解。注意当 $U\ne [n]$ 时取不到右界。

分析一下时间复杂度，枚举子集的转移一定会剥离掉一个元素，相当于枚举 $S^{\prime}\subseteq S\subseteq U\subseteq [n]$，拆开每一位需要满足偏序关系，因此每一位只有 $4$ 种情况，时间复杂度为 $O(4^n)$。可以通过。

:::success[代码]
```cpp
#include <bits/stdc++.h>
#define psb push_back

using namespace std;

typedef long long ll;
const ll INF=1e18;
const int N=14,MAXS=(1<<N);
ll m; int n; ll a[N], sum[MAXS];

int U; ll f[N][MAXS]; 
int vis[N][MAXS],ti;
ll dfs(int i,int S)
{
	if (i==n) return INF;
	if (vis[i][S]==ti) return f[i][S];
	if (!(U>>i&1)) 
	{
		if (a[i]<=sum[S]) return -INF; // [sum[S],f]
		return min(a[i],dfs(i+1,S));
	}
	if (!(S>>i&1)) return dfs(i+1,S);
	
	vis[i][S]=ti;
	int msk=S^(1<<i); ll mx=-INF;
	for (int T=msk;~T;T=(!T ? -1 : (T-1)&msk)) 
		mx=max(mx,dfs(i+1,T)+dfs(i+1,msk^T));
	return f[i][S]=a[i]+mx;
}
vector<ll> ans;

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	
	cin >> m >> n;
	for (int i=0;i<n;i++) cin >> a[i];
	for (int i=0;i<(1<<n);i++) sum[i]=sum[i^(i&(-i))]+a[__lg(i&(-i))];
	
	for (U=0;U<(1<<n);U++)
	{
		++ti; ll lim=dfs(0,U);
		if (sum[U]<=m && (U!=(1<<n)-1 ? m<lim : m<=lim)) ans.psb(sum[U]);
	}
	sort(ans.begin(),ans.end());
	ans.erase(unique(ans.begin(),ans.end()),ans.end());
	cout << (int)ans.size() << "\n"; for (ll x : ans) cout << x << " "; cout << "\n";

	return 0;
}
```
:::
