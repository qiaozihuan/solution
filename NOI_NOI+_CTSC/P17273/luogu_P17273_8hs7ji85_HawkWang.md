先把两种走法都建边，跑一次强连通分量，然后可以发现在一个分量中，$MAX$ 边一定是一条链，$MIN$ 边一定是一条反向的链，而且不同分量把原序列划分成了若干个段，两个相邻连通分量间可能有一条边，可能没有边。

有性质，机器人 $i,j,k$ 满足 $pos_i\le pos_j\le pos_k$，那么显然无论经过什么操作，都有 $pos_i\le pos_j\le pos_k$，于是可以只考虑最左和最右的两个机器人。

显然，两个机器人在同一个强连通分量内，一定有解，直接随便选个方向一直走就行。

如果不在，再看两个强连通分量是否能到达同一个强连通分量，由于在序列上，就直接判断时不是形如 $u\to a\to b\gets c\gets v$ 即可（这里面的符号都代表缩点后的一个强连通分量），如果不能，直接给无解。

剩下的大多数都是有解的，但是还有一个 corner case，那就是形如 $d\gets u\to a\to b\gets c\gets v\to e$ 这种情况。如果 $u$ 到达 $a$ 前 $v$ 就到达 $e$ 了且 $v$ 到达 $c$ 前 $u$ 就到 $d$ 了，那就倒闭了。这个简单判一下也是容易的。

不难证明，剩下的都有解。

```cpp
int n, q, a[N];
vector <int> edge[N];
int dfn[N], low[N], ar, ins[N], blg[N];
stack <int> st;
void tarjan(int p){
  dfn[p] = low[p] = ++ ar, st.push(p), ins[p] = 1;
  for (auto to : edge[p]){
    if (!dfn[to]){
      tarjan(to);
      chkmn(low[p], low[to]);
    }else if (ins[to]) chkmn(low[p], dfn[to]);
  }
  if (low[p] == dfn[p]) while (!st.empty()){
    int t = st.top(); st.pop(), ins[t] = 0, blg[t] = p;
    if (t == p) break;
  }
}
vector <int> dir;
vector <pii> area, opo;
void initialize(std::vector<int> p){
  n = p.size();
  for (int i = 1; i <= n; i ++) a[i] = p[i - 1], a[i] ++;
  for (int i = 1; i <= n; i ++){
    a[0] = a[n + 1] = 0;
    edge[i].pb(max({pii(a[i - 1], i - 1), pii(a[i], i), pii(a[i + 1], i + 1)}).second);
    a[0] = a[n + 1] = n + 1;
    edge[i].pb(min({pii(a[i - 1], i - 1), pii(a[i], i), pii(a[i + 1], i + 1)}).second);
  }
  for (int i = 1; i <= n; i ++) if (!dfn[i]) tarjan(i);
  for (int i = 1; i <= n; ){
    int j = i;
    while (j <= n && blg[i] == blg[j]) j ++;
    area.pb(i, j - 1);
    i = j;
  }
  for (uint i = 0; i + 1 < area.size(); i ++){
    int u = area[i].second, v = area[i + 1].first;
    int flag = 0;
    for (auto to : edge[u]) if (to == v){ flag = 1; break; }
    for (auto to : edge[v]) if (to == u){ assert(flag == 0), flag = -1; break; }
    dir.pb(flag);
  }
  for (uint i = 0; i < dir.size(); ){
    if (dir[i] == 0){ i ++; continue; }
    uint j = i;
    while (j < dir.size() && dir[j] == 1) j ++;
    while (j < dir.size() && dir[j] == -1) j ++;
    opo.pb(i, j);
    i = j;
  }
}
bool exists_program(std::vector<int> vec){
  int l = vec[0] + 1, r = vec.back() + 1;
  int lid = upper_bound(area.begin(), area.end(), pii(l, inf)) - area.begin() - 1;
  int rid = upper_bound(area.begin(), area.end(), pii(r, inf)) - area.begin() - 1;
  if (lid == rid){
    return 1;
  }
  int opoid = upper_bound(opo.begin(), opo.end(), pii(lid, inf)) - opo.begin() - 1;
  assert(~lid), assert(~rid);
  if (!~opoid){
    return 0;
  }
  auto [llim, rlim] = opo[opoid];
  if (rid > rlim || lid < llim){
    return 0;
  }
  if (lid == llim && rid == rlim){
    if (lid && dir[lid - 1] == -1 && rid < (int)dir.size() && dir[rid] == 1){
      auto[l1, r1] = area[lid];
      auto[l2, r2] = area[rid];
      int d1 = max({pii(a[l - 1], l - 1), pii(a[l], l), pii(a[l + 1], l + 1)}).second;
      int d2 = max({pii(a[r - 1], r - 1), pii(a[r], r), pii(a[r + 1], r + 1)}).second;
      if (r1 - l >= r2 - r && r - l2 >= l - l1 && d1 - l == d2 - r){
        return 0;
      }
    }
  }
  return 1;
}
```
