给个很好写的做法。

首先注意到每个点只有权值前三小的颜色有用，因为它顶多和前面、后面都冲突，不可能用到第四小的颜色。因此我们的基本思路就是设计一个额外记录每一位选了什么颜色的 dp，然后对每种颜色用一个数据结构维护它可能选择的所有位置上的 dp 值。

然而我们注意到一个问题：你 dp 时比如 $f(i,x)$ 需要从 $f(j,y)\color{red}{(y\ne x)}$ 转移，也就是说第二维的转移不能关于每个颜色独立。那么怎么办呢？

考虑分步转移。就是说我们定义 $g(i,x)=\min_{y\ne x} f(i-1,y)$，然后发现你每次 $g$ 是可以暴力地枚举 $f(i-1,*)$ 然后求出的，所以我们现在相当于是只需要处理 $g$ 到 $f$ 的同色段转移即可。而这显然是可以用单调队列实现的，每个颜色开个单调队列，只加入自己在权值前三小时的位置即可。

注意 deque 更新和查询的一些细节，比如要先全都查询完 $i$ 才能更新 $i+1$，不然容易出现问题。最终复杂度 $\Theta((N+M)\log M)$，离散化一下很容易做到与 $N$ 无关的复杂度。

代码比官解短了两倍。

::::info[code]
```cpp
#include <bits/stdc++.h>
#define rep(i, a, b) for (int i = (a), i##ABRACADABRA = (b); i <= i##ABRACADABRA; i++)
#define drep(i, a, b) for (int i = (a), i##ABRACADABRA = (b); i >= i##ABRACADABRA; i--)
using namespace std;
using ll = long long;

int n,m,k;
ll C[200010],val[200010],ans=1e18;
set<array<ll,2>>st;
vector<int>use[200010],A[200010];

struct mq{
  deque<array<ll,2>>qs;
  void ins(int i,ll x){
    while (qs.size()&&qs.back()[1]>=x)qs.pop_back();
    qs.push_back({i,x});
  }
  ll ask(int i){
    while (qs.size()&&qs.front()[0]<=i-k+1)qs.pop_front();
    if (!qs.size())return 1e18;
    return qs.front()[1];
  }
}Q[200010];

int main() {
  scanf("%d%d%d",&n,&m,&k);
  rep(i,1,m){
    int l,r;
    scanf("%d%d%lld",&l,&r,&C[i]);
    A[l].push_back(i);
    A[r+1].push_back(-i);
  }
  rep(i,1,n){
    for (auto j:A[i]){
      if (j<0)st.erase({C[-j],-j});
      else st.insert({C[j],j});
    }
    int cnt=0;
    for (auto [v,j]:st){
      if (++cnt>3)break;
      use[i].push_back(j);
    }
  }
  use[0]={0};
  Q[0].ins(0,0);
  rep(i,0,n-1){
    for (auto x:use[i])
      val[x]=Q[x].ask(i)+i*C[x];
    for (auto x:use[i]){
      for (auto y:use[i+1])if (x^y)
        Q[y].ins(i+1,val[x]-i*C[y]);
    }
  }
  for (auto x:use[n])ans=min(ans,Q[x].ask(n)+n*C[x]);
  printf("%lld\n",ans>1e16?-1:ans);
  return 0;
}
```
::::
