注意到 $k = \left\lceil \dfrac{m}{n - 1} \right\rceil$ 的分母为 $n - 1$，容易联想到取原图的一棵生成树并删掉其中的边进行归纳构造。按这个思路继续想下去可以得到如下做法：

如果原图不连通，设其中有 $t$ 个连通块，分别有 $n_1, n_2, \cdots, n_t$ 个点，$m_1, m_2, \cdots, m_t$ 条边。则由于 $k - 1 < \dfrac{m}{n - 1}$ 可知 $(k - 1)\left(\sum\limits_{i = 1} ^ t (n_i - 1)\right) = (k - 1)(n - t) < m = \sum\limits_{i = 1} ^ t m_i$。故存在一个连通块使得 $k \le \left\lceil \dfrac{m_i}{n_i - 1} \right\rceil$ 且 $n_i > 1$。此时取该连通块的一棵生成树，则对于该连通块内每一对点都存在只走该生成树上边的路径。我们删去生成树上的所有边则可变为 $m_i' = m_i - n_i + 1$，$k' = k - 1$ 的情形。

如此操作 $k$ 次后，我们得到了 $k$ 棵树。设最后一次操作时的连通分支的点集为 $V$，则可知取 $V$ 中任意两个点及其在 $k$ 棵树上的路径即可。

考虑分析复杂度，我们发现 $k$ 轮中我们都需要遍历整张图，导致复杂度为 $\mathcal{O}((n + m)k) = \mathcal{O}(\dfrac{m ^ 2}{n})$。但是我们可以把图中重边缩在一起，复杂度就变为了 $\mathcal{O}(\dfrac{\min\{m, n ^ 2\} ^ 2}{n}) = \mathcal{O}(\min\{\dfrac{m ^ 2}{n}, n ^ 3\})$。讨论 $n$ 与 $\sqrt m$ 大小知其为 $\mathcal{O}(m \sqrt m)$，可以通过。

```cpp
map<int, int> mp[N];
int n, m, k, vis[N], sum;
struct edge { int to, cnt; };
vector<edge> e[N];
vector<int> g[N], id, tmp, pat, sk;

int trs(int x, int y) { return (y - 1) * n + x; }
void dfs(int x, int pre, int y) {
  tmp.push_back(x), vis[x] = 1;
  for (edge &i : e[x]) if (i.cnt) {
    sum += i.cnt;
    if (i.to == pre)
      g[trs(x, y)].push_back(trs(pre, y)), i.cnt --;
    if (!vis[i.to])
      g[trs(x, y)].push_back(trs(i.to, y)), i.cnt --, dfs(i.to, x, y);
  }
}
void srh(int x, int to) {
  sk.push_back(x), vis[x] = 1;
  if (x == to) return pat = sk, sk.pop_back(), void();
  for (int i : g[x]) if (!vis[i]) srh(i, to);
  sk.pop_back();
}

void solve() {
  n = read(), m = read();
  F(i, 1, n) e[i].clear(), mp[i].clear();
  for (int i = 1, u, v; i <= m; i ++) {
    u = read(), v = read();
    mp[u][v] ++, mp[v][u] ++;
  }
  F(i, 1, n) for (auto j : mp[i])
    e[i].push_back({j.fi, j.se});
  k = (m + n - 2) / (n - 1);
  F(i, 1, n * k) g[i].clear();
  id.clear();
  F(i, 1, n) id.push_back(i);
  F(i, 1, k) {
    for (int j : id) vis[j] = 0;
    for (int j : id) if (!vis[j]) {
      sum = 0, tmp.clear(), dfs(j, 0, i);
      if (tmp.size() * (k - i) < sum / 2)
        { id = tmp; break; }
    }
  }
  int u = id[0], v = id[1];
  cout << u << ' ' << v << '\n';
  F(i, 1, k) {
    F(j, 1, n) vis[(i - 1) * n + j] = 0;
    srh(trs(u, i), trs(v, i));
    cout << pat.size() << ' ';
    for (int j : pat) cout << j - (i - 1) * n << ' ';
    cout << '\n';
  } 
}

int main() {
  int T = read();
  while (T --) solve();
  return 0;
}
```
