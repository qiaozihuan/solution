注意到必然删除一条连接相邻点的边，第二条任意，如果删除两条割边答案显然，如果是附加的边，那么就是把图分成两份，实现如下。
```cpp
int u = 1;
while(u != n + 1) {
  ++ Cnt;
  Sum[Cnt] = Suf[Cnt] = Siz[u];
  u = nxt[u];
  // nxt 是后面第一个和 u 不是一个边双连通分量的点
}
for(int i = 2;i <= Cnt;++ i) Sum[i] += Sum[i - 1];
for(int i = Cnt - 1;i >= 1;-- i) Suf[i] += Suf[i + 1];
int Mx = 0, cMx = 0;
for(int i = 2, kt;i <= Cnt;++ i) {
  kt = Sum[i - 1] * Suf[i] * 2;
  if(Mx < kt) {
    cMx = Mx;
    Mx = kt;
  } else cMx = max(cMx, kt);
}
res = max(res, Mx + cMx);
for(int i = 1;i <= n;++ i) cl[i] += cl[i - 1];
// cl 是覆盖情况，使用差分做
for(int i = 1;i <= n;++ i)
  if(cl[i] <= 1) res = max({res, i * (n - i) * 2, (i - 1) * (n - i + 1) * 2});
```

重点到了，从一个复杂环中，截出一段，如果一段 $[l, r]$ 可以截出，那么边 $(l, l - 1)$ 和 $(r, r + 1)$ 在同一个简单环上，且这个简单环只包含一条附加边，考虑边的覆盖情况手推一下发现满足条件的 $[l, r]$ 都会被相同的边集覆盖，我们给每条附加边赋予一个随机边权 $x$，每条相邻边的覆盖情况为**覆盖到这条边的边权异或和**，为什么呢？因为这样不好卡，还好写！对于所有覆盖情况相同的点维护一个集合，将最接近 $\frac{n}{2}$ 的差值记作 $y$，那么这个集合对答案的贡献就是 $2 y (n - y)$。  
最后注意一下交互格式，随机数可以使用 `mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());`。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int Mt = 5e5 + 5;
int n, m, fa[Mt], nxt[Mt], Siz[Mt], Sum[Mt], Suf[Mt], Cnt, res, cl[Mt], dis[Mt], p[Mt];
inline int find(int x) {
  if(x == fa[x]) return x;
  return fa[x] = find(fa[x]);
}
mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());
map<int, vector<int> > mp;
long long findEdges(signed N, std::vector<signed> A, std::vector<signed> B) {
  n = N, m = A.size();
  for(int i = 1;i <= n;++ i) {
    fa[i] = i;
    nxt[i] = i + 1;
    Siz[i] = 1;
  }
  for(int i = 1, u, v, kt;i <= m;++ i) {
    u = A[i - 1], v = B[i - 1];
    if(u > v) swap(u, v);
    ++ cl[u], -- cl[v + 1];
    int ktt = rnd() * i;
    p[u] ^= ktt;
    p[v] ^= ktt;
    kt = u = find(u);
    u = nxt[u];
    while(u <= v) {
      fa[u] = kt;
      nxt[kt] = max(nxt[kt], nxt[u]);
      Siz[kt] += Siz[u];
      u = nxt[u];
    }
  }
  for(int i = 2;i < n;++ i) p[i] = p[i - 1] ^ p[i];
  for(int i = 1;i < n;++ i) mp[p[i]].push_back(i);
  for(auto it : mp) {
    for(int i = 0;i < it.second.size();++ i) {
      int Pos = upper_bound(it.second.begin(), it.second.end(), n / 2 - it.second[i]) - it.second.begin();
      if(Pos != i && Pos != it.second.size())
        res = max({res, abs(it.second[i] - it.second[Pos]) * (n - abs(it.second[i] - it.second[Pos])) * 2});
      -- Pos;
      if(Pos != i && Pos >= 0)
        res = max({res, abs(it.second[i] - it.second[Pos]) * (n - abs(it.second[i] - it.second[Pos])) * 2});
      -- Pos;
      if(Pos != i && Pos >= 0)
        res = max({res, abs(it.second[i] - it.second[Pos]) * (n - abs(it.second[i] - it.second[Pos])) * 2});
    }
  }
  int u = 1;
  while(u != n + 1) {
    ++ Cnt;
    Sum[Cnt] = Suf[Cnt] = Siz[u];
    u = nxt[u];
  }
  for(int i = 2;i <= Cnt;++ i) Sum[i] += Sum[i - 1];
  for(int i = Cnt - 1;i >= 1;-- i) Suf[i] += Suf[i + 1];
  int Mx = 0, cMx = 0;
  for(int i = 2, kt;i <= Cnt;++ i) {
    kt = Sum[i - 1] * Suf[i] * 2;
    if(Mx < kt) {
      cMx = Mx;
      Mx = kt;
    } else cMx = max(cMx, kt);
  }
  res = max(res, Mx + cMx);
  for(int i = 1;i <= n;++ i) cl[i] += cl[i - 1];
  for(int i = 1;i <= n;++ i)
    if(cl[i] <= 1) res = max({res, i * (n - i) * 2, (i - 1) * (n - i + 1) * 2});
  return res;
}
```
