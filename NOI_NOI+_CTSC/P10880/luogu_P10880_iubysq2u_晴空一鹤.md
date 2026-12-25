写篇题解纪念第一次场切 Div.2 T4。

每个值域显然越大越好，所以我们最后的所有值域一定可以完整覆盖 $[1,n]$。

所以我们要把值域从 $1$ 到 $n$ 拉成序列，第 $i$ 位记录值 $i$ 在原数组中的位置。问题变成每个位置可以给所有包含他的 $[l,r]$ 加 $1$，找若干个断点，求每一段内最大区间权值的乘积的最大值。

看起来非常不可做，这时我们就要去找性质了。

首先发现求的是最大值对一个数取模，这仿佛给我们 dp 添加了难度，因为这要求我们维护每一个质因子的次数。

但是我们惊奇的发现，只有 $2$ 和 $3$ 可能是答案的质因子。如果出现大于 $3$ 的质因子，考虑得到该质因子的区间，我们一定能把其切成若干个 $2$ 和 $3$，而且切了不会更劣。

进一步，任何大于 $2$ 和 $3$ 的都能这么切，因此每一段的最大区间权值要么是 $2$，要么是 $3$。

初步思路诞生：对每一个位置，维护向前最少多少个可以使最大区间权值达到 $2$ 和 $3$，dp 转移只有可能从这两个地方过来。

dp 是容易 $O(n)$ 做的，前面暴力模拟配合双指针可以做到 $n^2$，显然不够。

发现若存在某 $[l,r]$ 包含 $[l',r']$，$[l',r']$ 显然无用。删掉这些区间，剩下的按左端点排序，此时右端点也会严格递增。

根据经典结论，每个点影响的区间是连续的一段。我们现在需要的操作是区间加与全局 $\max$，写棵线段树即可。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ls (x<<1)
#define rs ((x<<1)+1)
#define mid ((l+r)/2)
#define midd ((tr[x].l+tr[x].r)/2)
int n,m,a[300005],p[300005],nr,cnt,l[300005],r[300005],dd[300005],pp[300005],tz1[300005],tz2[300005];
long long ans=1;
const long long mod=998244353;
double x=log2(3),dp[300005];
struct no{
  int l,r;
  friend bool operator<(no a,no b){return (a.l==b.l)?a.r>b.r:a.l<b.l;}
}t[300005];
struct nod{
   int l,r,ma,laz;
}tr[1200005];
void inline build(int x,int l,int r){
    tr[x].l=l,tr[x].r=r;tr[x].ma=tr[x].laz=0;
    if(l==r)return ;
    build(ls,l,mid);
    build(rs,mid+1,r);
}
void inline push_down(int x){
  if(tr[x].laz==0)return ;
  tr[ls].laz+=tr[x].laz;
  tr[rs].laz+=tr[x].laz;
  tr[ls].ma+=tr[x].laz;
  tr[rs].ma+=tr[x].laz;
  tr[x].laz=0;
}
void inline add(int x,int l,int r,int z){
     if(tr[x].l>=l&&tr[x].r<=r){
     tr[x].laz+=z;
     tr[x].ma+=z;
     return ;
     }
     push_down(x);
     if(l<=midd)add(ls,l,r,z);
     if(r>midd)add(rs,l,r,z);
     tr[x].ma=max(tr[ls].ma,tr[rs].ma);
}
int main(){
  cin>>n>>m;
  for(int i=1;i<=n;i++)cin>>a[i];
  for(int i=1;i<=m;i++)cin>>t[i].l>>t[i].r;
  sort(t+1,t+m+1);
  for(int i=1;i<=m;i++){if(t[i].r>nr){cnt++;l[cnt]=t[i].l,r[cnt]=t[i].r;nr=t[i].r;}}
  for(int i=1;i<=n;i++)p[a[i]]=i;
  for(int i=1;i<=n;i++)a[i]=p[i];
  build(1,1,n);
  
  
  for(int i=n,j=n;i>=1;i--){
  while(tr[1].ma<2&&j>=0)
  {
  int rr=upper_bound(l+1,l+cnt+1,a[j])-l-1;
  int ll=lower_bound(r+1,r+cnt+1,a[j])-r;
  j--;
  if(ll>rr||ll==cnt+1||rr==cnt+1)continue;
  add(1,ll,rr,1);
  }
  tz1[i]=j;//cong j zhuan yi
  int rr=upper_bound(l+1,l+cnt+1,a[i])-l-1;
  int ll=lower_bound(r+1,r+cnt+1,a[i])-r;
  if(ll>rr||ll==cnt+1||rr==cnt+1)continue;
  add(1,ll,rr,-1);
  }
  build(1,1,n);
  
  
  for(int i=n,j=n;i>=1;i--){
  while(tr[1].ma<3&&j>=0)
  {
  int rr=upper_bound(l+1,l+cnt+1,a[j])-l-1;
  int ll=lower_bound(r+1,r+cnt+1,a[j])-r;
  j--;
  if(ll>rr||ll==cnt+1||rr==cnt+1)continue;
  add(1,ll,rr,1);
  }
  tz2[i]=j;//cong j zhuanyi
  int rr=upper_bound(l+1,l+cnt+1,a[i])-l-1;
  int ll=lower_bound(r+1,r+cnt+1,a[i])-r;
  if(ll>rr||ll==cnt+1||rr==cnt+1)continue;
  add(1,ll,rr,-1);
  }
  
  for(int i=1;i<=n;i++){
  if(tz1[i]==-1&&tz2[i]==-1)continue;
  if(tz1[i]==-1||(tz2[i]!=-1&&dp[tz2[i]]+x>dp[tz1[i]]+1)){dp[i]=dp[tz2[i]]+x;dd[i]=dd[tz2[i]],pp[i]=pp[tz2[i]]+1;}
  else{dp[i]=dp[tz1[i]]+1;dd[i]=dd[tz1[i]]+1,pp[i]=pp[tz1[i]];}
  }
  for(int i=1;i<=dd[n];i++)ans=(ans*(long long)2)%mod;
  for(int i=1;i<=pp[n];i++)ans=(ans*(long long)3)%mod;
  cout<<ans<<"\n";
}
```

~~我不会告诉你我把 lower_bound 记成了小于等于的最后一个数然后调了不知道多久。~~
