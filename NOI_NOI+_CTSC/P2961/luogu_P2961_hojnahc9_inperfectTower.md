[镜像。](https://www.luogu.com.cn/article/360z3osw)

随机数算个啥，我有实力，我要正解。

设奶牛 $i$ 能够为 $l_i$ 组带饼干，加入了 $c_i$ 个组。

我们考虑对于一个 $i$，它能够给 $l_i$ 个组带饼干。那我们暴力拆点，把 $i$ 的左部点拆成 $l_i$ 个点，全部向 $i$ 所在的组的右部点连边。

这样我们就得到了一个二分图最大匹配，直接跑个 Dinic 求解。

[AC link](https://www.luogu.com.cn/record/311067761)

::::info[code]
```cpp
#include <bits/stdc++.h>
#define int ll
//#define DEBUG
using namespace std;
using ll = long long;

#include "algorithm"
#include "climits"
#include "queue"
#include "utility"
#include "vector"
#include "set"
using std::vector, std::multiset, std::pair, std::min, std::max, std::queue, std::fill;
/**
 * cap must support: {
 *   cap > int
 *   min(cap, cap)
 *   cap + cap = cap
 *   cap - cap = cap
 *   cap == int
 *   cap() is identity element
 *   cap < cap
 * }
 * Now this only provides dinic version
 **/
template<
class cap,
cap infinity
>struct maxFlow {
  // an one-time object
  struct internalMaxFlow {
    struct internalEdge {
      int v, nxt;
      cap w;
    };
    
    int source, sink;
    vector<int> head, visited, distance, currentArc;
    vector<internalEdge> edges;
    
    void addEdge(int u, int v, cap w) {
      for(; int(head.size()) < max(u, v) + 1; ) {
        head.push_back(-1), currentArc.push_back(-1);
        visited.push_back(0), distance.push_back(-1);
      }
      edges.push_back({v, head[u], w});
      head[u] = edges.size() - 1;
      edges.push_back({u, head[v], 0});
      head[v] = edges.size() - 1;
    }
    
    bool BFS() {
      queue<int> q;
      fill(visited.begin(), visited.end(), 0);
      fill(distance.begin(), distance.end(), -1);
      for(int i = 0; i < int(head.size()); i++) currentArc[i] = head[i];
      q.push(source), distance[source] = 0, visited[source] = 1;
      for(; q.size(); ) {
        int tmp = q.front();
        q.pop();
        for(int i = head[tmp]; ~i; i = edges[i].nxt) {
          if(edges[i].w > 0 && !visited[edges[i].v]) {
            visited[edges[i].v] = 1, distance[edges[i].v] = distance[tmp] + 1, q.push(edges[i].v);
          }
        }
      }
      return visited[sink];
    }
    
    cap DFS(int x, cap cf = infinity) {
      if(cf == cap() || x == sink) return cf;
      cap res = cap();
      for(int &i = currentArc[x]; ~i; i = edges[i].nxt) {
        if(distance[edges[i].v] == distance[x] + 1) {
          cap temp = DFS(edges[i].v, min(cf - res, edges[i].w));
          res = res + temp, edges[i].w = edges[i].w - temp, edges[i ^ 1].w = edges[i ^ 1].w + temp;
          if(cf == res) return res;
        }
      }
      return res;
    }
    
    cap flow() {
      cap ans = cap();
      for(; BFS(); ) {
        cap temp = DFS(source);
        ans += temp;
      }
      return ans;
    }
  };
  
  struct edge {
    int u, v;
    cap w;
    
    bool operator <(const edge &b) const {return u == b.u? (u == b.v? w < b.w : v < b.v) : u < b.u;}
  };
  
  multiset<edge> edges;
  
  void addEdge(int x, int y, cap w) {edges.insert({x, y, w});}
  void deleteEdge(int x, int y, cap w) {edges.erase(edges.find({x, y, w}));}
  
  pair<cap, pair<multiset<edge>, multiset<int> > > flow(int s, int t) {
    internalMaxFlow temp;
    for(auto i : edges) temp.addEdge(i.u, i.v, i.w);
    temp.source = s, temp.sink = t;
    pair<cap, pair<multiset<edge>, multiset<int> > > result = {cap(), {multiset<edge>(), multiset<int>()}};
    result.first = temp.flow();
    for(int i = 0; i < temp.head.size(); i++) {
      for(int j = temp.head[i]; ~j; j = temp.edges[j].nxt) {
        if(!(j % 2) && !temp.edges[j].w) result.second.first.insert({i, temp.edges[j].v, cap()});
      }
      if(temp.distance[i] != -1) result.second.second.insert(i);
    }
    return result;
  }
  pair<pair<cap, int>, multiset<int> > minCut(int s, int t) {
    internalMaxFlow temp;
    maxFlow<long long, INT_MAX> ttemp;
    pair<pair<cap, int>, multiset<int> > result;
    for(auto i : edges) temp.addEdge(i.u, i.v, i.w);
    temp.source = s, temp.sink = t;
    result.first.first = temp.flow();
    for(int i = 0; i < int(temp.head.size()); i++) {
      for(int j = temp.head[i]; ~j; j = temp.edges[j].nxt) {
        if(j % 2 == 0) {
          if(temp.edges[j].w == 0) ttemp.addEdge(i, temp.edges[j].v, 1);
          else ttemp.addEdge(i, temp.edges[j].v, INT_MAX);
        }
      }
    }
    auto tttemp = ttemp.flow(s, t);
    result.first.second = tttemp.first, result.second = tttemp.second.second;
    return result;
  }
};
typedef maxFlow<long long, INT_MAX> classicMaxFlow;

int n, m, s[110], g[110][22], ps[1010], rlm[1010], ans[110];
double lm[1010];
classicMaxFlow flow;

int S() {
  return 0;
}
int L(int x, int y) {
  return ps[x - 1] + y;
}
int R(int x) {
  return ps[n] + x;
}
int T() {
  return ps[n] + m + 1;
}

int gL(int x) {
  return lower_bound(ps + 1, ps + n + 1, x) - ps;
}

signed main() {
#ifndef DEBUG
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
#endif
  cin >> n >> m;
  for(int i = 1; i <= m; i++) {
    cin >> s[i];
    for(int j = 1; j <= s[i]; j++) {
      cin >> g[i][j];
      lm[g[i][j]] += 1.0 / s[i];
    }
  }
  for(int i = 1; i <= n; i++) ps[i] = ps[i - 1] + (rlm[i] = ceil(lm[i]));
  for(int i = 1; i <= m; i++) {
    for(int j = 1; j <= s[i]; j++) {
      for(int k = 1; k <= rlm[g[i][j]]; k++) flow.addEdge(L(g[i][j], k), R(i), 1);
    }
  }
  for(int i = 1; i <= ps[n]; i++) flow.addEdge(0, i, 1);
  for(int i = 1; i <= m; i++) flow.addEdge(R(i), T(), 1);
  auto tmp = flow.flow(S(), T());
  for(auto i : tmp.second.first) {
    if(i.u > S() && i.u < R(1) && i.v >= R(1) && i.v <= R(m)) ans[i.v - ps[n]] = gL(i.u);
  }
  for(int i = 1; i <= m; i++) cout << ans[i] << '\n';
  return 0;
}
```
::::
