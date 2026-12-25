~~没人回答我的帖子，只能自己证明了。~~

在构造之前的分析关于汽车与自行车对称。（看了就会知道为什么）

我们下文先只考虑汽车边。

我们先看看 $C$ 的意义。因为 $C$ 的原始定义是最大瓶颈路，我们不妨在 Kruskal 重构树上看，会发现其实就是两点 $i,j$ 在这棵重构树上的 LCA 所对应的权值。然后我们想要知道什么合法的 $C$ 应当满足的性质（最好是充要）。

首先 $C_{i,j}$ 是有关于两点之间的性质，我们意图增加一个点 $k$，来判断给出的 $C$ 在这三点之间能否构造出解。

根据重构树的定义，显然对于原图中的点，都应当会是重构树的叶子。我们设 $l_{i,j},l_{i,k},l_{j,l}$ 为两两的 LCA，会有要么这三个点是同一个点，要么这三个点是有两个相同（为什么，自己思考）。

然后就会惊人发现，$C_{i,j},C_{i,k},C_{j,k}$ 其实跟 $l$ 满足的性质是一样的。所以只要存在 $i,j,k$ 不满足这样的条件，它就 gg，无解！

这样我们就只根据 $C$ 求出了一个判无解的方法，当然 $B$ 同理。

然后我们不用引入第四个点吗？不用，因为四个点里面三三满足条件，就一定这四个点会满足条件，它是显然的。

然后我们现在正式思考怎么构造！

赛时我先胡了一个 $27$ 分的边数可能达到 $n^2$ 的建图。这个不是很难。

我们思考什么时候一定不存在边？那就是 $C_{i,j}+B_{i,j}< W$。我感觉不用多思考。

然后就是下面的很神奇啊，那就是我们可以建出所有的 $C_{i,j} + B_{i,j}$ 的 $i,j$ 之间的边，这个证明也不是很难，还是上 Kruskal 重构树，然后结论是显然的。

然后既然上了 Kruskal 了，减去无效边也就不难，那就是直接建出关于 $B,C$ 分别的最大生成树。这个利用瓶颈路也不是很难发现。

还有一个无解忘记说了，那就是图一定要联通！

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e2 + 5;

int C[N][N], B[N][N];
struct dsu {
	int n; vector<int>father, siz;
	void init(int n) { siz.resize(n + 1); father.resize(n + 1); for(int i = 1; i <= n; i++) father[i] = i, siz[i] = 1; }
	int find(int x) { return (father[x] == x ? x : father[x] = find(father[x])); }
	void bing(int a, int b) { int x = find(a), y = find(b); if(x == y) return; if(siz[x] < siz[y]) swap(x, y); siz[x] += siz[y]; father[y] = x; }
	bool same(int a, int b) { return find(a) == find(b); }
	int get_siz(int a) { return siz[find(a)]; }
	bool is_root(int x) { return father[x] == x; }
} d1;

void solve() {
	int n, w; cin >> n >> w;
	for(int i = 1; i <= n; i++)
		for(int j = 1; j < i; j++)
			cin >> C[i][j], C[j][i] = C[i][j];
	for(int i = 1; i <= n; i++)
		for(int j = 1; j < i; j++)
			cin >> B[i][j], B[j][i] = B[i][j];
	for(int i = 1; i <= n; i++)
		for(int j = i + 1; j <= n; j++)
			for(int k = j + 1; k <= n; k++) {
				if(C[i][j] != C[i][k] && C[i][j] != C[j][k] && C[i][k] != C[j][k]) {
					cout << "No\n"; return;
				}
				int maxn = max({C[i][j], C[i][k], C[k][j]});
				if((maxn == C[i][j]) + (maxn == C[i][k]) + (maxn == C[j][k]) == 2) { cout << "No\n"; return; }
				if(B[i][j] != B[i][k] && B[i][j] != B[j][k] && B[i][k] != B[j][k]) {
					cout << "No\n"; return;
				}
				maxn = max({B[i][j], B[i][k], B[k][j]});
				if((maxn == B[i][j]) + (maxn == B[i][k]) + (maxn == B[j][k]) == 2) { cout << "No\n"; return; }
			}
	d1.init(n + 1);
	for(int i = 1; i <= n; i++)
		for(int j = 1; j <= n; j++)
			if(C[i][j] + B[i][j] >= w) {
				d1.bing(i, j);
			}
	if(d1.get_siz(1) != n) { cout << "No\n"; return; }
	vector<tuple<int, int, int> > edg;
	for(int i = 1; i <= n; i++)
		for(int j = i + 1; j <= n; j++)
			if(C[i][j] + B[i][j] == w) {
				edg.push_back({i, j, B[i][j]});
			} else if(C[i][j] + B[i][j] > w) {
				edg.push_back({i, j, w - C[i][j]});
				edg.push_back({i, j, B[i][j]});
			}
	d1.init(n + 1);
	vector<tuple<int, int, int> > new_edg;
	sort(edg.begin(), edg.end(), [&](tuple<int, int, int> p, tuple<int, int, int> q) { return get<2>(p) < get<2>(q); });
	for(auto [u, v, w] : edg) {
		if(d1.same(u, v)) continue;
		d1.bing(u, v); new_edg.push_back({u, v, w});
	}
	d1.init(n + 1);
	sort(edg.begin(), edg.end(), [&](tuple<int, int, int> p, tuple<int, int, int> q) { return get<2>(p) > get<2>(q); });
	for(auto [u, v, w] : edg) {
		if(d1.same(u, v)) continue;
		d1.bing(u, v), new_edg.push_back({u, v, w});
	}
	cout << new_edg.size() << '\n';
	for(auto [u, v, w] : new_edg)
		cout << u - 1 << ' ' << v - 1 << ' ' << w << '\n';
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	// cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```

~~我咋写的这么长。~~
