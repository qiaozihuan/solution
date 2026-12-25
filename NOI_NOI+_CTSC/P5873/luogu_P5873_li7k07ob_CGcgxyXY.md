# [P5873 [SEERC 2018] Points and Rectangles](https://www.luogu.com.cn/problem/P5873)
## Description
维护一个平面直角坐标系，有 $n$ 次操作。  
每次操作加入一个矩形或者一个点。  
每次操作后，求出使得点在矩形边上或矩形内的点-矩形对数。
## Solution
每次重新计算显然是复杂的，所以只考虑增加量。  
如果添加了一个矩形，答案增加此时矩形内的点数；如果添加了一个点，答案增加此时包含该点的矩形个数。

在线不好处理，考虑 cdq 分治转离线。  
cdq 里面跑两次二维数点就做完了。

注意二维数点的操作处理顺序和离散化。

时间复杂度 $O(n\log^2n)$，空间复杂度 $O(n)$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=1e5+5,M=2e5+5;
int n;
int typ[N],xl[N],xr[N],yl[N],yr[N],ans[N];
struct op{
  int xl,xr,y,typ,id;
  bool operator < (const op &x) const{return y==x.y?typ<x.typ:y<x.y;}
}a[M];
int val[M],tot;
#define ins(x) val[++tot]=x
#define dc(x) x=lower_bound(val+1,val+tot+1,x)-val
int t[M];
void add(int p,int x){while(p<=tot) t[p]+=x,p+=p&-p;}
int sum(int p){int res=0;while(p) res+=t[p],p&=p-1;return res;}
void cdq(int l,int r){
  if(l>=r) return;
  int mid=(l+r)>>1;
  cdq(l,mid);
  cdq(mid+1,r);
  int cnt=0;
  rep(i,l,mid) if(typ[i]==1) a[++cnt]={xl[i],xl[i],yl[i],0,0};
  rep(i,mid+1,r) if(typ[i]==2) a[++cnt]={xl[i],xr[i],yr[i],1,i},a[++cnt]={xl[i],xr[i],yl[i],-1,i};
  sort(a+1,a+cnt+1);
  rep(i,1,cnt){
    if(a[i].id) ans[a[i].id]+=(sum(a[i].xr)-sum(a[i].xl-1))*a[i].typ;
    else add(a[i].xl,1);
  }
  rep(i,1,cnt) if(!a[i].id) add(a[i].xl,-1);
  cnt=0;
  rep(i,l,mid) if(typ[i]==2) a[++cnt]={xl[i],xr[i],yl[i],1,0},a[++cnt]={xl[i],xr[i],yr[i]+1,-1,0};
  rep(i,mid+1,r) if(typ[i]==1) a[++cnt]={xl[i],xl[i],yl[i],114514,i};
  sort(a+1,a+cnt+1);
  rep(i,1,cnt){
    if(a[i].id) ans[a[i].id]+=sum(a[i].xl);
    else add(a[i].xl,a[i].typ),add(a[i].xr+1,-a[i].typ);
  }
  rep(i,1,cnt) if(!a[i].id) add(a[i].xl,-a[i].typ),add(a[i].xr+1,a[i].typ);
}
int main(){
  ios::sync_with_stdio(false);
  cin.tie(0),cout.tie(0);
  cin>>n;
  rep(i,1,n){
    cin>>typ[i]>>xl[i]>>yl[i],ins(xl[i]);
    if(typ[i]==2) cin>>xr[i]>>yr[i],ins(xr[i]);
  }
  sort(val+1,val+tot+1);
  tot=unique(val+1,val+tot+1)-(val+1);
  rep(i,1,n){
    dc(xl[i]);
    if(typ[i]==2) dc(xr[i]);
  }
  cdq(1,n);
  ll res=0;
  rep(i,1,n) cout<<(res+=ans[i])<<'\n';
  return 0;
}
```
