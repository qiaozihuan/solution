**会赢吗？会赢的！**

分析即可得到 $\forall 1 \leq i,j \leq k，d_{b_i} = d_{b_j}$。

为什么？

因为 $S_1 = \displaystyle\bigcap_{i=2}^{k+1} S_i$， $S_i$ 一定是一段连续的正整数，而 $1\le i<k$ 有 $1 < d_{b_i} \le d_{b_{i+1}}$，所以所有选中的点一定深度相等，而且记 $M_i$ 为 $i$ 的子树中所有节点的最大深度，则 $\displaystyle\min_{i = 1}^{k +1} M_{b_i} = M_{b_1}$。

于是我们预处理出同一深度的所有点，枚举 $M_{b_1}$，然后再选择 $k$ 个点。

再考虑含 $1$ 结点的子树了，在删去 $k$ 个点及其子树后，注意到 $M_1$ 一定为没被选中且 $d_i = d_{b_1}$ 的所有结点 $i$ 的 $\displaystyle\max M_i$。

所以将同深度的结点按 $M_i$ 从小到大排序，计数时要么 $M_i > M_{b_1}$ 的点 $i$ 全被选中且 $M_i = M_{b_1}$ 的点 $i$ 没有全部被选中，要么所有 $M_i = M_{b_1}$ 的点 $i$ 被选中至少 $2$ 个且$M_i > M_{b_1}$ 的点 $i$ 没有全部被选中。

于是这个题就成了一个简单排列组合。

以下是丑陋的赛时代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
inline int read()
{
	int s = 0, w = 1;char ch = getchar();
	while(!isdigit(ch)){if(ch == '-'){w = -1;}ch = getchar();}
	while(isdigit(ch)) s = s * 10 + ch - 48, ch = getchar();
	return s * w;
}
int n, k;
int f[1000003];
vector<int> g[1000003], h[1000003];
//h[i]存储深度为i的所有点
int dep[1000003], td[1000003];
//dep表示深度，td表示上面的M
inline void dfs(int x)
{
	dep[x] = dep[f[x]] + 1;
	td[x] = dep[x];
	h[dep[x]].push_back(x);
	for(int i : g[x])
	{
		dfs(i);
		td[x] = max(td[x], td[i]);
	}
}
inline bool cmp(int a, int b)
{
	return td[a] < td[b];
}
const int mod = 998244353;
int jc[1000003], inv[1000003];
//需要求组合数，所以先预处理阶乘及阶乘的逆元
inline int ksm(int a, int n)
{
	int ans = 1;
	while(n)
	{
		if(n & 1) ans = 1ll * ans * a % mod;
		a = 1ll * a * a % mod;
		n >>= 1;
	}
	return ans;
}
int ans = 0, cnt, ct;
int main()
{
	n = read(), k = read();
	for(int i = 2;i <= n;++ i) f[i] = read(), g[f[i]].push_back(i);
	jc[1] = inv[1] = jc[0] = inv[0] = 1, jc[2] = 2, inv[2] = ksm(2, mod - 2);
	for(int i = 3;i <= n;++ i) jc[i] = 1ll * jc[i - 1] * i % mod, inv[i] = ksm(jc[i], mod - 2);
	f[1] = 0;
	dfs(1);
	for(int i = 2;i <= td[1];++ i) sort(h[i].begin(), h[i].end(), cmp);
	int l, r, kk;
	for(int i = 2;i <= td[1];++ i)
	{
		if(h[i].size() <= k) continue;
        //凑不齐k个点
		for(int j = 0;j < h[i].size();++ j)
		{
			if(j + k >= h[i].size()) break;
			l = j;
			for(r = j;r < h[i].size();++ r) if(td[h[i][r]] != td[h[i][l]]){-- r;break;}
			if(r == h[i].size()) -- r;
			if(l == r){j = r;continue;}//此时无论怎么选都不能满足条件
			kk = h[i].size() - r - 1;
			if(kk < k)
			{
                //情况一和情况二都可以
				cnt = 1ll * (r - l + 1) * jc[k - 1] % mod;
				cnt = 1ll * cnt * jc[kk + r - l] % mod;
				cnt = 1ll * cnt * inv[k - 1] % mod;
				cnt = 1ll * cnt * inv[kk + r - l - k + 1] % mod;
				ans += cnt;
				if(ans >= mod) ans -= mod;
				j = r;
				continue;
			}
			else
			{
                //只能是情况二
				cnt = 1ll * inv[k - 1] * jc[kk + r - l] % mod;
				cnt = 1ll * cnt * inv[kk + r - l - k + 1] % mod;
				ct = 1ll * jc[kk] * inv[k - 1] % mod;
				ct = 1ll * ct * inv[kk - k + 1] % mod;
				cnt -= ct;
				if(cnt < 0) cnt += mod;
				cnt = 1ll * cnt * (r - l + 1) % mod;
				cnt = 1ll * cnt * jc[k - 1] % mod;
				ans += cnt;
				if(ans >= mod) ans -= mod;
				j = r;
				continue;
			}
		}
	}
	cout << ans << '\n';
	return 0;
}
```
