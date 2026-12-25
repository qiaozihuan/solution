考虑 subtask 9 怎么做。

将大平面分为一些边长为 $r/2$ 的矩形。则矩形内任意两点均相互可达（最大距离为 $r/\sqrt{2}$），由于两点间距离 $\geq r/2$，每个块内最多两个点。而对于一个块内的点，只有以其为中心的 $5\times 5$ 个块内的点可能与其连边，枚举并使用拓展域并查集维护即可。

现在没有了两点间距离 $\geq r/2$ 的限制，而注意力发现 $\geq 3$ 的块内已经存在奇环，而两个 $\geq 3$ 的块之间的边是无用的。所以我们只需要对于每个点去判断以其所属块为中心的 $5\times 5$ 的块中 $\leq 2$ 的块并使用拓展域并查集维护即可。

```cpp
#include<iostream>
#include<algorithm>
#include<numeric>
#include<map>
const int sz=1e5+10;
int x[sz],y[sz];
std::map<std::pair<int,int>,std::basic_string<int>>point;
struct UFS{
  int fa[sz<<1],ssz[sz<<1];
  void clear(int n){
    std::iota(fa+1,fa+n+1,1);
    std::fill(ssz+1,ssz+n+1,1);
  }
  int find(int u){
    if(fa[u]==u)return u;
    return fa[u]=find(fa[u]);
  }
  void merge(int u,int v){
    int fu=find(u),fv=find(v);
    if(fu==fv)return;
    if(ssz[fu]>ssz[fv])std::swap(fu,fv);
    fa[fu]=fv,ssz[fv]+=ssz[fu];
  }
}ufs;
long long dis(int a,int b){
  return 1ll*(x[a]-x[b])*(x[a]-x[b])+1ll*(y[a]-y[b])*(y[a]-y[b]);
}
int main(){
  std::ios::sync_with_stdio(false);
  std::cin.tie(nullptr);
  int n,r,len;
  std::cin>>n>>r,len=r+1>>1;
  for(int i=1;i<=n;i++)
    std::cin>>x[i]>>y[i],point[std::make_pair(x[i]/len,y[i]/len)]+=i;
  ufs.clear(n*2);
  for(auto &[p,vec]:point){
    if(vec.size()>=3)for(int p:vec)ufs.merge(p,p+n),ufs.merge(p,vec[0]);
    else for(int p:vec)for(int q:vec)if(p!=q)ufs.merge(p,q+n),ufs.merge(q,p+n);
    auto [x,y]=p;
    for(int dx:{-2,-1,0,1,2}){
      for(int dy:{-2,-1,0,1,2}){
        if(dx==0&&dy==0)continue;
        if(point.find(std::make_pair(x+dx,y+dy))==point.end())continue;
        if(point[std::make_pair(x+dx,y+dy)].size()>=3)continue;
        for(int u:point[std::make_pair(x+dx,y+dy)])
          for(int v:vec)if(dis(u,v)<=1ll*r*r)ufs.merge(u,v+n),ufs.merge(v,u+n);
      }
    }
  }
  for(int i=1;i<=n;i++)std::cout<<(ufs.find(i)==ufs.find(i+n));
  std::cout<<"\n";
  return 0;
}
```
