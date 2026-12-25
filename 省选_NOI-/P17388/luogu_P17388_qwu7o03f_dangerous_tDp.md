不会 SOS 不可以手推说是，但是膜拜巨佬 zcg 场上剪枝创过去了。

显然这是一道状压 dp（或者说得高级点叫轮廓线 dp），设 $f_{i, S}$ 表示第 $i$ 行状态为 $S$（是否开机）时前 $i$ 行能多开启的最多电脑数，$g_{i, S}$ 表示方案数，然后考虑如何转移（为了保证复杂度若 $n > m$ 先将它们交换）。

一行内的合法状态可以提前预处理出来，但是怎么判断上一行是否合法呢？容易发现合法的上一行状态 $S'$ 需满足 $S' \mathbin{\&} S = 0$，这样直接枚举再判断是 $\mathcal O (n 2 ^ {2m})$ 的，炸的非常离谱，需要优化。

即使是子集枚举也是 $\mathcal O (3 ^ m)$ 的，所以我们需要尽可能少枚举重复的内容以接近理论下界。

考虑一个粗暴的思路，枚举 $i$ 以及所有第 $i$ 位为 $1$ 的状态，用 $f_{S \oplus 2 ^ i}$ 更新 $f_S$，不过这显然会导致重复统计，我们不妨按位考虑。

记 $h_{i, S}$ 表示 $S$ 的子集中仅最低的 $i$ 位异于 $S$ 的和，那么考虑怎么推它：

- 若 $S$ 的第 $i$ 位是 1，则它的子集这一位可以是 0 或 1，即从  $h_{i - 1, S}$ 与 $h_{i - 1, S \oplus 2 ^ i}$ 转移。

- 若 $S$ 的第 $i$ 位是 0，则它的子集只能为 $0$，从$h_{i - 1, S}$ 转移。

然后你就震惊地发现推出了 $\mathcal O (m 2 ^ m)$ 的转移！

于是把第一维压掉，就可以直接按状压的套路做了。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 410, M = 1 << 21, p = 998244353;
int n, m, f[M], g[M], c1[M], c2[M], lst[N];
vector<int> can[N];bool fl;
char c[N][N];
int cot(int x){int res = 0;
	while (x)res += x & 1, x >>= 1;
	return res;
}signed main(){
	ios::sync_with_stdio(0),
	cin.tie(0), cin >> n >> m;
	if (n < m)fl = 1;
	int len = 1 << min(n, m);
	for (int i = 1; i <= n; i ++)
		for (int j = 1; j <= m; j ++)
			cin >> (fl ? c[j][i] : c[i][j]);
	if (fl)swap(n, m);
	for (int i = 1; i <= n; i ++){
		string s = "";
		for (int j = 1; j <= m; j ++)
			s += c[i][j];
		int val = 0, nv = 0;
		for (int j = 0; j < m; j ++)
			if (s[j] == '2')val |= 1 << j;
			else if (s[j] == '0')nv |= 1 << j;
		lst[i] = val;
		for (int j = 0; j < len; j ++)
			if (!(j & (j << 1)) && (j & val) == val && !(j & nv))
				can[i].push_back(j);
	}memset(g, -0x3f3f3f, sizeof(g)), memset(c2, 0, sizeof(c2));
	c2[g[0] = 0] = 1;
	for (int i = 1; i <= n; i ++){
		for (int k = 0; k < m; k ++)
			for (int j = 0; j < len; j ++)
				if (j & (1 << k)){
					if (g[j] < g[j ^ (1 << k)])
						g[j] = g[j ^ (1 << k)], c2[j] = c2[j ^ (1 << k)];
					else if (g[j] == g[j ^ (1 << k)])
						(c2[j] += c2[j ^ (1 << k)]) %= p;
				}
		memset(f, -0x3f3f3f, sizeof(f)), memset(c1, 0, sizeof(c1));
		for (int j : can[i])if (g[len - 1 ^ j] >= 0)
			f[j] = g[len - 1 ^ j] + cot(j ^ lst[i]), c1[j] = c2[len - 1 ^ j];
		for (int j = 0; j < len; j ++)g[j] = f[j], c2[j] = c1[j];
	}int ans = can[n][0], ss = 0;
	for (int i : can[n])
		if (f[i] > f[ans])ans = i, ss = c1[i];
		else if (f[i] == f[ans])(ss += c1[i]) %= p;
	return cout << f[ans] << " " << ss, 0;
}
```
:::

注：学习了[这篇文章](https://www.cnblogs.com/cyl06/p/SOSDP.html)对 SOS DP 的讲解。
