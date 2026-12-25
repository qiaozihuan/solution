> 观察到 $k_i\geq 2$。直观的想法有：
> * 一个比较大的数操作很多次肯定是不优的。
> * 一个数操作 $\log$ 次以上之后大小可以忽略不计。

我们发现最优的操作次数序列 $c$，必定形如 $\{1,2,3,\dots,n-1,n-1\}$ 这样。

::::info[对此的理解]
我们的结论等价于：最优合并关系必定形如每次将一个大集合与一个点合并。也就是下图这样的形状：
![黑点是新建的点](https://cdn.luogu.com.cn/upload/image_hosting/y3hptynb.png)

上述结论归纳反证易得。证明的核心思想在于：对于任意 $a,b,k(a,b>0,k\geq 2)$，有 $a+\frac{b}{k^2}>\frac{a}{k}+\frac{b}{k}$。
::::

现在问题变为，求一种大香蕉与操作次数匹配的方案，使得总权值和最大。

由于一个数操作 $\log$ 次以上之后大小可以忽略不计，我们只要考虑 $c$ 的前 $50$ 项，且对于每种 $k$ 也只只要保留前 $50$ 项。

直接把 $c$ 当做二分图的一边，把大香蕉当做二分图另一边。直接做二分图最大权匹配可以得到答案。

```cpp
#include <bits/stdc++.h>
#define FL(i, a, b) for (int i = (a); i <= (b); ++i)
#define FR(i, a, b) for (int i = (a); i >= (b); --i)
#define Sz(v) ((int)(v).size())
using namespace std;
typedef long double ldb;
namespace KM {
	const int N = 560;
	const ldb eps = 1e-8;
	const ldb INFLL = 1e12;
	int n, match[N], vis1[N], vis2[N];
	ldb lx[N], ly[N], d[N], w[N][N];
	void AddE(int u, int v, ldb c) {
		w[u][v] = c;
	}
	bool Dfs(int u) {
		vis1[u] = 1;
		FL(i, 1, n) {
			if (vis2[i]) continue; 
			if (fabsl(lx[u] + ly[i] - w[u][i]) < eps) {
				vis2[i] = 1;
				if (!match[i] || Dfs(match[i])) {
					match[i] = u;
					return 1;
				}
			} else {
				d[i] = min(d[i], lx[u] + ly[i] - w[u][i]);
			}
		}
		return 0;
	}
	ldb KM() {
		FL(i, 1, n) {
			lx[i] = -INFLL;
			ly[i] = 0;
		}
		FL(i, 1, n) {
			FL(j, 1, n) {
				lx[i] = max(lx[i], w[i][j]);
			}
		}
		FR(i, n, 1) {
			while (1) {
				fill(vis1 + 1, vis1 + 1 + n, 0);
				fill(vis2 + 1, vis2 + 1 + n, 0);
				fill(d + 1, d + 1 + n, INFLL);
				if (Dfs(i)) break;
				ldb mn = INFLL;
				FL(j, 1, n) {
					if (!vis2[j]) {
						mn = min(mn, d[j]);
					}
				}
				FL(j, 1, n) {
					if (vis1[j]) lx[j] -= mn;
					if (vis2[j]) ly[j] += mn;
				}
			}
		}
		ldb ret = 0;
		FL(i, 1, n) {
			ret += w[match[i]][i];
		}
		return ret;
	}
}
const int N = 1e5 + 10;
int n, pos[N], num[N];
pair<int, int> p[N];
vector<int> ans, id[11];
int main() {
	scanf("%d", &n);
	FL(i, 1, n) {
		auto &[a, k] = p[i];
		scanf("%d %d", &a, &k);
		id[k].emplace_back(i);
	}
	int tot = 0;
	FL(k, 2, 10) {
		sort(id[k].begin(), id[k].end(), [&](int i, int j) {
			return p[i] > p[j];
		});
		for (; Sz(id[k]) > 50; id[k].pop_back()) {
			ans.emplace_back(id[k].back());
		}
		for (int i: id[k]) {
			pos[++tot] = i;
			num[i] = tot;
		}
	}
	KM::n = tot;
	FL(k, 2, 10) {
		for (int i: id[k]) {
			auto [a, k] = p[i];
			FL(j, 1, min(n, 50)) {
				ldb w = p[i].first;
				KM::AddE(num[i], j, a / powl(k, min(n - 1, j)));
			}
		}
	}
	KM::KM();
	FR(i, tot, 1) {
		ans.emplace_back(pos[KM::match[i]]);
	}
	int lst = ans[0];
	FL(i, 1, n - 1) {
		printf("%d %d\n", lst, ans[i]);
		lst = n + i;
	}
	return 0;
}
```
