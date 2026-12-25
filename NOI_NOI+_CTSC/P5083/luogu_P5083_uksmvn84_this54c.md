为什么题解区没有一个简单的一眼做法？

首先注意到一个事实，就是 $1/2+1/3+1/8+1/9>1$。这告诉我们，在 $n$ 比较大的时候 $g(n)$ 的值都会取 $g(n/2)+g(n/3)+g(n/8)+g(n/9)$。具体是多大呢？首先我用数学方法收缩的上界是 $50$ 左右，实际打表出来最大值是 $23$，只有 $20$ 个数组在计算中 $g(n)$ 取 $n$。

于是我们有一个想法，我们可以枚举每一个 $g(n)$ 取 $n$ 的数并计算他们的贡献。考虑建图，每个点分别指向四个点，那么 $i$ 的贡献就是从 $x$ 到 $i$ 的路径数量。根据前面的事实，当 $n$ 比较大的时候一定都是取前者，所以我们对大范围用数学方法计算，小范围直接拓扑排序就行了。发现四个指向的点，经过若干次后值一定是 $\lfloor \frac{n}{2^a3^b} \rfloor$ 的形式，而走了 $2^a3^b$ 因为 $a$ 和 $b$ 的范围都是对数级别，可以暴力 DP 预处理。然后我们就是要计算出 $\lfloor \frac{n}{2^a3^b} \rfloor = c$ 的数量。根据数论经典结论，$2^a3^b$ 的范围应该在 $（\lfloor \frac{n}{c+1} \rfloor, \lfloor \frac{n}{c} \rfloor]$ 之间。于是我们可以一开始把所有的 $2^a3^b$ 与到达这里的方案数丢进一个数组并排序，然后就可以对于每次询问二分上下界了。

时间复杂度应该是 $O(T\log\log n+\log^2n)$ 的，大约有个 $100$ 倍的常数。

```cpp
#include <bits/stdc++.h>
#define N 110
#define int unsigned long long
using namespace std;
int v[N];
bool f[N];
int vl[N], cnt, in[N];
int ps[N];
int nxt[N][4];
int dp[60][40];
vector<int> noi, cac;
pair<int, int> pre[3010]; int ct;
int q[N], h = 1, t;
int sum[N];
inline int getp(int v) { return lower_bound(pre + 1, pre + 1 + ct, make_pair(v + 1, 0ull)) - pre - 1; }
inline int g(int x)
{
	int ans = 0;
	for (int i = 1; i <= cnt; i++) sum[i] = 0;
	for (int i : noi)
		sum[i] = pre[getp(x / vl[i])].second - pre[getp(x / (vl[i] + 1))].second;
	for (int i = 1; i <= cnt; i++)
		for (int j = 0; j < 4; j++)
			sum[nxt[q[i]][j]] += sum[q[i]];
	for (int i : cac) ans += sum[i] * vl[i];
	return max(ans, x);
}
signed main()
{
	for (int i = 1; i <= 110; i++)
	{
		int val = v[i / 2] + v[i / 3] + v[i / 8] + v[i / 9];
		if (val >= i)
		{
			v[i] = val;
			if (f[i / 2] || f[i / 3] || f[i / 8] || f[i / 9])
			{
				vl[++cnt] = i;
				ps[i] = cnt;
				if (f[i / 2]) nxt[cnt][0] = ps[i / 2], in[ps[i / 2]]++;
				if (f[i / 3]) nxt[cnt][1] = ps[i / 3], in[ps[i / 3]]++;
				if (f[i / 8]) nxt[cnt][2] = ps[i / 8], in[ps[i / 8]]++;
				if (f[i / 9]) nxt[cnt][3] = ps[i / 9], in[ps[i / 9]]++;
			}
		}
		else
		{
			vl[++cnt] = i;
			cac.push_back(cnt);
			ps[i] = cnt;
			v[i] = i;
			if (i <= 11) f[i] = 1;
		}
	}
	for (int i = 1; i <= cnt; i++) if (!in[i]) noi.push_back(i), q[++t] = i;
	while (h <= t)
	{
		int u = q[h++];
		for (int i = 0; i < 4; i++)
			if (nxt[u][i])
				if (!--in[nxt[u][i]])
					q[++t] = nxt[u][i];
	}
	for (signed i = 0; i <= 55; i++)
		for (signed j = 0; j <= 35; j++)
			if (i || j) dp[i][j] = ((i - 1 >= 0) ? dp[i - 1][j] : 0) + ((i - 3 >= 0) ? dp[i - 3][j] : 0) + ((j - 1 >= 0) ? dp[i][j - 1] : 0) + ((j - 2 >= 0) ? dp[i][j - 2] : 0);
			else dp[i][j] = 1;
	for (int i = 0, x = 1; i <= 55; i++, x *= 2)
		for (int j = 0, v = x; v <= 1e16; j++, v *= 3)
			pre[++ct] = { v,dp[i][j] };
	sort(pre + 1, pre + 1 + ct);
	for (int i = 1; i <= ct; i++) pre[i].second += pre[i - 1].second;
	static int a, b;
	while (cin >> a >> b)
		if (a < 2 || b < 2) cout << a + b << '\n';
		else cout << g(a) + g(b) << '\n';
	return 0;
}
```
