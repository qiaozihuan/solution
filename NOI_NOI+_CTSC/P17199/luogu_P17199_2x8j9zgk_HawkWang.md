看到这题目范围，以及繁琐的贡献计算，是不是就可以考虑网络流了呢？

考虑建模。把白天当成相邻的柱子，晚上就是柱子间的那条峰，纵轴按照 $A_i$ 的大小排。

![](https://cdn.luogu.com.cn/upload/image_hosting/f5ul9ers.png)

那么一个人就把他所在的那个白天柱子划分成上下两份，图中的蓝色边即被选的员工。

考虑把被划分出的一个空格当作一个点，有选择和不选择两种状态，用最小割建图刻画，与源点相连就是选，与汇点相连就是没选。夹在两个选的人中间的空格就是选的，反之就是没选。

一个人的基础工资 $C_i$ 产生贡献当且今当他上下的空格选择状态不同，即他作为一个配对的上边界或者下边界，直接让其上下的格子间连一条 $C_i$ 流量的边即可。

对于一个格子 $p$ 他上下的两个人分别为 $i,j$ 那么就让他的权值为 $B_i - B_j$ 这样连续的选的格子两两抵消，对后的贡献就是题目要求。实现时，如果这个权值是正的，就先直接计入答案，并让他连向源点一条等于权值的边，意思是说要是被割了会把提前计入的答案吐出来；如果权值是负的，就让其与汇点连边，要是选了就减小答案。

然后考虑晚间贡献，在图中，贡献就是红边长度，那么产生贡献当且仅当两侧格子选择状态不同，那么只需要在相邻两天相邻格子间连一条流量为该线段长度的边即可。

答案即为前面先计入答案的贡献减去最小割即可。

至于输出方案，直接在残量网络上染色，与源点相连染一个色，其他的另一个色。一个员工被选当且仅当他连的两个格子颜色不同，即选择状态不同。

然后就是大模拟了。

```cpp
const int N = 4e6 + 5, M = N, inf = 1e12;
int n, t, a[N], b[N], c[N], d[N], S, T, vT, cnt[N];
namespace dinic{
	int bgn[N], to[M << 1], nxt[M << 1], val[M << 1], E = 0, cur[N], dis[N], n, S, T;
	void add(int u, int v, int w){
		to[E] = v, nxt[E] = bgn[u], bgn[u] = E, val[E] = w, E ++;
	}
	int add2(int u, int v, int w = 1){
    // cerr << u << "->" << v << endl;
    int ret = E;
		add(u, v, w), add(v, u, 0);
    return ret;
	}
	bool bfs(){
		queue <int> q;
		memset(dis, -1, sizeof(int) * (n + 1)), q.push(S), dis[S] = 0;
		while (!q.empty()){
			int p = q.front(); q.pop();
			for (int i = bgn[p]; ~i; i = nxt[i]) if (val[i] && !~dis[to[i]]){
				q.push(to[i]), dis[to[i]] = dis[p] + 1;
				if (to[i] == T) return 1;
			}
		}
		return 0;
	}
	int dfs(int p, int limit){
		if (p == T || !limit) return limit;
		int ret = 0;
		for (int &i = cur[p], go; ~i && ret < limit; i = nxt[i])
			if (dis[to[i]] == dis[p] + 1 && (go = dfs(to[i], min(limit - ret, val[i]))))
				ret += go, val[i] -= go, val[i ^ 1] += go;
		return ret;
	}
	void init(int _, int s, int t){
		n = _, S = s, T = t, E = 0, memset(bgn, -1, sizeof(int) * (n + 1));
	}
	int flow(){
		int ret = 0;
		while (bfs())
			memcpy(cur, bgn, sizeof(int) * (n + 1)), ret += dfs(S, inf);
		return ret;
	}
}using dinic::init; using dinic::flow; using dinic::add2; using dinic::bgn; using dinic::nxt; using dinic::to; using dinic::val;
vector <int> area[N];
vector <int> id[N];
vector <tuple <int, int, int>> split[N];
int C;
pii con[N];
void solve(){
	cin >> n >> t;
  for (int i = 1; i <= n; i ++){
    cin >> a[i] >> b[i] >> c[i] >> d[i];
    area[d[i]].pb(i);
  }
  int sum = 0, base = 0;
  for (int i = 1; i <= t; i ++) sum += max((int)area[i].size() - 1, 0ll);
  init(sum + 3, S = sum + 1, T = sum + 2);
  vT = T + 1;
  add2(vT, T, inf);
  for (int i = 1; i <= t; i ++){
    sort(area[i].begin(), area[i].end(), [](int x, int y){
      return a[x] < a[y];
    });
    if (area[i].size() == 1) con[area[i][0]] = {-1, -1};
    for (uint j = 0; j + 1 < area[i].size(); j ++){
      C ++;
      id[i].pb(C);
      int vf = b[area[i][j + 1]] - b[area[i][j]];
      base += max(vf, 0ll);
      if (vf > 0) add2(S, C, vf);
      if (vf < 0) add2(C, T, -vf);

      if (j == 0) con[area[i][j]] = {C, vT}, add2(C, vT, c[area[i][j]]), add2(vT, C, c[area[i][j]]);
      if (j + 2 < area[i].size()) con[area[i][j + 1]] = {C, C + 1},add2(C, C + 1, c[area[i][j + 1]]), add2(C + 1, C, c[area[i][j + 1]]);
      else con[area[i][j + 1]] = {C, vT}, add2(C, vT, c[area[i][j + 1]]), add2(vT, C, c[area[i][j + 1]]);

      split[i - 1].pb(a[area[i][j]], a[area[i][j + 1]], C);
      split[i].pb(a[area[i][j]], a[area[i][j + 1]], C);
    }
  }
  for (int i = 0; i <= t; i ++){
    sort(split[i].begin(), split[i].end());
    vector <int> disc;
    for (auto [l, r, id] : split[i]) disc.pb(l), disc.pb(r);
    sort(disc.begin(), disc.end()), disc.erase(unique(disc.begin(), disc.end()), disc.end());
    vector <vector <int>> scan(disc.size());
    for (auto [l, r, id] : split[i]){
      l = ld(l), r = ld(r);
      for (int i = l; i < r; i ++) scan[i].pb(id);
    }
    for (uint i = 0; i + 1 < disc.size(); i ++){
      int len = disc[i + 1] - disc[i];
      if (scan[i].size() == 1) add2(vT, scan[i][0], len), add2(scan[i][0], vT, len);
      else if (scan[i].size() > 1) add2(scan[i][0], scan[i][1], len), add2(scan[i][1], scan[i][0], len);
    }
  }
  cout << base - flow() << endl;
  vector <int> ar;
  queue <int> q;
  vector <int> vis(vT + 1);
  q.push(S), vis[S] = 1;
  while (!q.empty()){
    auto p = q.front(); q.pop();
    for (int i = bgn[p]; ~i; i = nxt[i]) if (val[i] && !vis[to[i]]) q.push(to[i]), vis[to[i]] = 1;
  }
  for (int i = 1; i <= n; i ++) if (con[i].first != -1 && vis[con[i].first] != vis[con[i].second]) ar.pb(i);
  cout << ar.size() << endl;
  for (auto it : ar) cout << it << ' ';
  cout << endl;
}
```
