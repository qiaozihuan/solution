### [P11488 「Cfz Round 5」Zhòng shù](/problem/P11488)

T4 怒码 3.22KB AK 月赛 Div.2。

我在这道题上感受到了厚重的历**史**的沧桑感。

注意到，有用的结点（操作中出现的 $x$），和本质不同的深度（添加的链很长，连续的深度，会有很大一部分，结点数量都相同），数量都只有 $O(m)$ 级别。显然离散化处理一下。

离线下来。先将操作中出现的所有 $x$ 离散化。

```cpp
// op[i], x[i], l[i], k[i] 是操作参数同题面
// vec 是一个 vector，存的 {n, i} 指第 i 次操作，添加最大结点为 n
// id[i] 和 q 是节点的离散化数组及长度
F(i, 1, m) {
  cin >> op[i];
  if (op[i] <= 2) cin >> x[i], id[++q] = x[i];
  if (op[i] == 1)
    cin >> l[i] >> k[i],
    vec.push_back({n += l[i] * k[i], i});
}
sort(id + 1, id + q + 1), q = unique(id + 1, id + q + 1) - id - 1;
```

然后对每个结点，取原树上最近的祖先为父亲，建树。过程中可以维护这些点在原树上的深度 $dep$。

```cpp
// b[i] 和 w 是深度的离散化数组及长度
// dep[i] 是 i 的深度，nl[i] 和 nr[i] 是添加 i 时的链头和链尾的深度，top[i] 是链头
F(i, 2, q) {
  auto [s, t] = *lower_bound(vec.begin(), vec.end(), (pii) {id[i], 0});
// vec 的元素显然递增，二分出 i 在哪次操作添加，和那次操作后的最大结点
  int f = lower_bound(id + 1, id + q + 1, x[t]) - id;
  top[i] = x[t] + (k[t] - (s - id[i]) / l[t] - 1) * l[t] + 1;
  if (top[i - 1] == top[i]) e[i - 1].push_back(i);
  else e[f].push_back(i);
// 如果前面有结点和 i 同一个链头，那它一定更小更浅，i 的最近祖先是 i - 1
// 否则，i 的最近祖先只能是那个添加链时的 x
  dep[i] = dep[f] + l[t] - (s - id[i]) % l[t];
  nl[i] = dep[f] + 1, nr[i] = dep[f] + l[t];
  b[++w] = dep[i];
}
```

有用的深度，只有每个有用结点的 $dep$，和每次操作 $1$ 的 $dep _ {x _ i} + 1, dep _ {x _ i} + l _ i$，深度也离散化掉。

```cpp
// ql[i] 和 qr[i] 指第 i 次操作添加的链的链头和链尾的深度
F(i, 1, m) if (op[i] <= 2) x[i] = lower_bound(id + 1, id + q + 1, x[i]) - id;
F(i, 1, m) if (op[i] == 1)
  b[++w] = dep[x[i]] + 1, b[++w] = dep[x[i]] + l[i];
sort(b + 1, b + w + 1), w = unique(b + 1, b + w + 1) - b - 1;
F(i, 1, m) if (op[i] == 1)
  ql[i] = lower_bound(b + 1, b + w + 1, dep[x[i]] + 1) - b,
  qr[i] = lower_bound(b + 1, b + w + 1, dep[x[i]] + l[i]) - b;
F(i, 2, q)
  dep[i] = lower_bound(b + 1, b + w + 1, dep[i]) - b,
  nl[i] = lower_bound(b + 1, b + w + 1, nl[i]) - b,
  nr[i] = lower_bound(b + 1, b + w + 1, nr[i]) - b;
```

查询有 $O(m)$ 次，肯定期待 $O(1)$ 或者 $O(\log m)$ 的复杂度。同时注意到添加 $k$ 条长为 $l$ 的链这种操作，就非常像，对 $dep$ 上长为 $l$ 的区间进行区间加 $k$。于是尝试用线段树去维护每个 $dep$ 的结点数量，现在至少需要区间加和求全局最值两个操作，并且由于离散化所以并不需要动态开点。

```cpp
// mx[i] 是区间 max，tag[i] 是加法懒标记
LL mx[N << 2], tag[N << 2];
void Pushup(int u) { mx[u] = max(mx[u << 1], mx[u << 1 | 1]); }
void Maketag(int u, LL k) { mx[u] += k, tag[u] += k; }
void Pushdown(int u) {
  if (tag[u])
    Maketag(u << 1, tag[u]),
    Maketag(u << 1 | 1, tag[u]),
    tag[u] = 0;
}
void Update(int ql, int qr, LL k, int l, int r, int u) {
  if (ql <= l && r <= qr) return Maketag(u, k);
  Pushdown(u); int mid = l + r >> 1;
  if (ql <= mid) Update(ql, qr, k, l, mid, u << 1);
  if (qr > mid) Update(ql, qr, k, mid + 1, r, u << 1 | 1);
  Pushup(u);
}
```

接下来考虑如何维护两种操作。

操作 $1$ 显然是对 $[ql _ i, qr _ i]$ 区间加 $k$ 就行了，并且记录一下在 $x _ i$ 进行的所有操作（因为接下来删点可能要把这些贡献减掉）。

操作 $2$ 首先有一个 naive 的想法，先把 $x _ i$ 所在的那个链上，它后面的点减掉，然后从 $x _ i$ dfs 下去，一个一个删过去，就是把操作 $1$ 的贡献减掉。

```cpp
// qu[u] 存的是在 u 上进行的操作 1 的 ql, qr 和 k
// vis[u] = 1 表示 u 已被删掉
void Dfs(int u) {
  for (auto [l, r, k] : qu[u]) Update(l, r, -k, 1, w, 1);
  vis[u] = 1, qu[u].clear();
  for (auto v : e[u]) if (!vis[v]) Dfs(v);
}

F(i, 1, m) {
  if (op[i] == 1)
    qu[x[i]].push_back({ql[i], qr[i], k[i]}),
    Update(ql[i], qr[i], k[i], 1, w, 1);
  else if (op[i] == 2)
    Update(dep[x[i]], nr[x[i]], -1, 1, w, 1), Dfs(x[i]);
  else cout << mx[1] << "\n";
}
```

但这样是错的，考虑两种情况，都有前提 $v$ 是 $u$ 的子结点，$v$ 已经被删掉，这次要删 $u$：

- $u, v$ 在同一条链上加进来。如果直接减 $u$ 链上后面的点，$v$ 后面这一部分显然会多减一遍，需要把它再加回来。

- 或者，$v$ 是在 $u$ 底下的链添加进来。如果直接减 $u$ 的操作 $1$ 贡献，也会把 $v$ 下面这一部分多减一遍，需要加回来。

然后在 dfs 里面加一行特判就可以了，主函数那一部分不用改。

有一种容斥的感觉（？）。

```cpp
void Dfs(int u) {
  for (auto [l, r, k] : qu[u]) Update(l, r, -k, 1, w, 1);
  vis[u] = 1, qu[u].clear();
  for (auto v : e[u])
    if (!vis[v]) Dfs(v);
    else Update(dep[v], nr[v], 1, 1, w, 1);
}
```

这很暴力是吗。但是每个点最多被访问两次，一次是删自己，一次是删父亲，是 $O(m)$ 级别的。然后每个点上的操作 $1$ 个数加起来也是 $O(m)$ 级别的。所以复杂度均摊下来是 $O(m \log m)$。

完整的代码就不放了~~太长了贴在最后太丑~~。
