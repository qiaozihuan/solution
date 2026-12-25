## 碎碎念

本题的单调栈做法非常的精妙，但是这种东西你一般是无法稳定想出的——如果注意到了就秒，没注意到就坐牢了。所以我这里带来一种思考更加自然的方法，我称之为结构化与反结构化的思维。

## 结构化

这种式子题一般可以从多个方面进行入手，那么我们可以来分拆一下题目中的式子，尝试理解它怎么算，把它框成一个我们已知的结构。

**首先先来看 $S_x$。** 考虑用单调栈得到每个点右边的第一个值大于它的位置 $R_i$，不存在则为 $n+1$。那么我们对于 $1\le i\le n$ 连边 $(i,R_i)$，不难发现形成了一棵树，且 $S_x$ 是树上点 $x$ 的祖先集合（包括自己）。

**然后就能顺便得出 $|S_x\cup S_y|$ 了。** 一般来说交的性质比并好得多，比如路径交是路径，凸多边形交是凸多边形等等。那么我们就尝试把这个并化成交，它等于 $|S_x|+|S_y|-|S_x\cap S_y|$。那么结合上面的性质和 LCA 的性质，不难发现它等于 $dep(x)+dep(y)-dep(lca(x,y))$。

前两项都是好求的，但是对于多个区间求 $\sum_{l\le x\le y\le r}dep(lca(x,y))$ 是较为困难的，也许只能使用莫队做到 $\Theta(n\sqrt n\,\text{poly}(\log n))$ 之类的。然而，如果所有区间都有端点是 $1$ 或 $n$ 的话，那么我们还是能够离线扫一遍求出来的。那么我们考虑思考题目这一坨式子是不是暗藏玄机，能不能定出一个端点。可以画出一个图。

![](https://cdn.luogu.com.cn/upload/image_hosting/7bgxqy2z.png)

不难发现在上面我们把重要的上三角划分成了 $\texttt{1,2,3,4,+,-}$ 六个区域。根据刚刚的理论，我们能够求出来 $\texttt{1,2,+}$ 的和 $A=\sum_{1\le x\le y\le r}dep(lca(x,y))$ 与 $\texttt{3,4,+}$ 的和 $B=\sum_{l\le x\le y\le n}dep(lca(x,y))$ 与整体的和 $C$，那么考虑计算 $A+B-C$ 就是答案了（即加号区域减掉减号区域）。因此我们如果预处理两边的答案的话可以做到 $\Theta(n\,\text{poly}(\log n))$。

## 反结构化

发现单论 $\sum_{1\le x\le y\le t}dep(lca(x,y))$ 本身无法优化了。所以我们考虑回到我们结构化之前的位置，来看一眼我们丢掉了什么信息。

- **引理：** 这棵树的 dfs 序和节点编号之间满足 $dfn(x)+x=n+2,\forall 1\le x\le n$。
- 证明：考虑从 $n+1$ 到 $1$ 枚举所有节点。不难发现你每到一个点，你的父亲节点一定已经访问过，且由兄弟结点的性质，编号比你大的兄弟节点值比你小，因此字数内一定不含有编号小于你的点。以此类推可以知道这确实形成了一个 dfs 序。

好的，我们已经完成了反结构化。现在我们相当于是要对一段 dfs 序是前缀或者后缀的子树进行求解。发现前缀（代码中的 `ans2[]`）是容易处理的：我们只需算出到每个点时候的贡献，最后再来求和即可。那么考虑 dfs 的时候动态地计算贡献，一个点的贡献就是它所有祖先现在已经 dfs 完毕的儿子的大小总和乘上其深度，也即我们每次 dfs 完一条 $(u,v)$ 边只需让这个点 $u$ 给下一个儿子 $v'$ 的贡献加上 $sz(v)\times dep(u)$ 即可。注意在 dfs 到一个点的时候先加入自己贡献并统计其答案。

不难发现后缀（`ans1[]`）和前缀是几乎一样的，只是要倒着枚举儿子，并且后加入自己这个点的贡献，因为一个子树内根是 dfs 序最小的。这样子总复杂度由于每个点只会被 dfs 到两遍，所以是严格线性的。

实现详情见 80pts 代码。

::::warning[code 80pts]
```cpp
// Author: Q. Martin
#include <bits/stdc++.h>
#define rep(i, a, b) for (int i = (a), i##ABRACADABRA = (b); i <= i##ABRACADABRA; i++)
#define drep(i, a, b) for (int i = (a), i##ABRACADABRA = (b); i >= i##ABRACADABRA; i--)
using namespace std;
using ll = long long;
constexpr int mod=998244353,N=1e7+10;
void red(int&x){x=x>=mod?x-mod:x;}
void red2(int&x){x=x<0?x+mod:x;}

int n,a[N],q,ans1[N],ans2[N],dep[N],sz[N];
vector<int>G[N]; // G is sorted from n to 1

void dfs(int u){
  sz[u]=1;
  for (auto v:G[u]){
    dep[v]=dep[u]+1;
    dfs(v);
    sz[u]+=sz[v];
  }
}
void dfs1(int u,int ad){
  for (auto it=G[u].rbegin();it!=G[u].rend();++it){
    int v=*it;
    dfs1(v,ad);
    red(ad+=1ll*sz[v]*dep[u]%mod);
  }
  red(ad+=dep[u]);
  ans1[u]=ad;
}
void dfs2(int u,int ad){
  red(ad+=dep[u]);
  ans2[u]=ad;
  for (auto v:G[u]){
    dfs2(v,ad);
    red(ad+=1ll*sz[v]*dep[u]%mod);
  }
}

struct GenHelper{
  int ans,cnt,X;
  GenHelper(){
    int c;
    scanf("%d%d%d",&n,&X,&c);
    iota(a+1,a+n+1,1);
    rep(i,1,c){
      int u=(1ll*X*(X^i))%n+1;
      int v=(X^(1ll*i*i))%n+1;
      swap(a[u],a[v]);
    }
    cnt=ans=0;
    scanf("%d",&q);
  }
  array<int,2>ask(){
    ++cnt;
    int l=min<ll>((1ll*X*cnt+(X^(1ll*X*cnt)))%n,(X-cnt+(X^(X+cnt)))%n)+1;
    int r=max<ll>((1ll*X*cnt+(X^(1ll*X*cnt)))%n,(X-cnt+(X^(X+cnt)))%n)+1;
    // printf("==> %d %d\n",l,r);
    return{l,r};
  }
  void answer(int x){
    // printf("<== %d\n",x);
    ans^=x;
  }
  ~GenHelper(){
    printf("%d\n",ans);
  }
}$;

int main() {
  // rep(i,1,n)printf("%d%c",a[i]," \n"[i==n]);
  stack<int>stk;
  stk.push(n+1);
  a[n+1]=n+1;
  drep(i,n,1){
    while (a[stk.top()]<a[i])stk.pop();
    G[stk.top()].push_back(i),stk.push(i);
  }
  dfs(n+1),dfs1(n+1,0),dfs2(n+1,0);
  rep(i,1,n)red(ans1[i]+=ans1[i-1]);
  drep(i,n,1)red(ans2[i]+=ans2[i+1]);
  // rep(i,1,n)printf("%d%c",ans1[i]," \n"[i==n]);
  // rep(i,1,n)printf("%d%c",ans2[i]," \n"[i==n]);
  int sm=0;
  rep(i,1,n)red(sm+=dep[i]),red2(ans1[i]=1ll*(i+1)*sm%mod-ans1[i]);
  rep(i,1,n)red2(ans2[i]=1ll*(n-i+2)*sm%mod-ans2[i]),red2(sm-=dep[i]);
  // rep(i,1,n)printf("%d%c",ans1[i]," \n"[i==n]);
  // rep(i,1,n)printf("%d%c",ans2[i]," \n"[i==n]);
  while (q--){
    auto [l,r]=$.ask();
    int x=ans1[r]+ans2[l]-ans1[n];
    red(x),red2(x);
    $.answer(x);
  }
  return 0;
}
```
::::

恭喜，我们被卡空间了。注意到我们可以把 dfs 变成在 dfs 序上递推，处理一下各种细节即可通过。

::::success[code AC]
```cpp
// Author: Q. Martin
#include <bits/stdc++.h>
#define rep(i, a, b) for (int i = (a), i##ABRACADABRA = (b); i <= i##ABRACADABRA; i++)
#define drep(i, a, b) for (int i = (a), i##ABRACADABRA = (b); i >= i##ABRACADABRA; i--)
using namespace std;
using ll = long long;
constexpr int mod=998244353,N=1e7+10;
void red(int&x){x=x>=mod?x-mod:x;}
void red2(int&x){x=x<0?x+mod:x;}

int n,a[N],q,ans1[N],ans2[N],dep[N],sz[N],fa[N],ad[N];
// edge is sorted from n to 1

void init(){
  drep(i,n,1)dep[i]=dep[fa[i]]+1;
  rep(i,1,n)sz[fa[i]]+=++sz[i];
}
void s1(){
  drep(i,n+1,1){
    red2(ad[fa[i]]-=1ll*sz[i]*dep[fa[i]]%mod);
    ad[i]=ad[fa[i]];
    red(ad[i]+=1ll*(sz[i]-1)*dep[i]%mod);
    red(ans1[i]=ad[i]+dep[i]);
  }
}
void s2(){
  drep(i,n+1,1){
    ad[i]=ad[fa[i]];
    red(ad[i]+=dep[i]);
    ans2[i]=ad[i];
    red(ad[fa[i]]+=1ll*sz[i]*dep[fa[i]]%mod);
  }
}

struct GenHelper{
  int ans,cnt,X;
  GenHelper(){
    int c;
    scanf("%d%d%d",&n,&X,&c);
    iota(a+1,a+n+1,1);
    rep(i,1,c){
      int u=(1ll*X*(X^i))%n+1;
      int v=(X^(1ll*i*i))%n+1;
      swap(a[u],a[v]);
    }
    cnt=ans=0;
    scanf("%d",&q);
  }
  array<int,2>ask(){
    ++cnt;
    int l=min<ll>((1ll*X*cnt+(X^(1ll*X*cnt)))%n,(X-cnt+(X^(X+cnt)))%n)+1;
    int r=max<ll>((1ll*X*cnt+(X^(1ll*X*cnt)))%n,(X-cnt+(X^(X+cnt)))%n)+1;
    // printf("==> %d %d\n",l,r);
    return{l,r};
  }
  void answer(int x){
    // printf("<== %d\n",x);
    ans^=x;
  }
  ~GenHelper(){
    printf("%d\n",ans);
  }
}$;

int main() {
  // rep(i,1,n)printf("%d%c",a[i]," \n"[i==n]);
  stack<int>stk;
  stk.push(n+1);
  a[n+1]=n+1;
  drep(i,n,1){
    while (a[stk.top()]<a[i])stk.pop();
    fa[i]=stk.top();
    stk.push(i);
  }
  init(),s1(),s2();
  rep(i,1,n)red(ans1[i]+=ans1[i-1]);
  drep(i,n,1)red(ans2[i]+=ans2[i+1]);
  // rep(i,1,n)printf("%d%c",ans1[i]," \n"[i==n]);
  // rep(i,1,n)printf("%d%c",ans2[i]," \n"[i==n]);
  int sm=0;
  rep(i,1,n)red(sm+=dep[i]),red2(ans1[i]=1ll*(i+1)*sm%mod-ans1[i]);
  rep(i,1,n)red2(ans2[i]=1ll*(n-i+2)*sm%mod-ans2[i]),red2(sm-=dep[i]);
  // rep(i,1,n)printf("%d%c",ans1[i]," \n"[i==n]);
  // rep(i,1,n)printf("%d%c",ans2[i]," \n"[i==n]);
  while (q--){
    auto [l,r]=$.ask();
    int x=ans1[r]+ans2[l]-ans1[n];
    red(x),red2(x);
    $.answer(x);
  }
  return 0;
}
```
::::

---

总结：本题主要是先结构化以切入，再反结构化以收集信息，最后做到了完美的解法。
