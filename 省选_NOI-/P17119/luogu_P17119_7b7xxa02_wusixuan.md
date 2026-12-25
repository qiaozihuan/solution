很典的转化：对行列连边，利用边的方向刻画羊的颜色。红边的话就作列连向行的有向边，蓝边的话就连无向边。那么最终就相当于给蓝边定向使得所有点的入度均 $\le 1$。

注意到红边的信息都是确定的，那么直接把红边去掉，把终点的度数加一。最终蓝边会形成若干个连通块，两两之间是独立的，答案就是连通块的答案乘起来。考虑一个连通块的形状：

- 有多个环。边数一定大于点数，肯定不满足所有点的入度 $\le 1$。方案数为 $0$。
- 是基环树。肯定是最终所有点的入度恰好是 $1$。分类讨论：
  - 如果已经有至少一个点的度数 $\ge 1$，那么这个点肯定不行。方案数为 $0$。
  - 否则环有两种定向，环点树只有一种定向。方案数为 $2$。
- 是树。最终根的入度为 $0$，其他点是 $1$。确定了根之后定向方案唯一。
  - 如果已经有至少两个点的度数 $\ge 1$，那么根怎么选都不行。方案数为 $0$。
  - 如果只有一个点的度数 $\ge 1$，那么根只能选这个点。方案数为 $1$。
  - 否则根可以随便选。方案数为点数。

做完了。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 200010, mod = 218105633;
int n, m;
vector<int> v[N];
int cnt[N];
int ans = 1, k = 0, ct = 0, p = 0;
bool f[N];

void dfs(int u, int pre) {
	f[u] = 1;
	ct += v[u].size(), p++;
	k += (cnt[u] == 0);
	for (auto i : v[u])
		if (i != pre && !f[i])
			dfs(i, u);
}

namespace Cute_wsx {
	int main() {
		cin >> n >> m;
		for (int i = 1; i <= n * 2; i++)
			cnt[i] = 1;
		for (int i = 1; i <= m; i++) {
			int x, y;
			char c;
			cin >> x >> y >> c;
			if (c == 'R') {
				cnt[x]--;
				if (cnt[x] < 0) {
					cout << 0 << endl;
					return 0;
				}
			} else
				v[x].push_back(y + n), v[y + n].push_back(x);
		}
		for (int i = 1; i <= n * 2; i++)
			if (!f[i]) {
				k = ct = p = 0;
				dfs(i, 0);
//				for (int j = 1; j <= n * 2; j++)
//					cout << f[j] << " ";
//				cout << endl;
				ct /= 2;
//				cout << ct << " " << p << " " << k << endl;
				if (ct > p)
					ans = 0;
				else if (ct == p) {
					if (k == 0)
						ans = ans * 2 % mod;
					else
						ans = 0;
				} else {
					if (k == 0)
						ans = ans * p % mod;
					else if (k > 1)
						ans = 0;
				}
			}
		cout << ans << endl;
		return 0;
	}
}

signed main() {
	return Cute_wsx::main();
}

```
