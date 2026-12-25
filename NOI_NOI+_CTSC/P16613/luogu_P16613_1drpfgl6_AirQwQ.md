我们考虑题目限制等价于要求任意时刻，标记点在某个直径为 $D$ 的圆内。那么我们给每条边插入一个中间点（这种点后称额外点，其余点为一半点）来避免圆心在某条边上的情况，那么限制变成了标记点在以某个树上点为圆心，半径为 $D$ 的圆内（每一条原边距离变成了 $2$，所以限制是原来的两倍）。

以下称 $s_u$ 时代表以 $u$ 为圆心，$D$ 为半径的树上圆中的点集。

所以我们容易转化题意：要求找点 $u,v$，令 $p_1 \dots  p_m$ 表示 $u,v$ 简单路径上的点，满足 $S \in s_u \wedge T \in s_v \wedge \forall i \in [1, m) |s_i \cap s_{i+1}| \ge k$。充要性显然。

于是判断是否有解就不难了，具体的，处理出 $a_{u,v}$ 表示两圆交集大小，令 $start$ 表示所有能覆盖 $S$ 的圆 $u$ 的 $u$ 的集合，$end$ 表示所有能覆盖 $T$ 的圆 $v$ 的 $v$ 的集合，跑一个 BFS 求一条可行路径即可。

最后考虑构造，容易发现我们只需要解决形如给定 $u$ 以及点集 $R$（其实 $R$ 就是 $s_i \cap s_{i+1}$） ，满足 $R \in s_u, |R| \ge k$。问能否把 $s_u$ 中的某 $k$ 个标记点移动到 $R$ 内。

我们考虑以任意点为根，做 DFS，可以求出一颗子树内有多少个点被标记（记为 $a$），多少个点属于 $R$（记为 $b$），那么对于一条有向边 $(fa_x,x)$，它需要被经过的次数为 $b - a$，如果为负表明是经过边，$(x, fa_x)$。求出之后使用队列维护点移动即可。

构造部分参考实现：

```cpp
  //to 表示 R，val 表示 s_u，in 表示点 u 是否被标记
  auto trans = [&](const vector<int>& to, const vector<int>& val) {


    vector<int> flg(n + 1);
    for (auto x : to) flg[x] = 1;

    vector<vector<int>> tr(n + 1);
    for (auto u : val) {
      for (auto v : g[u]) {
        if (binary_search(val.begin(), val.end(), v))
          tr[u].push_back(v);
      }
    }

    vector<int> sz1(n + 1), sz2(n + 1);

    auto dfs = [&](this auto&& self, int u, int fa) -> void {
      sz1[u] = in[u], sz2[u] = flg[u];
      for (auto v : tr[u]) {
        if (v == fa) continue;
        self(v, u);
        sz1[u] += sz1[v];
        sz2[u] += sz2[v];

        int delta = sz1[v] - sz2[v];
        if (delta > 0) vec[v][u] = delta;
        else if (delta < 0) vec[u][v] = -delta;
      }
    }; dfs(val[0], 0);

    queue<pair<int, int>> q;
    auto chk = [&](int u, int v) {
      if (vec[u][v] > 0 && in[u] && !in[v]) q.push({u, v});
    };

    for (auto u : val)
      for (auto v : tr[u]) chk(u, v);

    while (!q.empty()) {
      auto [u, v] = q.front(); q.pop();
      if (!(vec[u][v] > 0 && in[u] && !in[v])) continue;
      ans.push_back({u, v});
      in[u] = 0, in[v] = 1, vec[u][v]--;

      for (auto w : tr[u]) chk(w, u);
      for (auto z : tr[v]) chk(v, z);
    }

    for (auto u : val) for (auto v : tr[u])
      vec[u][v] = 0, vec[v][u] = 0;
  };
```
