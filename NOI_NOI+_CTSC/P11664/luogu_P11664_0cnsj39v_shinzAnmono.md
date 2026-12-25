显然，给出的有向图是个 DAG，如果每个非 $1$ 点都有入度，那么说明这个是一个合法状态。从而显然发现，如果 $[L,R]$ 是满足条件的区间那么 $[L,R+1]$ 也是满足条件的区间。双指针维护 $r_{L}$ 表示对于 $l$ 的第一个满足条件的右端点，不存在则为 $+\infty$。

然后考虑拓展长度 $\leq X$ 的限制，设左端点向左拓展 $p$ 个颜色，则要查询是否存在 $p$ 满足 $\max(0,L-(L-p))+\max(0,r_{L-p}-R)\leq X$，发现 $p\in[0,X]$ 的时候这个式子才成立，此时式子可以拆为 $L-(L-p)+r_{L-p}-R\leq X$，即 $r_{L-p}-(L-p)\leq R-L+X$，维护 $f_i-i$ 的 RMQ 即可。



```cpp
#include<iostream>
#include<algorithm>
using ll=long long;
const int sz=3e5+10;
const int lgsz=std::__lg(sz)+1;
int rs[sz],A[sz],B[sz],C[sz],cnt[sz];
ll f[lgsz][sz],c[sz];
std::basic_string<int>tt[sz];
ll qmin(int l,int r){
  if(l>r)return 0x7fffffffffffffff;
  int lg=std::__lg(r-l+1);
  return std::min(f[lg][l],f[lg][r-(1<<lg)+1]);
}
int main(){
  std::ios::sync_with_stdio(false);
  std::cin.tie(nullptr);
  int n,m,V,q;
  std::cin>>n>>m>>V;
  for(int i=1;i<=m;i++)std::cin>>A[i]>>B[i]>>C[i],c[i]=C[i];
  std::sort(c+1,c+m+1);
  V=std::unique(c+1,c+m+1)-c-1;
  for(int i=1;i<=m;i++)
    C[i]=std::lower_bound(c+1,c+V+1,C[i])-c,tt[C[i]]+=i;
  int N=0;
  for(int l=1,r=0;l<=V;l++){
    while(r<=V&&N!=n-1){
      r++;
      for(int id:tt[r])N-=cnt[B[id]]!=0,cnt[B[id]]++,N+=cnt[B[id]]!=0;
    }
    rs[l]=r;
    for(int id:tt[l])N-=cnt[B[id]]!=0,cnt[B[id]]--,N+=cnt[B[id]]!=0;
  }
  rs[V+1]=V+1,c[V+1]=0x7fffffffffffffff;
  for(int i=1;i<=V;i++)f[0][i]=c[rs[i]]-c[i];
  for(int i=1;i<=std::__lg(V);i++)
    for(int j=1;j+(1<<i)-1<=V;j++)f[i][j]=std::min(f[i-1][j],f[i-1][j+(1<<i-1)]);
  std::cin>>q;
  while(q--){
    ll L,R,X;
    std::cin>>L>>R>>X;
    int l=std::lower_bound(c+1,c+V+1,L-X)-c,r=std::lower_bound(c+1,c+V+1,L)-c;
    std::cout<<(std::min(qmin(l,r-1),c[rs[r]]-L)<=R-L+X?"Yes\n":"No\n");
  }
  return 0;
}
```
