根本不会，严肃学习，肃然起敬，该加训了。

首先考虑分析充要条件。用 $n$ 次交换等价于置换环数量为偶数，这个很好理解。关键在于计算交换的代价。

> 定理：最小操作次数 $m = \dfrac{\sum\limits_{i = 1}^n |i - p_i|}{2}$
>
> 证明：采用势能分析法，对于每个位置 $i$ 定义其势能为 $|p_i - i|$，每次交换 $p_i, p_j$ 后的势能变化为 $|p_j - i| + |p_i - j|$，于是势能减小量 $\delta = |i - p_i| + |j - p_j| - |i - p_j| - |j - p_i|\le 2 |i -j|$，于是我们得到答案 $2m \ge \sum\limits_{i = 1}^n |p_i - i|$
>
> 然后我们大胆猜测这个下界可以取到，根据三角形不等式这个式子取等的充要条件为 $i\le j, p_j \le i \le j \le p_i$。反证法，如果 $\forall i \le p_i, j\in[i, p_i]$，都有 $j \le p_j$，那么就是说所有的 $i \le p_i$，此时不存在逆序对，只有 $i = p_i$，而 $i = j$ 即可取满。于是总是存在一对 $(i, j)$ 可以取得势能最多减小量。于是 $2m = \sum\limits_{i = 1}^n |p_i - i|$。

对于绝对值相当难处理，考虑去掉绝对值。

> 定理：$\sum\limits_{i = 1}^n|p_i - i| = 2\sum\limits_{i = 1}^n [p_i > i](p_i - i)$。
>
> 证明：$\operatorname{LHS} - \operatorname{RHS} = -\sum\limits_{i = 1}^n[p_i > i](p_i - i) + \sum\limits_{i = 1}^n [p_i \le i](i - p_i) = \sum\limits_{i = 1}^n (p_i - i) = 0$

于是原问题转化为：有多少大小为 $n$ 的排列满足置换环数量为偶数，同时 $\sum\limits_{i = 1}^n [p_i > i](p_i - i) \le m$。

---
从小到大插入数，因为只有 $[p_i > i]$ 的产生贡献，而这一步的可以均摊，所以我们构造插入 $(i + 1)$ 之前的置换环和没有补完的链都是 $1\sim i$ 内的。加入 $(i + 1)$ 时，有可能它会成为一个置换链的端点，有可能会补补完一个链成为环，有可能合并两条链，等等，这和连续段 dp 非常相似。

也许成为链端点有些难理解。对于一条链我们始终规定**最后一条边是满足 $i < p_i$ 的上升边**。一个置换环是必然要有一条上升边的。这样的话，接在最后面说明是一条上升边，接在最前面说明 $(i + 1)$ 开头这条边是下降边，但是这并不妨碍最后一条边是上升边。

设 $f[i, j, k, 0/1]$ 为当前插入了 $1\sim i$ 的数，当前权值总和为 $j$，一共有 $k$ 个链，形成的置换环奇偶性。转移：

- 令 $j' = j + k$。
- 形成自环，$f[i, j, k, w] \to f[i + 1, j', k, 1 - w]$。
- 接到链上面形成环，$kf[i, j, k, w]\to f[i + 1, j', k - 1, 1 - w]$。
- 连接两个链，$k(k - 1)f[i, j, k, w]\to f[i + 1, j', k - 1, w]$。
- 单独形成一条链，$f[i, j, k, w]\to f[i + 1, j', k + 1, w]$。
- 连到链的端点处，$2kf[i, j, k, w] \to f[i + 1, j', k, w]$。

因为每次 $j$ 都会变为 $j + k$，$k$ 增长再到减小的过程后 $j$ 大概是 $k_{\operatorname{max}}^2$ 级别的，于是可以得到 $k$ 是 $O(\sqrt m)$ 级别的。时间复杂度 $O(nm\sqrt{m})$。如果调换第二维和第三维会跑的飞快。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 500, M = 5000, B = 75;
const int Mod = 1e9 + 7;
void upd(int &x, int y) {
	x = ((x + y >= Mod) ? (x + y - Mod) : (x + y));
}
int f[2][B + 3][M + 3][2], T;

struct qy {
	int v, ind;
};
vector <qy> qvec[N + 10];
int ans[M + 10];

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> T;
	for(int i = 1, x, y; i <= T; i++) {
		cin >> x >> y;
		qvec[x].push_back((qy){y, i});
	}

	f[0][0][0][0] = 1;
	for(int i = 0; i <= N; i++) {
		for(int j = 0; j < qvec[i].size(); j++)
			for(int k = 0; k <= qvec[i][j].v; k++)
				upd(ans[qvec[i][j].ind], f[i % 2][0][k][0]);
		for(int k = 0; k <= B; k++)
			for(int j = k * (k - 1) / 2; j + k * (k - 1) / 2 <= M; j++)
				f[(i + 1) % 2][k][j][0] = f[(i + 1) % 2][k][j][1] = 0;

		for(int k = 0; k <= B; k++) {	
			for(int j = k * (k - 1) / 2; j + k * (k - 1) / 2 <= M; j++) {
				for(int w = 0; w <= 1; w++) {
					if(!f[i % 2][k][j][w]) continue;

					upd(f[(i + 1) % 2][k][j + k][1 - w], f[i % 2][k][j][w]);
					upd(f[(i + 1) % 2][k + 1][j + k][w], f[i % 2][k][j][w]);
					upd(f[(i + 1) % 2][k][j + k][w], 2ll * k * f[i % 2][k][j][w] % Mod);
					if(k)
						upd(f[(i + 1) % 2][k - 1][j + k][1 - w], 1ll * k * f[i % 2][k][j][w] % Mod),
						upd(f[(i + 1) % 2][k - 1][j + k][w], 1ll * k * (k - 1) % Mod * f[i % 2][k][j][w] % Mod);
				} 
			}
		}
		
	}
	for(int i = 1; i <= T; i++)
		cout << ans[i] << '\n';
}
```
