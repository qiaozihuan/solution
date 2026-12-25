对于一个黑色的点，要么走一条全白的路到达终点，要么到最近的黑点继续传送。

这是因为如果要传送那到哪个黑点都一样，如果路径上有黑点就直接传送走了。

考虑枚举 $i$ 求所有按照以下规则移动的期望值。

1. 先找到离起点最近的黑点并移动过去进行传送。
2. 若当前黑点到达终点的全白路径长度 $\le i$ 就直接走。
3. 否则继续移到黑点传送。

然后取最小的那个就可以了，要注意的是特判直接从起点出发不经过黑点的路径和一个黑点先随便走再走回去来传送。

然后你可能会错，这是因为每个黑点再次传送需要的步数不同，可能是 $1$ 也可能是 $2$，需要在枚举时讨论一下。

时间是 $O(nm)$ 的。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace xmx {
#define int long long
	const int N = 1005;
	const int inf = 0x3f3f3f3f;
	int n, m, sum_b;
	bool vs[N][N], vs2[N][N], da[N][N];
	int fg[N][N];
	char c[N][N];
	int gx[5], gy[5];
	pair<int, int>bj[N * N];
	struct fs {
		long long p, q;
		inline bool operator < (const fs&ax)const {
			return p * ax.q < q * ax.p;
		}
		inline bool operator > (const fs&ax)const {
			return p * ax.q > q * ax.p;
		}
		inline fs operator + (const long long&ax)const {
			return {ax*q + p, q};
		}
		inline void print() {
			long long gcd = __gcd(p, q);
			cout << p / gcd << "/" << q / gcd << "\n";
		}
	};
	inline void solve() {
		cin >> n >> m;
		for (int i = 1; i <= n; i++)for (int j = 1; j <= m; j++)vs[i][j] = vs2[i][j] = da[i][j] = false;
		int tot = 0;
		sum_b = 0;
		gx[1] = 1, gx[3] = -1;
		gy[2] = 1, gy[4] = -1;
		for (int i = 1; i <= n; i++) {
			for (int j = 1; j <= m; j++) {
				cin >> c[i][j];
				if (c[i][j] == 'B') {
					sum_b++;
					for (int k = 1; k <= 4; k++)da[i + gx[k]][j + gy[k]] = 1;
				}
			}
		}
		struct node {
			int x, y, val;
		};
		queue<node>q;
		q.push({n, m, 0});
		while (!q.empty()) {
			int x = q.front().x, y = q.front().y, val = q.front().val;
			q.pop(), vs[x][y] = 1;
			if (x <= 0 || x > n || y <= 0 || y > m)continue;
			fg[x][y] = val;
			if (c[x][y] == 'C') {
				for (int i = 1; i <= 4; i++) {
					if (!vs[x + gx[i]][y + gy[i]]) {
						vs[x + gx[i]][y + gy[i]] = 1;
						q.push({x + gx[i], y + gy[i], val + 1});
					}
				}
			} else {
				bj[++tot] = {fg[x][y] * 2 + da[x][y], fg[x][y] - 2 + da[x][y]};
			}
		}
		sort(bj + 1, bj + tot + 1);
		int res = 0;
		q.push({1, 1, 0});
		while (!q.empty()) {
			int x = q.front().x, y = q.front().y, val = q.front().val;
			q.pop(), vs2[x][y] = 1;
			if (x <= 0 || x > n || y <= 0 || y > m)continue;
			if (c[x][y] == 'C') {
				for (int i = 1; i <= 2; i++) {
					if (!vs2[x + gx[i]][y + gy[i]]) {
						vs2[x + gx[i]][y + gy[i]] = 1;
						q.push({x + gx[i], y + gy[i], val + 1});
					}
				}
			} else {
				res = val;
				while (!q.empty())q.pop();
				break;
			}
		}
		fs ans = {inf, 1};
		int sum_x = 0, sum_val = 0, ntot = 1;
		for (int x = 1; x <= n; x++)for (int y = 1; y <= m; y++)if (c[x][y] == 'B')sum_val += 2 - da[x][y];
		for (int i = 1; i <= 2 * n * m; i++) { //对于距离>i的进行传送
			while (ntot <= tot && bj[ntot].first <= i)sum_x++, sum_val += bj[ntot].second, ntot++;
			if (sum_x != 0)ans = min(ans, {sum_val, sum_x});
		}
		ans = ans + res;
		if (vs[1][1])ans = min(ans, {fg[1][1], 1});
		ans.print();
	}
	signed main() {
		int T;
		cin >> T;
		while (T--)solve();
		return 0;
	}
#undef int
}
int main() {
//	freopen("path.in", "r", stdin);
//	freopen("path.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(nullptr), cout.tie(nullptr);
	xmx::main();
	return 0;
}
/*
概率上我真是笨脑子
10.50，这是梦吗？
*/
```
:::
