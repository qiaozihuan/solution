对于非强制在线加边删边，我们可以使用线段树分治维护。包括我们的对 $a_i$ 修改，也可以把 $a_i=y$ 的时间段丢到线段树上，接下来我们只考虑维护即可。

考虑使用可撤销并查集，对每个连通块 $S$ 维护多项式 $f(x)=\prod_{i\in S}(x+a_i)$，然后直接代入点值求解即可，这样的复杂度是 $O(q\log q\log n)$ 乘上多项式乘法的时间复杂度，很显然过不了。

考虑部分分，查询时 $x$ 是 $u$ 的倍数，即我们只需要保留多项式次数 $<v$ 的项即可。可以做到 $O(qv^2\log q\log n)$。

如果 $x$ 不是 $u$ 的倍数，不妨设 $x=ku+r$，则 $f(x)=\prod_{i\in S}(ku+r+a_i)$，而 $0\leq r<u$，则可以维护 $u$ 个多项式，第 $k$ 个多项式 $f_k(x)$ 维护 $\prod_{i\in S}(x+a_i+k)$ 的次数 $<v$ 的项。这样可以做到 $O(quv^2\log q\log n)$。

```cpp
#include<iostream>
#include<algorithm>
#include<numeric>
#include<vector>
#include<map>
const int sz=1e5+10;
int N,Q,U,V,mod=1,a[sz],op[sz],x[sz],y[sz],lst[sz];
struct poly{
  int f[4];
  poly(){std::fill(f,f+V,0);}
  poly(std::vector<int>a){
    a.resize(V);
    for(int i=0;i<V;i++)f[i]=a[i];
  }
  int &operator[](int x){return f[x];}
  int operator[](int x)const{return f[x];}
  int operator()(int x)const{
    int res=0;
    for(int i=V-1;i>=0;i--)res=(res*x+f[i])%mod;
    return res;
  }
  poly operator*(const poly &a)const{
    poly res;
    for(int i=0;i<V;i++)
      for(int j=0;i+j<V;j++)res[i+j]=(res[i+j]+f[i]*a[j])%mod;
    return res;
  }
  poly &operator*=(const poly &a){return *this=*this*a;}
  poly &operator+=(const poly &a){
    for(int i=0;i<V;i++)f[i]=(f[i]+a[i])%mod;
    return *this;
  }
  poly &operator-=(const poly &a){
    for(int i=0;i<V;i++)f[i]=(f[i]-a[i]+mod)%mod;
    return *this;
  }
};
std::vector<std::pair<int,int>>link[sz<<2],modify[sz<<2],qq[sz];
void add(int p,int ln,int rn,int l,int r,int op,int x,int y){
  if(ln>=l&&rn<=r){
    if(op==1)link[p].emplace_back(x,y);
    if(op==2)modify[p].emplace_back(x,y);
    return;
  }
  int mid=ln+rn>>1;
  if(l<=mid)add(p<<1,ln,mid,l,r,op,x,y);
  if(r>mid)add(p<<1|1,mid+1,rn,l,r,op,x,y);
}
poly res[10];
using reverseInfo=std::pair<std::vector<std::pair<int*,int>>,std::vector<std::pair<poly*,poly>>>;
struct UFS{
  int fa[sz],ssz[sz];
  poly val[sz][10];
  void clear(int n){
    std::iota(fa+1,fa+n+1,1);
    std::fill(ssz+1,ssz+n+1,1);
    for(int i=1;i<=n;i++)
      for(int j=0;j<U;j++)val[i][j]=poly(std::vector<int>({1})),res[j]+=val[i][j];
  }
  int find(int u){
    if(fa[u]==u)return u;
    return find(fa[u]);
  }
  void merge(int u,int v,reverseInfo &stor){
    int fu=find(u),fv=find(v);
    if(fu==fv)return;
    if(ssz[fu]>ssz[fv])std::swap(fu,fv);
    stor.first.emplace_back(fa+fu,fu);
    stor.first.emplace_back(ssz+fv,ssz[fv]);
    fa[fu]=fv,ssz[fv]+=ssz[fu];
    for(int i=0;i<U;i++){
      stor.second.emplace_back(res+i,res[i]);
      stor.second.emplace_back(val[fv]+i,val[fv][i]);
      res[i]-=val[fu][i],res[i]-=val[fv][i];
      val[fv][i]*=val[fu][i],res[i]+=val[fv][i];
    }
  }
  void modify(int u,int v,reverseInfo &stor){
    int fu=find(u);
    for(int i=0;i<U;i++){
      stor.second.emplace_back(res+i,res[i]);
      stor.second.emplace_back(val[fu]+i,val[fu][i]);
      res[i]-=val[fu][i];
      val[fu][i]*=poly(std::vector<int>({v+i,1}));
      res[i]+=val[fu][i];
    }
  }
}ufs;
void solve(int p,int ln,int rn){
  reverseInfo tmp;
  for(auto [u,val]:modify[p])ufs.modify(u,val,tmp);
  for(auto [u,v]:link[p])ufs.merge(u,v,tmp);
  std::reverse(tmp.first.begin(),tmp.first.end());
  std::reverse(tmp.second.begin(),tmp.second.end());
  if(ln==rn){
    if(op[ln]==4)std::cout<<res[x[ln]%U](x[ln]/U*U)<<"\n";
    for(auto [pos,val]:tmp.first)*pos=val;
    for(auto [pos,val]:tmp.second)*pos=val;
    return;
  }
  int mid=ln+rn>>1;
  solve(p<<1,ln,mid);
  solve(p<<1|1,mid+1,rn);
  for(auto [pos,val]:tmp.first)*pos=val;
  for(auto [pos,val]:tmp.second)*pos=val;
}
int main(){
  std::ios::sync_with_stdio(false);
  std::cin.tie(nullptr);
  std::cin>>N>>Q>>U>>V;
  for(int i=1;i<=V;i++)mod*=U;
  for(int i=1;i<=N;i++)std::cin>>a[i];
  for(int i=1;i<=Q;i++){
    std::cin>>op[i]>>x[i];
    if(op[i]!=4)std::cin>>y[i];
    if(op[i]<=2&&x[i]>y[i])std::swap(x[i],y[i]);
  } 
  std::map<std::pair<int,int>,int>t;
  std::fill(lst+1,lst+N+1,1);
  for(int i=1;i<=Q;i++){
    if(op[i]==1)t[std::make_pair(x[i],y[i])]=i;
    if(op[i]==2)add(1,1,Q,t[std::make_pair(x[i],y[i])],i,1,x[i],y[i]),t.erase(std::make_pair(x[i],y[i]));
    if(op[i]==3)add(1,1,Q,lst[x[i]],i,2,x[i],a[x[i]]),lst[x[i]]=i+1,a[x[i]]=y[i];
  }
  for(int i=1;i<=N;i++)if(lst[i]<=Q)add(1,1,Q,lst[i],Q,2,i,a[i]);
  for(auto [e,f]:t)add(1,1,Q,f,Q,1,e.first,e.second);
  ufs.clear(N);
  solve(1,1,Q);
  return 0;
}
```
