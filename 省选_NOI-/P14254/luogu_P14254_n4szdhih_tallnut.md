赛时狂肝问号小时，最后喜提 $0$ pts，并且没时间打暴力了，最终喜提总分 $100$ pts。遂写题解祭之。

感谢 @zhuoheng, @Strelizia_ 指出笔误，@K_yuxiang_rose 解答文末的疑惑，@Statax, @zc1234567890080 指出在大样例六 WA 的问题。

---
显然每个 $S_i$ 集合都是一段区间，设为 $[l_i,r_i]$。

首先可以观察到所有选择的点必定在同一层内（即深度一样）。
:::success[证明也很简单]
若不然，则必存在一个 $j$ 使得 $d_{b_j}>d_{b_1}$。

则 $\bigcap\limits_{i=2}^{k+1}S_i=[\max\limits_{i=2}^{k+1}l_i,\min\limits_{i=2}^{k+1}r_i]$ 的下界必然 $\ge d_{b_j}>d_{b_1}$，$S_1$ 的下界是 $d_{b_1}$，因此与 $S_1=\bigcap\limits_{i=2}^{k+1}S_i$ 矛盾。证毕。
:::

于是转为了层内问题，每层互相独立，可以分开考虑。不难发现 $S_1=\bigcap\limits_{i=2}^{k+1}S_i$ 等价于 $r_1=\min\limits_{i=2}^{k+1}r_i$，因为所有点都在同一层，$l$ 自然相等，只需保证 $r$ 即可。

预处理每个点的深度 $\mathrm{dep}_i$（为了方便分层）和以 $i$ 为根的子树内所有点的最大深度 $\mathrm{mxdep}_i$。这个很容易 DFS 求出，也可以直接扫。

我们注意到，其实 $\mathrm{mxdep}_i$ 其实就是 $r_i$（当然除了 $\mathrm{mxdep}_{k+1}$ 没有定义以外）。因为每个 $S_i$ 的上限就是其子树深度。

场上我想到这里就变得混乱了。做了 $114514$ 种分类讨论，脑子成了【】，于是光荣爆零。其实下面的分讨并不难。

设当前的数是 $r_i$，$>r_i$ 的数有 $s$ 个，$=r_i$ 的数有 $t$ 个。需要 $t\ge2$，否则不存在任何别的 $r_i=r_1$，$\min$ 就无法取到了。对 $\min$ 在哪里取到进行分讨：
- 在前 $k$ 颗树，即劈出来的树中取到。
  - 则至少存在一个 $r_i(2\le i\le k)=r_1$，且所有选的 $r_i$ 都 $\ge r_1$。
  - 正着计算需要枚举有几个 $r_i=r_1$，很繁琐，所以容斥。
  - 需要在 $s+t-1$（所有 $\ge r_i$ 的数，扣掉作为 $S_1$ 的那一个）中选择 $k-1$ 个（同样扣掉作为 $S_1$ 的那一个），扣掉从 $s$ 个（所有 $>r_i$ 的数）中选 $k-1$ 个的情况，总共 $A_{s+t-1}^{k-1}-A_s^{k-1}$。
  - 由于 $r_1$ 可以在相等的这 $t$ 个中任意选，所以答案为 $t\times(A_{s+t-1}^{k-1}-A_s^{k-1})$。
- 在第 $k+1$ 颗树，即剩下来的树中取到。
  - 则所有 $r_i>r_1$，且 $r_{k+1}=r_1$。
  - 需要恰好 $s=k-1$ 才行，若 $s$ 偏小则后面没有这么多数用来填 $r_2\sim r_k$，若 $s$ 偏大则必然有 $>r_i$ 的数填进了 $r_{k+1}$ 中，$r_{k+1}>r_1$。
  - $r_1$ 可以在相等的这 $t$ 个中任意选，同时 $r_2\sim r_k$ 可以任意排列，答案为 $t\times(k-1)!$。

综上，这题做完了。预处理阶乘与阶乘逆元即可在 $\Theta(n\log n)$ 的时间内 AC，瓶颈在排序，所以是可以做到线性的，不过没必要。

:::success[AC 代码]
[AC 记录](https://www.luogu.com.cn/record/242123440)。

```cpp
#include <bits/stdc++.h>
//#define MULTITEST
using namespace std;
typedef long long ll;
#define int ll
#define rep1(i,x,y) for (int i = (x);i <= (y);i++)
#define rep2(i,x,y) for (int i = (x);i >= (y);i--)
#define rep3(i,x,y,z) for (int i = (x);i <= (y);i += (z))
#define rep4(i,x,y,z) for (int i = (x);i >= (y);i -= (z))
#define cl(a) memset(a,0,sizeof(a))
const int N = 1e6 + 10;
const int mod = 998244353;
int n,k,ans;
int fa[N],dep[N],mxdep[N],fac[N],inv[N];
vector<int> ch[N];
vector<int> _[N];
vector<pair<int,int>> v[N];
int qpow(int x,int y)
{
	int ans = 1;
	while (y)
	{
		if (y & 1)
			ans = ans * x % mod;
		y >>= 1;
		x = x * x % mod;
	}
	return ans;
}
int A(int n,int m)
{
    if (n < m)
        return 0;
    return fac[n] * inv[n - m] % mod;
}
void dfs(int u)
{
	mxdep[u] = dep[u] = dep[fa[u]] + 1;
	for (auto v : ch[u])
	{
		dfs(v);
		mxdep[u] = max(mxdep[u],mxdep[v]);
	}
}
void solve()
{
	//预处理逆元
	fac[0] = 1;
	rep1(i,1,N - 10)
		fac[i] = fac[i - 1] * i % mod;
	inv[N - 10] = qpow(fac[N - 10],mod - 2);
	rep2(i,N - 11,0)
		inv[i] = inv[i + 1] * (i + 1) % mod;
	cin >> n >> k;
	rep1(i,2,n)
	{
		cin >> fa[i];
		ch[fa[i]].push_back(i);
	}
	//处理dep,mxdep,按顺序存起来
	dfs(1);
	rep1(i,1,n)
		_[dep[i]].push_back(mxdep[i]);
	rep1(i,1,n)
		sort(_[i].begin(),_[i].end());
	rep1(i,1,n)
		if (_[i].size())
		{
			v[i].push_back({_[i][0],1});
			for (int j = 1;j < _[i].size();j++)
				if (_[i][j] == _[i][j - 1])
					v[i][v[i].size() - 1].second++;
				else
					v[i].push_back({_[i][j],1});
		}
	//计数
	rep1(i,2,n)
		if (v[i].size())
		{
			reverse(v[i].begin(),v[i].end());
			int s = 0;
			for (auto p : v[i])
			{
				int t = p.second;
				if (s + t >= k + 1 && t >= 2)
					ans = (ans + (A(s + t - 1,k - 1) - A(s,k - 1) + mod) % mod * t % mod) % mod;
				if (s == k - 1 && t >= 2)
					ans = (ans + fac[k - 1] * t % mod) % mod;
				s += t;
			}
		}
	cout << ans;
}
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int t;
#ifdef MULTITEST
    cin >> t;
#else
    t = 1;
#endif
    while (t--)
        solve();
}
```
:::

---

:::info[说句闲话，一个很奇怪的 AC 方式，~~求大佬教教~~已解决]
在我一开始的提交中，我没有写 $\mathrm{inv}_0=1$，同时没有把上面分讨中的第二种情况写进去。这两个错误结合的情况下，竟然[过了](https://www.luogu.com.cn/record/241467998)。~~求大佬解释这是怎么回事。~~

upd：如果 $\mathrm{inv}_0=0$，那当 $s=k-1$ 的时候会计算成 $A_s^{k-1}=0$，程序会减掉 $0$ 而不是真正的 $A_s^{k-1}$，而 $A_s^{k-1}=A_{k-1}^{k-1}=(k-1)!$，刚好抵消了分讨第二种情况时加上的 $(k-1)!$。
:::

:::info[说句不闲话，关于评论区指出的第六组大样例 WA 的问题]
原因已经找到了，是原来的代码中 $A_n^m$ 函数没加 $n<m$ 特判。现已修复。

但是在我本地和洛谷上都不会出问题，在别的电脑上也只会 WA 而不是 RE。好诡异啊。
:::
