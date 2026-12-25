不需要画图的~~垃圾~~ $n\log^2 n$ 做法。

### 题意
给序列 $a$ ， $T$ 轮后 $a_i$ 的值为     $a_{max(1,i-T)\sim i}$ 中的最大值，多次询问 $T_i$ 轮后的区间和。  
### 解法  
考虑一个简单的暴力，求出每个点 $i$ 为最大值的区间 $[l_i,r_i]$ ，扫 $T$ ，钦定相同值右边的数更大，对于 $i+1 \le x \le r_i$ ，在 $x-i$ 轮时 将 $a_x$ 附为 $a_i$ ，线段树维护区间和，复杂度和 $O(\sum(r_i-i))$ 有关，一个递减序列就炸飞了。

有没有更优雅的暴力，有的兄弟有的。还是扫 $T$ ，考虑将一个点不断和前面取 $max$ 看成往前走，那一个单点的值就是走过的区间的 $max$ ，将贡献为最大值的点同样往前走，具体就是点 $i$ 可以走到 $l_i\le x \le i$ ，时间为 $i-x$ ，那一个点的值就是走到的点目前的值，求平移后的区间和，注意可能有点减到0，预处理后前缀和计算，复杂度与 $O(\sum(i-l_i))$ 有关。

根据结论 $O(\sum min(r_i-i,i-l_i))$ 是 $O(n\log n)$ 级别的，我们分讨哪边小跑哪边暴力，因为无论如何一个点的贡献不变，总复杂度 $O(n\log^2 n)$ 。

代码可能有些不同。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pii pair<int,int>
#define pb push_back 
#define mp make_pair
#define ls u<<1
#define rs u<<1|1
const int N=2e5+5;
int n,q,a[N],t[N],l[N],r[N],stk[N],st,L[N],R[N],ans[N],id[N],sm[N];
vector<pii>ad[N];
vector<int>qu[N];
struct Seg{
  int s[N<<2];
  void up(int u){ s[u]=s[ls]+s[rs]; return ; }
  void upd(int u,int l,int r,int p,int v){
    if(l==r){ s[u]=v; return ; }
    int mid=l+r>>1;
    if(p<=mid) upd(ls,l,mid,p,v);
    else upd(rs,mid+1,r,p,v);
    up(u);
    return ;
  }
  int qry(int u,int l,int r,int L,int R){
    if(l>=L && r<=R) return s[u];
    int mid=l+r>>1,s=0;
    if(mid>=L) s+=qry(ls,l,mid,L,R);
    if(mid+1<=R) s+=qry(rs,mid+1,r,L,R);
    return s;
  }
}T;
namespace solve1{//右边短 
  void main(){ 
    for(int i=n;i>=1;i--){//注意一定要倒着  
      if(R[i]-i<=i-L[i]){
        ad[1].pb(mp(i,a[i]));
        if(L[i]!=1) ad[i-L[i]+1].pb(mp(i,0));
        for(int j=i+1;j<=R[i];j++){
          ad[j-i].pb(mp(j,a[i]));
          if(L[i]!=1) ad[j-L[i]+1].pb(mp(j,0));
        }
      }
    }
    for(int i=1;i<=q;i++) qu[t[i]].pb(i);
    for(int i=1;i<=n;i++){
      for(auto [x,v]:ad[i]) T.upd(1,1,n,x,v);//,cout<<i<<" "<<x<<" "<<v<<'\n';
     for(auto p:qu[i]) ans[p]+=T.qry(1,1,n,l[p],r[p]);
    }
    return ;
  }
}
namespace solve2{//左边短 
  void main(){
    for(int i=1;i<=4*n;i++) T.s[i]=0;
    int mx=0,it=0;
    for(int i=1;i<=n;i++){ 
      if(R[i]-i>i-L[i]){
        // cout<<i<<" "<<L[i]<<" "<<R[i]<<'\n';
        if(a[i]>=mx) mx=a[i],it=i;
        ad[1].pb(mp(i,a[i]));
        if(R[i]!=n) ad[R[i]-i+1].pb(mp(i,0));
        for(int j=L[i];j<i;j++){
          ad[i-j].pb(mp(j,a[i]));//,cout<<i-j<<" "<<j<<" "<<a[i]<<'\n';
          if(R[i]!=n) ad[R[i]-j+1].pb(mp(j,0));
        }
      }
      sm[i]=sm[i-1];
      if(id[i]==it) sm[i]+=mx;
    }
    for(int i=1;i<=q;i++) qu[t[i]].pb(i);
    for(int i=1;i<=n;i++){
      for(auto [x,v]:ad[i]){
        T.upd(1,1,n,x,v);
      }
      for(auto p:qu[i]){
        if(i>=l[p]) ans[p]+=sm[min(i,r[p])]-sm[l[p]-1];
        if(i<r[p]) ans[p]+=T.qry(1,1,n,max(1ll,l[p]-i),r[p]-i);
      }
    }
    return ;
  }
}
signed main(){
  ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
  cin>>n>>q; 
  for(int i=1;i<=n;i++){
    cin>>a[i]; 
    while(st && a[stk[st]]<=a[i]) --st;
    L[i]=stk[st]+1;
    stk[++st]=i;id[i]=stk[1];
  }
  stk[0]=n+1;st=0;
  for(int i=n;i>=1;i--){
    while(st && a[stk[st]]<a[i]) --st;
    R[i]=stk[st]-1;
    stk[++st]=i;
  }
  for(int i=1;i<=q;i++) cin>>t[i]>>l[i]>>r[i];
  solve1::main();
  for(int i=1;i<=n;i++) ad[i].clear(),qu[i].clear();
  solve2::main();
  for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
  return 0;
}
```
