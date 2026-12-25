[link](https://www.luogu.com.cn/problem/P6847)

[双倍经验](https://www.luogu.com.cn/problem/CF1193B)

$f(u,i)$ 表示 $u$ 节点在 $i$ 天之前收割的最大收益。
$$
f(u,i)=\max\begin{cases}\sum f(v,i)\\w_i+\sum f(v,d_u)&,\text{if}\ i\ge d_u \end{cases}
$$
考虑到转移方程是求和和后缀加，所以用 map 维护断点即可。第一行转移方程相当于 map 按秩合并，第二行转移方程相当于在 map 里加一个差分标记。

细节：由于两行转移方程要取 $\max$，所以用第二行更新时要把后面的一些差分标记覆盖掉，具体实现见代码。

```cpp
#include <cstdio>
#include <map>
#include <algorithm>
#define int long long
const int maxn = 1e5 + 3;
int n, m, k, fa[maxn], a[maxn], d[maxn], w[maxn];
std::map<int, int> f[maxn];
int rt[maxn], ans = 0;
void merge(int &x, int y) {
	if (f[x].size() < f[y].size()) std::swap(x, y);
	for (auto p : f[y]) f[x][p.first] += p.second;
}
signed main() {
	scanf("%lld%lld%lld", &n, &m, &k);
	for (int i = 2; i <= n; i++) scanf("%lld", &fa[i]);
	for (int i = 1, v; i <= m; i++) scanf("%lld", &v), scanf("%lld%lld", &d[v], &w[v]);
	for (int i = 1; i <= n; i++) rt[i] = i;
	for (int i = n; i >= 1; i--) {
		f[rt[i]][d[i]] += w[i];
		auto it = f[rt[i]].find(d[i]);
		for (it++; it != f[rt[i]].end(); ) {
			if (it->second > w[i]) { it->second -= w[i]; break; }
			w[i] -= it->second;
			auto tmp = it++;
			f[rt[i]].erase(tmp);
		}
		merge(rt[fa[i]], rt[i]);
	}
	for (auto p : f[rt[1]]) ans += p.second;
	printf("%lld\n", ans);
	return 0;
}
```
