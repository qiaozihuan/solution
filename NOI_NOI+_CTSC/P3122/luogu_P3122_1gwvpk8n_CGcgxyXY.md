# [P3122 [USACO15FEB] Fencing the Herd G](https://www.luogu.com.cn/problem/P3122)
## Description
给定一个平面直角坐标系，初始有 $n$ 个点 $(x_i,y_i)$。  
$m$ 次操作，分为两种类型。  
第一种操作在平面内加入一个点 $(x,y)$。  
第二种操作询问是否所有的点都在给定直线 $Ax+By=C$ 同侧。
## Solution
关注询问。  
都在 $Ax+By=C$ 同侧，即 $\forall (x,y),Ax+By>C \lor \forall (x,y), Ax+By<C$($B>0$ 或 $ B=0 \land A>0$)。  

那么条件等价于 $\min_{(x,y)}Ax+By>C\lor\max_{(x,y)}Ax+By<C$。

于是只需要对于每一条直线，求出此时 $Ax+By$ 的最值。

在线可以使用一些数据结构，这里选择了离线 cdq 分治。

维护左区间点的上凸包和下凸包，在上凸包上查询最大值，下凸包上查询最小值。  
由于离线，可以直接使用单调队列维护凸包。  

通过归并排序可以保证有序。  
令点的横坐标和直线斜率有序，即可双指针 $O(len)$ 计算答案。  

注意处理凸包上点的横坐标相等的情况以及一些边界。  

cdq 分治内部线性，所以总时间复杂度 $O((n+q)\log(n+q))$，空间复杂度 $O(n+q)$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=1e5+5,M=2e5+5;
int n,Q;
struct op{
  int x,y;
  ll z;
  int id;
  bool operator <(const op &o) const {return !id^!o.id?id<o.id:id?1LL*x*o.y<1LL*o.x*y:x<o.x;}
}a[M],b[M];
int cnt,cq;
ll mx[N],mn[N];
int q[N],ql,qr;
void cdq(int l,int r){
  if(l>=r) return;
  int mid=(l+r)>>1;
  cdq(l,mid);
  cdq(mid+1,r);
  ql=1,qr=0;
  rep(i,l,mid) if(!a[i].id){
    while(ql<=qr&&a[i].x==a[q[qr]].x&&a[q[qr]].y<=a[i].y) --qr;
    if(ql<=qr&&a[i].x==a[q[qr]].x) continue;
    while(ql<qr&&1LL*(a[q[qr]].y-a[q[qr-1]].y)*(a[i].x-a[q[qr]].x)<=1LL*(a[i].y-a[q[qr]].y)*(a[q[qr]].x-a[q[qr-1]].x)) --qr;
    q[++qr]=i;
  }
  int j=1;
  rep(i,mid+1,r) if(a[i].id){
    while(j<qr&&1LL*(a[q[j+1]].y-a[q[j]].y)*a[i].y>-1LL*a[i].x*(a[q[j+1]].x-a[q[j]].x)) ++j;
    if(j<=qr) mx[a[i].id]=max(mx[a[i].id],1LL*a[i].x*a[q[j]].x+1LL*a[i].y*a[q[j]].y-a[i].z);
  }
  ql=1,qr=0;
  rep(i,l,mid) if(!a[i].id){
    while(ql<=qr&&a[i].x==a[q[qr]].x&&a[q[qr]].y>=a[i].y) --qr;
    if(ql<=qr&&a[i].x==a[q[qr]].x) continue;
    while(ql<qr&&1LL*(a[q[qr]].y-a[q[qr-1]].y)*(a[i].x-a[q[qr]].x)>=1LL*(a[i].y-a[q[qr]].y)*(a[q[qr]].x-a[q[qr-1]].x)) --qr;
    q[++qr]=i;
  }
  j=1;
  per(i,r,mid+1) if(a[i].id){
    while(j<qr&&1LL*(a[q[j+1]].y-a[q[j]].y)*a[i].y<1LL*-a[i].x*(a[q[j+1]].x-a[q[j]].x)) ++j;
    if(j<=qr) mn[a[i].id]=min(mn[a[i].id],1LL*a[i].x*a[q[j]].x+1LL*a[i].y*a[q[j]].y-a[i].z);
  }
  int p=j=l;
  rep(i,mid+1,r){
    while(j<=mid&&a[j]<a[i]) b[p++]=a[j++];
    b[p++]=a[i];
  }
  while(j<=mid) b[p++]=a[j++];
  rep(i,l,r) a[i]=b[i];
}
int main(){
  ios::sync_with_stdio(false);
  cin.tie(0),cout.tie(0);
  cin>>n>>Q;
  rep(i,1,n){
    int x,y;
    cin>>x>>y;
    a[++cnt]={x,y,0,0};
  }
  rep(i,1,Q){
    int typ,x,y;
    ll z;
    cin>>typ;
    if(typ==1) cin>>x>>y,a[++cnt]={x,y,0,0};
    else{
      cin>>x>>y>>z;
      if(y<0||!y&&x<0) x=-x,y=-y,z=-z;
      a[++cnt]={x,y,z,++cq};
      mx[cq]=-4e18,mn[cq]=4e18;
    }
  }
  cdq(1,cnt);
  rep(i,1,cq) cout<<(mx[i]<0||mn[i]>0?"YES":"NO")<<'\n';
  return 0;
}
```
跑得飞快，最大点不到 100 ms。  
加完快读最大点 75 ms，总时长 767 ms，目前的最优解 rk1。
