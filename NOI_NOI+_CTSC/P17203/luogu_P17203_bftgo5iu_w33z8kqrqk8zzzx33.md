其实这道题可以加强到任意图。

@Register_int 的题解已经梳理清楚核心几何转换：只考虑线段上的交点，然后问题变成支持如下操作
1. 开启一个节点
2. 关掉一个节点
3. 对包含 $u$ 的开节点连通块打标记 $a_v\leftarrow \max(a_v,S_u)$，$S_u$ 为 $u$ 的连通块大小。 

假如有 $n$ 个节点，$m$ 条边。~~显然ett可以支持~~ 考虑更优雅的结构。

由于题目性质，任意一个节点存活时间范围为一个区间，即最多开/关一次，从而每一条边的存活时间也是一个区间 $[l_i,r_i)$。考虑对这些区间线段树分治。

进而由于题目性质我们不需要真实支持操作3。线段树分治线段树的遍历过程中只会添加新的边，而实际要求是在所有边加完之后统一打 $a_v\leftarrow \max(a_v,S_u)$ 标记，等价于加一条边使对这条边所形成的新连通块打标记。

如何在并查集上打标记？并查集森林之外再维护一个合并顺序森林，保留并查集的根节点所对应的合并森林节点，合并时创造一个新的合并森林节点，而溯洄时将合并森林的节点的标记下传后再删除。

时间复杂度 $O(nm\log^2 n)$，但是第二个 log 纯来自于并查集，常数很低。

```cpp
class rollbacker {
public:
  explicit rollbacker(int n, const std::vector<int>&ini) : fa(n),sz(n,1),hR(n),hB(2*n+5),csz(n) {
    std::iota(fa.begin(), fa.end(), 0);
    std::iota(hR.begin(), hR.end(), 0);
    std::copy(ini.begin(), ini.end(), hB.begin());
    rbk.reserve(n);
  }

  int snapshot() { return rbk.size(); }

  void rollback(int checkpoint) {
    while(rbk.size() > checkpoint) rollbackOne();
  }
  void unite(int u, int v) {
    int ru=findRoot(u),rv=findRoot(v);
    if(ru==rv) return;
    int lH=hR[ru], rH=hR[rv];
    hB[csz++] = sz[ru]+sz[rv];
    if(sz[ru]<sz[rv])
      std::swap(ru, rv);
    rbk.push_back({ru,rv,sz[ru],hR[ru],hR[fa[rv]=ru]=csz-1,lH,rH,});
    sz[ru] += sz[rv];
  }
  int bestForVertex(int v){return hB[v];}

private:
  struct Change {
    int large, small, oldsz, oldH;
    int hist, lH, rH;
  };

  int csz;
  std::vector<int> fa, sz, hR, hB;
  std::vector<Change> rbk;
  int findRoot(int x) {
    while(fa[x]!=x) x=fa[x];
    return x;
  }

  void rollbackOne() {
    Change ch = rbk.back(); rbk.pop_back();
    hB[ch.lH] = std::max(hB[ch.lH],hB[ch.hist]);
    hB[ch.rH] = std::max(hB[ch.rH],hB[ch.hist]);
    fa[ch.small]=ch.small, sz[ch.large]=ch.oldsz, hR[ch.large]=ch.oldH;
    --csz;
  }
};

class solver {
public:
  solver(std::vector<Con>&cons, std::vector<std::pair<int, int>>&ed, std::vector<int>&ans) : cons(cons),ed(ed),ans(ans),n(cons.size()) {}

  void processLine(const Line& line) {
    std::vector<Event> events; events.reserve(n);
    std::vector<int> cack(n,0), eventRank(n,-1), kind(n,0);

    i128 ai=line.a, bi=line.b, ci=line.c;
    i128 ns = ai * ai + bi * bi;
    for(int u = 0; u < n; u++) {
      i128 au=cons[u].a, bu=cons[u].b, cu=cons[u].c;
      i128 a = ai * bu - bi * au, dot = au * ai + bu * bi;
      i128 b = cu * ns - ci * dot;
      if(a == 0){cack[u] = (b>=0);continue;}
      kind[u]=(a>0?1:-1);
      i128 num=-b,den=a;
      if(den<0) den=-den, num=-num;
      events.push_back({num, den, u, kind[u]});
    }

    std::sort(events.begin(), events.end());
    int dist=0;
    for(int p=0,q;p<events.size();p=q) {
      q=p+1;
      while(q<events.size()&&events[p]==events[q])++q;
      for(int k=p;k<q;k++)
        eventRank[events[k].vertex] = dist;
      dist++;
    }
    int states = std::max(1, dist);
    std::vector<int> acL(n), acR(n);
    for(int u = 0; u < n; u++) {
      if(cack[u]) acL[u]=0, acR[u]=states;
      else if(kind[u] > 0) acL[u]=eventRank[u], acR[u]=states;
      else if(kind[u] < 0) acL[u]=0, acR[u]=eventRank[u]+1;
      else acL[u]=0, acR[u]=0;
    }
    std::vector<Tedge> tedges;
    tedges.reserve(ed.size());
    for(auto [u, v] : ed){
      int l=std::max(acL[u], acL[v]), r=std::min(acR[u], acR[v]);
      if(l<r) tedges.push_back({u,v,l,r});
    }
    if(tedges.empty()) return;
    std::vector<int> edgeIds(tedges.size());
    std::iota(edgeIds.begin(), edgeIds.end(), 0);
    rollbacker dsu(n, ans);
    dfs(0, states, std::move(edgeIds), tedges, dsu);
    for(int v=0; v<n; v++)
      ans[v]=std::max(ans[v], dsu.bestForVertex(v));
  }

private:
  std::vector<Con> cons;
  std::vector<std::pair<int, int>> ed;
  std::vector<int>& ans;
  int n;

  void dfs(int L, int R, std::vector<int>&& edgeIds, const std::vector<Tedge>& edges, rollbacker& dsu) {
    int checkpoint = dsu.snapshot(), mid = (L+R)/2;
    std::vector<int> leftIds, rightIds;
    if(R-L != 1)
      leftIds.reserve(edgeIds.size()), rightIds.reserve(edgeIds.size());
    for(int id:edgeIds){
      Tedge e = edges[id];
      if(e.l <= L && R <= e.r) {
        dsu.unite(e.u, e.v);
        continue;
      }
      if(e.l < mid && L < e.r) leftIds.push_back(id);
      if(e.l < R && mid < e.r) rightIds.push_back(id);
    }
    if(R - L != 1) {
      if(!leftIds.empty()) dfs(L, mid, std::move(leftIds), edges, dsu);
      if(!rightIds.empty()) dfs(mid, R, std::move(rightIds), edges, dsu);
    }
    dsu.rollback(checkpoint);
  }
};
```
