看起来像树形 DP。

不妨建立虚拟根节点 $0$，收益为 $0$，将森林变成树。

我们思考一下是如何决策的。设现在在 $u$，肯定是从 $u$ 到达它的某个子树内，且这个子树应当满足能在不破产的情况下带来正收益。如果没有正收益，肯定是不优的，没必要进去溜一圈。

那么，我们设 $l_u$ 表示进入以 $u$ 为根节点的子树，能不破产且带来正收益的情况下本金至少为多少，注意，我们不要求正收益尽可能大，只要有且需要的门槛 $l_u$ 尽可能小即可。特别地，如果无法带来正收益，$l_u=+\infty$。

假设求出来 $l_u$ 后，若某时手上的本金为 $s$。则下一步一定是去现在能扩展到的所有点 $v$ 中，$s \ge l_v$ 且 $l_v$ 最小的那个（这可以使用堆来维护），我们贪心地每次选门槛最低的以获得正收益，来为后面选择门槛更高的作准备，这样一定是不劣的。选择完毕后，将 $v$ 对应的带来的贡献给 $s$ 即可。

如何求解 $l_u$？为了获得正收益，我们会不断地从 $u$ 向下扩展形成一个连通块。且类似于答案求解，我们每次会贪心地优先扩展所有可以扩展到的点 $v$ 中 $l_v$ 最小的，那么，我们对于每个 $u$ 维护一个堆 $h_u$ 存储现在可扩展到的点，按照 $l$ 的值排序。每次取出队首（设为 $x$）扩展，根据连通块现在的总收益以及 $l_x$ 来更新 $l_u$。然后将 $h_x$ 并入 $h_u$，作为下一步可扩展的点，合并可以使用可并堆或启发式合并。

最终，容易发现树被分成了几个连通块，令 $w_u$ 为扩展到 $u$ 对总本金的贡献。对于某个连通块的根节点 $r$，我们用 $w_r$ 来总领整个连通块的贡献以及 $l_r$ 为其门槛（因为我们必定会先扩展到 $r$，再为了弥补损失，来选取整个连通块），且对于其他不是连通块根节点的点 $u$，我们令 $l_u=w_u=0$，因为它们的门槛以及贡献已经被根节点算过。

:::info[code]

```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;
using pii = pair<ll, ll>;

const int MAXN = 3e5 + 5;
const ll INF = 3e18;

int n, a[MAXN];
ll k, low[MAXN], val[MAXN], ans;//low[u] 即 l[u]，val[u] 即 w[u]
vector<int> G[MAXN];
mt19937 rnd(time(0));

struct Node{
  int ls, rs, pri;
  pii val;
};

struct DS{//随机堆
  Node tr[MAXN];
  int rt[MAXN], tot;

  int Newnode(pii x){
    tr[++tot] = {0, 0, rnd(), x};
    return tot;
  }

  int M(int x, int y){
    if(!x || !y) return x ^ y;
    if(tr[x].val > tr[y].val) swap(x, y);
    if(rnd() & 1) swap(tr[x].ls, tr[x].rs);
    tr[x].ls = M(tr[x].ls, y);
    return x;
  }

  void Push(int u, pii x){ rt[u] = M(rt[u], Newnode(x)); }

  void Pop(int u){ rt[u] = M(tr[rt[u]].ls, tr[rt[u]].rs); }

  pii Top(int u){ return tr[rt[u]].val; }

  bool Empty(int u){ return !rt[u]; }

  void Merge(int u, int v){ rt[u] = M(rt[u], rt[v]); }
}Q;

void dfs(int u){
  for(int v : G[u]){
    dfs(v);
    Q.Push(u, {low[v], v});
  }
  if(a[u] > 0){
    low[u] = 0, val[u] = a[u];//大于 0，自己就是正贡献
  }else{
    low[u] = -a[u]/*注意先到 u，所以门槛至少是 -a[u]*/, val[u] = a[u]/*总贡献*/;
    for(; !Q.Empty(u) && val[u] <= 0 && Q.Top(u).first != INF; ){//只要非正，就不断扩展，同时可扩展的点应提供正贡献（即 Q.Top(u).first != INF）
      int v = Q.Top(u).second; Q.Pop(u);
      low[u] = max(low[u], low[v] - val[u]);//更新 l[u]
      val[u] += val[v];//累加总贡献
      low[v] = val[v] = 0;//v 不是连通块根节点了，l[u] = w[u] = 0
      Q.Merge(u, v);//合并堆
    }
    if(val[u] <= 0) low[u] = INF;//无法贡献正收益
  }
}



int main(){
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> k;
  for(int i = 1, p; i <= n; i++){
    cin >> a[i] >> p;
    G[p].push_back(i);
  }
  dfs(0);
  priority_queue<pii, vector<pii>, greater<pii>> pq;//按照 l[u] 从小到大的小根堆
  for(pq.push({low[0], 0}); !pq.empty() && ans + k/*记得加上原来的本金*/ >= pq.top().first; ){
    int u = pq.top().second; pq.pop();
    ans += val[u];//累加贡献
    for(int v : G[u]) pq.push({low[v], v});//扩展
  }
  cout << ans;
  return 0;
}
``````
:::
