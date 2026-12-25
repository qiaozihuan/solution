先手选了一条边之后变成了两个定根的问题，那么就要算出来这两个定根问题的 SG 函数就好了。

考虑定根怎么做，设根是 $r$，假设选择了一条边 $(u, fa_u)$，那么下一步只能在 $u$ 的子树或者 $fa_{u} \to r$ 的链上选，一条链的 SG 函数显然是链长 $\bmod 2$，那么就有转移
$$
\text{SG}(u) = \operatorname{mex}_{{v \in \text{sub}(u)}}(\text{SG}(v) \oplus [(d_{u} - d_{v} - 1) \bmod 2])
$$
直接做是 $O(n^2)$ 的，考虑优化，考虑一个 $u$ 的儿子 $v$，记 $v$ 的后继状态集合为 $S$，如果 $\text{SG}(v) = 2k / 2k + 1$，说明 $S$ 中包含了所有 $[0, 2k - 1]$ 的数，而从 $v$ 到 $u$ 的变换会使得 $S$ 中所有数异或 $1$，由于这些数两两配对，所以对于 $[0, 2k - 1]$ 的部分我们不用管。

考虑 $\text{SG}(v) = 2k + 1$ 的情况，如果 $u$ 能从 $S$ 中掏出一个 $2k$ 的话，那么 $v$ 就可以从 $S$ 中掏出一个 $2k + 1$ 的状态，这是矛盾的。

同理，对于 $\text{SG}(v) = 2k$ 的情况，如果 $u$ 能从 $S$ 中掏出 $2k + 1$，那么 $v$ 就能掏出来一个 $2k$，这也是矛盾的。

根据上述推理我们可以得到 $\left\lfloor  \frac{\text{SG}(u)}{2}  \right\rfloor \geq \left\lfloor  \frac{\text{SG}(v)}{2}  \right\rfloor$，这意味着 $v$ 给 $u$ 提供的后继状态中不可能含有 $\geq 2(k + 1)$ 的数，否则设这个点是 $z$，就有 $\left\lfloor  \frac{\text{SG}(z)}{2}  \right\rfloor > \left\lfloor  \frac{\text{SG}(v)}{2}  \right\rfloor$，这是矛盾的。

综上，我们可以得到 $v$ 给 $u$ 提供的后继集合一定是 $[0, 2k - 1] \cup \{\text{SG}(v)\}$，所以说 $\text{SG}(u)$ 只与 $\text{SG}(v)$ 的最大值与严格次大值 $(x, y)$ 有关，如果 $x \oplus y = 1$ 就是 $2(x + 1)$，否则就是 $x \oplus 1$。

因为要枚举第一条边，所以你还需要知道每个点外子树的 SG 值，容易维护儿子的前后缀信息进行换根，复杂度线性。
```c++
void add(T &x, int y) {
  if (y > x.first) {
    x.second = x.first;
    x.first = y;
  }
  else if (y < x.first) {
    x.second = max(x.second, y);
  }
}
int get(T x) {
  auto [s1, s2] = x;
  if (s1 == -1 && s2 == -1) {
    return 0;
  }
  if ((s1 ^ s2) == 1) {
    return s1 + 1;
  }
  return s1 ^ 1;
}
void dfs(int u, int p) {
  s[u] = {-1, -1};
  if (p) {
    g[u].erase(find(all(g[u]), p));
  }
  if (!sz(g[u])) {
    sg[u] = 0;
    return ;
  }
  for (auto v : g[u]) {
    if (v == p) {
      continue;
    }
    dfs(v, u);
    add(s[u], sg[v]);
  }
  sg[u] = get(s[u]);
}
void dfs2(int u) {
  vector<T> pre(sz(g[u])), suf(sz(g[u]));
  T now = {-1, -1};
  for (int i = 0; i < sz(g[u]); i++) {
    add(now, sg[g[u][i]]);
    pre[i] = now;
  }
  now = {-1, -1};
  for (int i = sz(g[u]) - 1; i >= 0; i--) {
    add(now, sg[g[u][i]]);
    suf[i] = now;
  }
  for (int i = 0; i < sz(g[u]); i++) {
    T now = {out[u], -1};
    if (i) {
      add(now, pre[i - 1].first);
      add(now, pre[i - 1].second);
    }
    if (i + 1 < sz(g[u])) {
      add(now, suf[i + 1].first);
      add(now, suf[i + 1].second);
    }
    out[g[u][i]] = get(now);
  }
  for (auto v : g[u]) {
    dfs2(v);
  }
}
```
