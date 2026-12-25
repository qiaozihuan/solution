## 分析

边看成无向边后和 $s$ 不联通的边先判掉。现在剩下一个和 $s$ 联通的图。

先考虑判定有解。

显然，每条边知会折返最多一次。不难想到维护一个新图，对于一条边 $u\to v$：

1. 若 $b = 0$。添加边 $u\to v, v\to u$。表示需要返回。
2. 若 $b=1$。添加边 $u\to v, u\to v, v\to u$。表示可能折返（但其实并不需要）。

那么原问题有解，当且仅当新图存在欧拉路径。

最小化步数就相当于最小化新图边数。

因为删二元环不影响 $u,v$ 两点度数差。所以一种删的方式合法，等价于所有 $b = 1$ 的边可以通过 $b =0$ 的反向边到达 $s$。

那么将原图 $b=1$ 的边标记为关键边。问题变成求最少保留多少非关键边。

因为原图存在欧拉路径，所有关键边构成了若干个环（可能存在最多一条边无法构成环，且这条边一定是到终点的边）。

将一个关键边联通块缩成一个点，这样点数不超过 $\lfloor\frac{k}{3}\rfloor+1$。其中 $k$ 是关键边数量。

问题变成给定一个点集 $S$ 和一张有向图 $G$。求 $G$ 中 $S$ 的最小斯坦纳树大小。

复杂度 $O(3^{\lfloor\frac{k}{3}\rfloor+1}n+2^{\lfloor\frac{k}{3}\rfloor+1}(n+m)\log m)$。

## 代码

```cpp
const int N = 1505;
int n, m, s;
bool S[N];
vector<int> e[2][N], E[N];
int delta[N], vis[N];
int f[N], st[N], rid[N], idx;
int dp[N][1 << 12];
priority_queue<pii, vector<pii>, greater<pii>> q;

il int find(int x){
	if(f[x] == x) return x;
	return f[x] = find(f[x]);
}

il void solve(){
	int sum = 0;
	n = rd, m = rd, s = rd;
	U(i, 1, n) f[i] = i;
	U(i, 1, m){
		int u = rd, v = rd, b = rd;
		e[b][u].emplace_back(v);
		if(b == 0) ;
		else ++delta[v], --delta[u], ++sum;
		f[find(u)] = find(v);
	}
	U(i, 1, n) S[i] = (find(i) == find(s));
	U(u, 1, n) if(!S[u]) if(!e[1][u].empty()) return puts("-1"), void(0);
	int lst = -1;
	U(i, 1, n) if(S[i]) if(delta[i] < -1 || delta[i] > 1) return puts("-1"), void(0);
	U(i, 1, n) if(S[i]) if(delta[i] == -1 && i != s) return puts("-1"), void(0);
	U(i, 1, n) if(S[i]) if(delta[i] == 1){
		if(~lst) return puts("-1"), void(0);
		lst = i;
	}
	if(delta[s] > 0) return puts("-1"), void(0);
	if(delta[s] != -1 && lst != -1) return puts("-1"), void(0);
	if(delta[s] == -1 && lst == -1) return puts("-1"), void(0);
	U(i, 1, n) if(S[i]) f[i] = i;
	U(u, 1, n) if(S[u]) for(auto v: e[1][u]) f[find(u)] = find(v);
	U(i, 1, n) if(S[i]) if(find(i) == i) rid[i] = ++idx;
	U(i, 1, n) if(S[i]) if(!e[1][i].empty() || i == s) st[rid[find(i)]] = 1;
	U(u, 1, n) if(S[u]) for(auto v: e[0][u]){
		int x = rid[find(u)], y = rid[find(v)];
		if(x != y) E[y].emplace_back(x);
	}
	int cnt = 0;
	vector<int> vec; vec.clear();
	U(i, 1, idx) if(st[i]) vec.emplace_back(i), ++cnt;
	memset(dp, 0x3f, sizeof(dp));
	UU(i, 0, cnt) dp[vec[i]][1 << i] = 0;
	UU(s, 0, (1 << cnt)){
		U(i, 1, idx) for(re int t = ((s - 1) & s); t; t = ((t - 1) & s)){
			dp[i][s] = min(dp[i][s], dp[i][t] + dp[i][s ^ t]);
		}
		U(i, 1, idx) q.push({dp[i][s], i}), vis[i] = 0;
		while(!q.empty()){
			int u = q.top().y; q.pop();
			if(vis[u]) continue;
			vis[u] = 1;
			for(auto v: E[u]) if(dp[v][s] > dp[u][s] + 1){
				dp[v][s] = dp[u][s] + 1;
				q.push({dp[v][s], v});
			}
		}
	}
	int res = dp[rid[find(s)]][(1 << cnt) - 1];
	if(res >= 1e9 + 7) return puts("-1"), void(0);
	cout << res * 2 + sum << "\n";
	return ;
}
```
