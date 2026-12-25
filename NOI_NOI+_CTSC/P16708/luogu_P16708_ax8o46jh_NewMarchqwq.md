简单题，模拟赛的时候被 T1 创飞了没来得及做。

## 题意转化

给定一个带权图，其中权值有奇怪性质。求 $\min\{r-l+1\}$ 使得只保留权值 $l\sim r$ 的点，输入给定的点 $A,B$ 仍连通。

- 奇怪性质：图可以根据权值分层，其中第零层（最上层）只有一个点，每个层上的点只与它前一层、自己层和后一层连边。

## 没用性质的做法

其实这就是 luogu P13661。

- $\Theta(n^2)$：先不考虑奇怪性质，直接枚举 $r$，显然 $l$ 单调可以双指针，每次暴力判断 $l\sim r$ 的范围能否使 $A,B$ 连通即可。
- $\Theta(n\log^2n)$：考虑这种题肯定得分治，然而正常的分治的需要的 $l$ 单调性都是反的，所以只能考虑整体二分，在需要查下去的时候再加边。需要可撤销并查集，所以复杂度是两个老哥。
- $\Theta(n\log n)$：无脑 LCT，但是我觉得它过不了 $n\le 3\times 10^5$。

## 正解

考虑这个图的奇怪性质有啥用。显然要先用并查集缩掉同一层有边的点，然后就看起来好像无法进一步入手了。不急，我们想想一边求解中我们一边能多获得什么东西。

考虑还是固定右端点 $r$，然后我们瞪大眼睛看看这个图权值 $\le r$ 的部分，显然这一部分还是连通。把这一部分从上层到下层定向，那么它看起来是一个 DAG。然而不对！由于我们固定了这个右端点，且右端点之后会增大不减小，所以如果两个点 $u,v$ 都连向 $x$，那么我们在现在和之后都可以把 $u,v$ 合并了。然后还能再往上合并，把 $u,v$ 所有前驱合并掉。因此对 $r$ 归纳一下，实际上合并完之后整个图剩的是一棵外向树，每次相当于就是把两个叶子到 LCA 处，相等深度的地方合并起来。由于合并后整棵树节点个数减一，所以合并的次数是线性的。

现在我们能够随时维护最简的图形态了，考虑知道 $r$ 后此时的答案是什么。发现设树上 $A,B$ 的 LCA 处的权值为 $x$，则答案显然就是 $r-x+1$。那么我们就还需要一边维护图一边维护 $A,B$ 的 LCA。到这里感觉就随便做了，比如用数据结构一直维护 $A,B$ 的祖先序列即可。但是注意到 LCA 其实一直在下降（深度增加），所以甚至数据结构都不是必要的，我们直接考虑把两个序列相等的部分直接弹掉就行了，这一部分能做到线性。

这样就本质上这个性质其实让我们简化的是上面做法只会合并相等深度的地方（它们同层），而非全部并起来乱七八糟，这样子就合理地优化了复杂度。

最终复杂度 $\Theta(n\alpha(n))$，瓶颈是满优化并查集的 $n$ 次合并。本题还有很多个可撤销并查集的 $\Theta(n\log n)$ 做法，其实本质上复杂度分析那个 $n$ 和这个等价，只是那些做法比较难以做到直接维护结构所以需要撤销。

## 代码

**UPD：写完了，现在应该是能找到的所有地方的最短解。**

::::success[code]
```cpp
// 没写按秩合并，nlogn
#include <bits/stdc++.h>
#define rep(i, a, b) for (int i = (a), i##ABRACADABRA = (b); i <= i##ABRACADABRA; i++)
#define drep(i, a, b) for (int i = (a), i##ABRACADABRA = (b); i >= i##ABRACADABRA; i--)
using namespace std;
using ll = long long;

#include "trip.h" // erase it on luogu

int n,m,a,b,now,ans=1e9,id[5000010],dsu[5000010],fa[5000010];
vector<int>G[5000010],Z[5000010];
deque<int>PA,PB;
bool fir=1;
int ff(int x){return dsu[x]==x?x:dsu[x]=ff(dsu[x]);}

void bfs(){
  memset(id,0xff,sizeof(id));
  id[1]=0;
  queue<int>Q;
  Q.push(1);
  while (Q.size()){
    int u=Q.front();
    Q.pop();
    Z[id[u]].push_back(u);
    for (auto v:G[u])if (id[v]==-1){
      id[v]=id[u]+1;
      Q.push(v);
    }
  }
}

void upsol(int x,int y){
  x=ff(x),y=ff(y);
  if (x==y)return ;
  upsol(fa[x],fa[y]);
  dsu[x]=y;
}
int ask(){
  if (fir){
    fir=0;
    int p=a,q=b;
    while (id[p])PA.push_front(ff(p)),p=fa[ff(p)];
    while (id[q])PB.push_front(ff(q)),q=fa[ff(q)];
  }
  while (PA.size()&&PB.size()&&ff(PA[0])==ff(PB[0])){
    ++now;
    PA.pop_front();
    PB.pop_front();
  }
  return now;
}

int min_distinct(int _n,int _m,int _a,int _b,vector<int>_u,vector<int>_v){
  n=_n,m=_m,a=_a+1,b=_b+1;
  rep(i,0,m-1){
    G[_u[i]+1].push_back(_v[i]+1);
    G[_v[i]+1].push_back(_u[i]+1);
  }
  rep(i,1,n)dsu[i]=i;
  bfs();
  if (id[a]>id[b])swap(a,b);
  rep(i,1,n){
    for (auto u:Z[i]){
      for (auto v:G[u])if (id[v]==id[u]-1){
        if (!fa[u])fa[u]=v;
        upsol(fa[u],v);
      }
    }
    for (auto u:Z[i]){
      for (auto v:G[u])if (id[v]==id[u])upsol(u,v);
    }
    if (i>=id[b])ans=min(ans,i-ask()+1);
  }
  return ans;
}
```
::::
