给一种并查集小常数做法。

令 $|T|=m$。

定义 $ \text{to}_L$ 表示 $[L+1, \text{to}_L]$ 能与某个前缀匹配，如果不存在则 $ \text{to}_L=L$，这里 $L\in [0,m]$。

哈希二分可以替换为 Z 函数，所以这部分是线性的。

我们这样刻画：固定左端点 $L$，则初始在 $u=L-1$ 点，每次跳 $u\leftarrow \text{cur}_u$，即可得到不同 $k$ 的区间。其中 $\text{cur}_i=\max_{j=L-1}^i \text{to}_j$。

对 $u\leftarrow \text{cur}_u$ 连边，则形成一个树形结构。

对着 $L$ 从 $m$ 到 $0$ 扫描线，每次相当于将一段区间的连边改成 $\text{to}_L$，且之后一直相同，所以可以用并查集修改这些连边。

所以只要维护连边的修改：

- 第一问：设目前扫描到 $l$，即求 $\sum r_i-l$，$r_i$ 表示 $l$ 跳 $i$ 次到达的点编号。即维护链上编号和，由于有 $K$ 的约束，所以需要倍增维护。
- 第二问：设目前扫描到 $l$，对 $l<p\le r_i$ 的贡献就是 $r_i-p+1$，对整个序列差分两次变成三个单点修改，所以需要维护链修改标记，并支持上传标记即可。注意同一个并查集中的点的标记应共享，否则复杂度不对。

这个做法若没有 $K$ 的约束则可以只带一个并查集的常数。有约束则能做到 $O(n|S|+m\log m)$。

:::info[Code]
```
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 500000 + 10;
const int MAXL = 20;

int n, K, m;
int to_[MAXN];
int fa[MAXN], rb[MAXN];
int f[MAXN][MAXL];
long long s[MAXN][MAXL];
long long answer, c[MAXN], e[MAXN];

int find(int x)
{
	int r = x;
	while (fa[r] != r) r = fa[r];
	while (fa[x] != x) { int y = fa[x]; fa[x] = r; x = y; }
	return r;
}

void pushup(int x)
{
	int fx = find(x);
	int fax = f[fx][0];
	if (fax == 0) { e[fx] = 0; return; }
	int ffa = find(fax);
	c[fax + 2] += e[fx];e[ffa] += e[fx];e[fx] = 0;
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	
	int id;
	cin >> id >> n >> K;
	vector<string> S(n);
	for (int i = 0; i < n; ++i) cin >> S[i];
	string T;
	cin >> T;
	m = (int)T.size();
	
	for (int j = 0; j <= m; ++j) to_[j] = j;
	
	for (int i = 0; i < n; ++i)
	{
		int len = (int)S[i].size();
		string str;
		str.reserve(len + 1 + m);
		str += S[i], str += '#', str += T;
		
		int N2 = (int)str.size();
		vector<int> z(N2);
		int l = 0, r = 0;
		for (int p = 1; p < N2; ++p)
		{
			if (p <= r) z[p] = min(r - p + 1, z[p - l]);
			while (p + z[p] < N2 && str[z[p]] == str[p + z[p]]) ++z[p];
			if (p + z[p] - 1 > r) l = p, r = p + z[p] - 1;
		}
		
		int off = len + 1;
		for (int j = 0; j < m; ++j)
		{
			int lcp = z[off + j];
			int reach = j + lcp;
			if (reach > to_[j]) to_[j] = reach;
		}
	}
	
	answer = 0;
	
	for (int l = m; l >= 0; --l)
	{
		fa[l] = l, rb[l] = l + 1;
		if (to_[l] == l) continue;
		f[l][0] = to_[l], s[l][0] = to_[l];
		
		for (int i = 1; i < MAXL; ++i)
		{
			int x = f[l][i - 1];
			if (x == 0) f[l][i] = 0, s[l][i] = 0;
			else
			{
				int rep = find(x);
				f[l][i] = f[rep][i - 1];
				s[l][i] = s[l][i - 1] + s[rep][i - 1];
			}
		}
		
		int cnt = K, nodes = 0;
		int u = l;
		long long res = 0;
		for (int i = MAXL - 1; i >= 0; --i)
		{
			int fu = find(u);
			if (f[fu][i] != 0 && cnt >= (1 << i))
				res += s[fu][i], cnt -= (1 << i), nodes += (1 << i), u = f[fu][i];
		}
		res += 1LL * cnt * u - 1LL * K * l;
		answer += res;
		
		c[l + 1] += res;
		c[l + 2] -= res + K;
		
		e[l] += 1;
		e[find(u)] -= 1;
		c[u + 2] += cnt;
		
		int rr = rb[l];
		while (rr <= m)
		{
			int fr = find(rr);
			int old_parent = (f[fr][0] ? f[fr][0] : fr);
			if (old_parent >= to_[l]) break;
			pushup(fr);
			fa[fr] = l;
			rr = rb[l] = rb[fr];
		}
	}
	
	for (int i = 0; i <= m; ++i) pushup(i);
	
	for (int i = 1; i <= m + 1; ++i) c[i] += c[i - 1];
	for (int i = 1; i <= m + 1; ++i) c[i] += c[i - 1];
	
	cout << answer << '\n';
	for (int i = 1; i <= m; ++i) cout << c[i] << (i == m ? '\n' : ' ');
	return 0;
}
```
:::
