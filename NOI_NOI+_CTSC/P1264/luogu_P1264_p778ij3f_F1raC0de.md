看到这个题，发现 $n$ 特别小，所以我们尝试枚举每个人看看能否夺冠。

那么一开始先贪心的让他跟其他人的比赛都让他赢，那么接下来我们就是让其他人赢得不比他多。

我们设当前这个人为 $t$ 且赢了 $x$，那么对于一个人 $i$ 他就不能超过 $x - w_i$，然后考虑用网络流限制这个东西。

对于 $a_{i, j}(i < j,i\not=t,j\not=t)$，我们新建一个点连向 $i, j$，流量是 $a_{i, j}$，并让源点连向新建的那个点，然后然每个点连向汇点，流量是 $x - w_i$。

那么最后只要流量是 $\sum_{i=1,i}^{n-1} \sum_{j=i+1}^{n} a_{i,j}[i\not=t][j\not=t]$，就说明存在一种比赛分配方法让每个人不超过 $x$。

::::info[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 200010, M = 400010;

int n;
int w[N], d[N];
int a[30][30];

template<class T>
struct Dinic {
	int e[M], ne[M], h[N], idx;
	T w[M];
	int dist[N], la[N];
	int s, t;
	int n;

	void init() {
		n = 0;
		memset(h, -1, sizeof(h));
	}

	void add(int u, int v, T f) {
		n = max({u, v, n});

		e[idx] = v, ne[idx] = h[u], w[idx] = f, h[u] = idx++;
		e[idx] = u, ne[idx] = h[v], w[idx] = 0, h[v] = idx++;
	}

	bool bfs() {
		for (int i = 1; i <= n; ++i) {
			la[i] = h[i];
			dist[i] = -1;
		}
		dist[s] = 1;

		queue<int> q; q.push(s);
		while (q.size()) {
			auto t = q.front(); q.pop();
			// cout << t << endl;

			for (int i = h[t]; ~i; i = ne[i]) {
				int v = e[i];
				if (w[i] && dist[v] == -1) {
					dist[v] = dist[t] + 1;
					q.push(v);
				}
			}
		}

		return dist[t] != -1;
	}

	T dfs(int u, T Lim) {
		if (!Lim || u == t) return Lim;
		// cout << u << " " << Lim << endl;

		T flow = 0, f = 0;
		for (int &i = la[u]; ~i; i = ne[i]) {
			int v = e[i];

			if (dist[u] + 1 != dist[v]) continue;
			if (f = dfs(v, min(Lim, w[i]))) {
				flow += f;
				Lim -= f;
				w[i] -= f;
				w[i ^ 1] += f;

				if (!Lim) break;
			}
		}

		return flow;
	}

	T dinic() {
		T maxf = 0;
		while (bfs()) {
			maxf += dfs(s, numeric_limits<T>::max());
		}

		return maxf;
	}
};

Dinic<int> G;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	cin >> n;
	for (int i = 1; i <= n; ++i) cin >> w[i] >> d[i];

	for (int i = 1; i <= n; ++i) {
		for (int j = 1; j <= n; ++j) cin >> a[i][j];
	}

	for (int i = 1; i <= n; ++i) {
		// cout << i << endl;
		int mxw = w[i];
		for (int j = 1; j <= n; ++j) {
			mxw += a[i][j];
		}

		G.init();
		G.s = n + 1, G.t = n + 2;

		bool ok = false;
		for (int j = 1; j <= n; ++j) {
			if (j != i) {
				if (w[j] > mxw) {
					ok = true;
					break;
				}
				G.add(j, G.t, mxw - w[j]);
			}
		}
		// cout << G.s << ' ' << G.t << endl;

		if(ok) continue;

		int idx = n + 2, res = 0;

		for (int j = 1; j <= n; ++j) {
			for (int k = j + 1; k <= n; ++k) {
				if (j != i && k != i) {
					++idx;
					G.add(G.s, idx, a[j][k]);
					G.add(idx, j, a[j][k]);
					G.add(idx, k, a[j][k]);

					res += a[j][k];
				}
			}
		}
		// cout << "?" << endl;

		if (G.dinic() >= res) cout << i << ' ';
	}
	
	return 0;
}
```
::::
