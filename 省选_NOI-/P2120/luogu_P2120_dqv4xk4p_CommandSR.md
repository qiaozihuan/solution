## 题意

[link](https://www.luogu.com.cn/problem/P2120)

## 题解

令 $f_i$ 为考虑到 $i$，在 $i$ 处建仓库的最小费用。

不难推出 $f_i = \min\limits_{j=0}^{i-1}f_j + c_i + \sum\limits_{k=j+1}^{i}p_k \times (x_i - x_k)$。

进一步化简得 $f_i = f_j + c_i + \sum\limits_{k=j+1}^{i}p_k \times x_i - p_k \times x_k$。

令 $sv_i = \sum\limits_{j=1}^{i} p_j \times x_j$，$sp_i = \sum\limits_{j=1}^{i} p_j$。

所以有 $f_i = f_j + (sp_i - sp_j) \times x_i - (sv_i - sv_j)$。

改成斜率优化的一次函数形式 $f_j + sv_j = f_i + sv_i - sp_i \times x_i + sp_j \times x_i$。

令 $Y_j = f_j + sv_j$，$X_j = sp_j$，$K = x_i$，维护下凸壳斜率优化即可。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define ll long long
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') {if (ch == '-') f = 0; ch = getchar();}
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 1e6 + 5;
int n, pos[N], p[N], c[N], q[N], ff, ee;
ll sv[N], sp[N], f[N], ans = 1e18;
ll dy(int i, int j) { return (f[j] + sv[j]) - (f[i] + sv[i]); }
ll dx(int i, int j) { return sp[j] - sp[i]; }
signed main() {
	n = rd();
	F(i, 1, n) pos[i] = rd(), p[i] = rd(), c[i] = rd();
	F(i, 1, n) sv[i] = sv[i-1] + pos[i] * p[i], sp[i] = sp[i-1] + p[i];
	ff = 1, ee = 0;
	F(i, 1, n) {
		while (ff < ee && dy(q[ee], i-1) * dx(q[ee-1], q[ee]) <= dy(q[ee-1], q[ee]) * dx(q[ee], i-1)) --ee;
		q[++ee] = i-1;
		while (ff < ee && dy(q[ff], q[ff+1]) <= dx(q[ff], q[ff+1]) * pos[i]) ++ff;
		int j = q[ff];
		f[i] = f[j] + c[i] + pos[i] * (sp[i] - sp[j]) - (sv[i] - sv[j]);
	}
	ans = f[n];
	for (int i = n; i >= 1 && p[i] == 0; --i) ans = min(ans, f[i-1]);
	cout << ans << '\n';
	return 0;
}
```
