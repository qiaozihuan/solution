$b_i$ 与 $c_j$ 配对的话，会与每个 $a_k$ 打 $(n-1)!$ 次，然后乘上 $n$ 就是 $n!$ 了，所以直接在期望意义下看做每个 $a_k$ 都打一次。

将 $b,c$ 配对看作连边的话，这是一个完全二分图，边权是 $w_{i,j}=\sum_{k=1}^n[b_i+c_j>a_k]p_k$。

问题就被转化为二分图最大权匹配。

我们尝试使用 MCMF 通过本题，然后发现 SPFA，[它死了](https://www.luogu.com.cn/record/303151873)，然后尝试换成原始对偶，发现[还是失败了](https://www.luogu.com.cn/record/303153715)。

然后这个时候救世主 KM 来了，套上以后直接轻松通过。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
const int inf = 0x3f3f3f3f3f3f3f3f / 3;

void solve() {
	int n; cin >> n;
	vector<int> a(n + 1), p(n + 1), b(n + 1), c(n + 1);
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 1; i <= n; i++) cin >> p[i];
	for(int i = 1; i <= n; i++) cin >> b[i];
	for(int i = 1; i <= n; i++) cin >> c[i];
	vector<vector<int> > g(n + 1, vector<int>(n + 1, -inf));
	for(int i = 1; i <= n; i++)
		for(int j = 1; j <= n; j++) {
			int sum = 0;
			for(int k = 1; k <= n; k++)
				if(b[i] + c[j] > a[k]) sum += p[k];
			g[i][j] = sum;
		}
	vector<int> px(n + 1), py(n + 1), rec(n + 1), lx(n + 1), ly(n + 1);
	for(int i = 1; i <= n; i++) lx[i] = inf;
	auto get = [&](int u) -> void {
		int nxt = 0;
		while(u) {
			nxt = px[rec[u]];
			px[rec[u]] = u; py[u] = rec[u];
			u = nxt;
		}
	};
	auto bfs = [&](int S) {
		vector<int> visx(n + 1), visy(n + 1);
		vector<int> temp(n + 1, inf * 3);
		queue<int> q; q.push(S);
		while(1) {
			while(!q.empty()) {
				int u = q.front(); q.pop();
				visx[u] = 1;
				for(int v = 1; v <= n; v++) {
					if(visy[v]) continue;
					if(lx[u] + ly[v] - g[u][v] < temp[v]) {
						temp[v] = lx[u] + ly[v] - g[u][v];
						rec[v] = u;
						if(temp[v] == 0) {
							visy[v] = 1;
							if(!py[v]) { get(v); return; }
							else q.push(py[v]);
						}
					}
				}
			}
			int delta = inf;
			for(int i = 1; i <= n; i++)
				if(!visy[i]) delta = min(delta, temp[i]);
			for(int i = 1; i <= n; i++) {
				if(visx[i]) lx[i] -= delta;
				if(visy[i]) ly[i] += delta;
				else temp[i] -= delta;
			}
			for(int i = 1; i <= n; i++)
				if(!visy[i] && !temp[i]) {
					visy[i] = 1;
					if(!py[i]) { get(i); return; }
					else q.push(py[i]);
				}
		}
	};
	for(int i = 1; i <= n; i++) bfs(i);
	int ans = 0;
	for(int i = 1; i <= n; i++) ans += g[i][px[i]];
	cout << ans << '\n';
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

值得一提的是，使用 SPFA 下的 MCMF 是 $O(n^4)$ 的，而原始对偶是 $O(n^3\log n)$ 的，正确时间复杂度的 KM 是 $O(n^3)$ 的。
