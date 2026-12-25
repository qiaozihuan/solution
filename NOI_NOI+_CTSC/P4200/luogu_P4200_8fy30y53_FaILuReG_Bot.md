模拟赛时用了 3h 狂砍 90pts，畏惧了。

很自然地想到用 multiset 去搞这个东西。

我们每一次加入时对一个位置上的所有点更新一次贡献，移除一个点时对这个点结算贡献。

这些贡献我们存在每个位置对应的一个数组中。

具体地，我们分别存最大的士气值，那一时刻的最大值和次大值。

那么一个点的贡献为在这个时刻之后所有的贡献中最优的那一个。

为了更快地找到一个点最优的方案，我们考虑舍弃掉一些时间靠前且不优的贡献。这样我们发现我们对于每次加入贡献都在计算一个类似于单调栈的东西。

那么找到对应的最优贡献也很简单了，只需要对该点上一次被转移的时刻进行二分即可。

$O(n \log n)$，大常数。

```cpp
namespace Xterfusion{ // x x xxx
  const int N = 3e5 + 5;
  multiset<int> s[N];
  map<pair<int, int>, int> mp;
  int t[N], w[N], p[N], n, m, tot = 0;
  int mxc[N], mxp[N];
  vector<pair<int, int> > sc[N], sp[N], sq[N];
  auto update_tag = [](int x){
    if (sc[p[x]].size()){
      int L = 0, R = sc[p[x]].size() - 1;
        while (L < R){
        int mid = (L + R) >> 1;
        if (sc[p[x]][mid].se >= t[x]) R = mid;
        else L = mid + 1;
      }
      if (sc[p[x]][L].se >= t[x]) Max(mxc[x], sc[p[x]][L].fi);
    }
    if (sp[p[x]].size()){
      int L = 0, R = sp[p[x]].size() - 1;
      while (L < R){
        int mid = (L + R) >> 1;
        if (sp[p[x]][mid].se >= t[x]) R = mid;
        else L = mid + 1;
      }
      if (sp[p[x]][L].se >= t[x]){
        if (sp[p[x]][L].fi == w[x]) Max(mxp[x], sq[p[x]][L].fi);
        else Max(mxp[x], sp[p[x]][L].fi);
      }
    }
  };
  void main(){
    auto del = [](int x){
      s[p[x]].erase(s[p[x]].find(w[x]));
      update_tag(x);
    };
    auto add = [](int x){
      s[p[x]].insert(w[x]);
      if (s[p[x]].size() == 1) return ;
      int nc = s[p[x]].size() - 1;
      auto it = s[p[x]].end(); -- it;
      int np = *it; -- it; int nq = *it;
      while (!sc[p[x]].empty() && sc[p[x]].back().fi < nc)
        sc[p[x]].pop_back();
      sc[p[x]].push_back({nc, t[x]});
      while (!sp[p[x]].empty() && make_pair(sp[p[x]].back().fi, 
        sq[p[x]].back().fi) < 
        make_pair(np, nq)) sp[p[x]].pop_back(), sq[p[x]].pop_back();
      sp[p[x]].push_back({np, t[x]});
      sq[p[x]].push_back({nq, t[x]});
    };
    cin >> n;
    rep(i, 1, n){
      cin >> w[i]; int x, y; cin >> x >> y;
      if (!mp.count(make_pair(x, y)))
        mp[make_pair(x, y)] = ++ tot;
      int tp = mp[make_pair(x, y)];
      p[i] = tp; add(i);
    } cin >> m;
    rep(i, 1, n){
      mxc[i] = s[p[i]].size() - 1;
      if (s[p[i]].size() > 1){
        auto it = s[p[i]].rbegin();
        if (*it == w[i]) -- it;
        mxp[i] = *it;
      }
    }
    rep(tm, 1, m){
      int v, x, y;
      cin >> v >> x >> y;
      if (!mp.count(make_pair(x, y)))
        mp[make_pair(x, y)] = ++ tot;
      int tp = mp[make_pair(x, y)];
      del(v); p[v] = tp, t[v] = tm; add(v);
    }
    rep(i, 1, n) update_tag(i);
    rep(i, 1, n)
      cout << 1ll * mxc[i] * mxp[i] << '\n';
  }
}
```
