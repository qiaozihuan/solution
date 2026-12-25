介绍一种根号做法。

先考虑给定 $K$ 时如何检查一对路径是否合法。对于每个颜色 $c$，将其映射到一个 $[0,2^{64})$ 的随机权值，则一对路径合法的一个必要条件为：两条路径上颜色 $\le K$ 的结点权值之和相等。单次的错误率为 $2^{-64}$，可以忽略不计，进而可以选用它作为一种较为简洁的判定方式。路径权值和选用树上差分维护，这个问题相当于子树加（等同于在 dfs 序上区间加）、单点查。

考虑如何对于单个询问求解答案。一种思路是二分之后使用可持久化线段树进行检查，但是这里我们有另一种思路。发现这个问题中可以很简单地加入一种颜色的所有结点（每加入一个结点只用做一次子树加），~~联想到 CSP-S 2025 初赛的 `You have no eggs!`，~~ 考虑 BSGS 的思想：设定阈值 $B=\sqrt{n}$，按照颜色从小到大的顺序，每次一次性加入 $B$ 种新的颜色对应的结点，对于所有询问做一遍检查：若它的状态由合法变成不合法，那么说明它必然在这 $B$ 种颜色中的某一种里面出了问题；把这些询问单独提出来，先把刚刚加入的 $B$ 种颜色撤销掉，从头开始再加一遍，每加一种颜色就对这些询问全部做一遍检查，若由合法变为不合法，就求出了这个询问对应的确切答案。

直接用树状数组或者线段树去维护，时间复杂度是 $O(n\sqrt{n}\log n)$ 的。但是可以敏锐地观察到，子树加操作仅仅做了 $O(n)$ 次，于是差分之后（转换为单点加、前缀查）使用分块平衡，单次修改时间复杂度 $O(\sqrt{n})$，单次查询时间复杂度 $O(1)$，就可以将整个解法的时间复杂度降为 $O(n\sqrt{n})$。

放代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
typedef tuple<int,int,int,int> Q;
mt19937_64 rng(time(0));
class sqrt_decomposition{
  private:
    int n,B,l;
    vector<ull> s1,s2;
  public:
    sqrt_decomposition(int n,int B)
      :n(n),B(B),l(n/B+!!(n%B)),s1(n),s2(l){}
    void add(int p,ull d){
      int id=p/B;
      for(int i=p;i<min((id+1)*B,n);i++)
        s1[i]+=d;
      for(int i=id+1;i<l;i++)
        s2[i]+=d;
    }
    ull pre_sum(int p){return s1[p]+s2[p/B];}
}; // 分块维护单点加、区间查
class tree{
  private:
    int n;
    vector<int> f,d,e,l;
    vector<vector<int> > s;
    sqrt_decomposition ds;
    int cs(int x,int y){return d[x]<d[y]?x:y;}
  public:
    tree(vector<vector<int> > g,int B)
      :n(g.size()),f(n),d(n),e(n,1),l(n),ds(n,B){
      int o=0;
      auto dfs=[&](auto &&self,int u)->void{
        l[u]=o++;
        for(int i:g[u])
          if(i!=f[u]){
            f[i]=u,d[i]=d[u]+1;
            self(self,i),e[u]+=e[i];
          }
      };
      f[0]=-1,dfs(dfs,0);
      int k=__lg(n);
      s.resize(k+1,vector<int>(n));
      for(int i=1;i<n;i++)
        s[0][l[i]]=f[i];
      for(int i=1;i<=k;i++)
        for(int j=0;j+(1<<i)<=n;j++)
          s[i][j]=cs(s[i-1][j],s[i-1][j+(1<<i-1)]);
    }
    int lca(int u,int v){
      if(u==v)return u;
      if((u=l[u])>(v=l[v]))swap(u,v);
      int k=__lg(v-u++);
      return cs(s[k][u],s[k][v-(1<<k)+1]);
    } // O(1) 求最近公共祖先
    void add(int u,ull d){
      ds.add(l[u],d);
      if(l[u]+e[u]<n)ds.add(l[u]+e[u],-d);
    } // 子树加
    ull path_sum(int u,int v){
      auto q=[&](int u){return ds.pre_sum(l[u]);};
      int a=lca(u,v);
      return q(u)+q(v)-q(a)-(a?q(f[a]):0);
    } // 树上差分进行路径查
};
int main(){
  ios::sync_with_stdio(false);
  cin.tie(0); cout.tie(0);
  int n,B; cin>>n,B=sqrt(n);
  vector<vector<int> > g(n);
  for(int i=1;i<n;i++){
    int u,v; cin>>u>>v;
    g[--u].emplace_back(--v);
    g[v].emplace_back(u);
  }
  vector<int> c(n);
  for(auto &i:c)cin>>i,i--;
  vector<vector<int> > v(n);
  for(int i=0;i<n;i++)
    v[c[i]].emplace_back(i);
  vector<ull> w(n);
  for(auto &x:w)x=rng(); // 随机权值
  int m; cin>>m;
  vector<Q> q(m);
  for(auto &[u1,v1,u2,v2]:q)
    cin>>u1>>v1>>u2>>v2,u1--,v1--,u2--,v2--;
  vector<int> r(m,n);
  tree t(g,B);
  auto check=[&](const Q &e){
    auto [u1,v1,u2,v2]=e;
    return t.path_sum(u1,v1)==t.path_sum(u2,v2);
  }; // 检查一对路径是否合法
  for(int i=0;i<n;i+=B){
    for(int j=i;j<min(i+B,n);j++)
      for(int u:v[j])t.add(u,w[j]);
    vector<int> qs;
    for(int j=0;j<m;j++)
      if(r[j]==n&&!check(q[j]))qs.emplace_back(j);
    for(int j=i;j<min(i+B,n);j++)
      for(int u:v[j])t.add(u,-w[j]);
    for(int j=i;j<min(i+B,n);j++){
      for(int u:v[j])t.add(u,w[j]);
      for(int p:qs)if(r[p]==n&&!check(q[p]))r[p]=j;
    }
  } // BSGS 过程
  for(int i:r)cout<<i<<'\n';
  return 0;
}
```
