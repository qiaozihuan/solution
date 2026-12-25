# [P9068 [Ynoi Easy Round 2022] 超人机械 TEST_95](https://www.luogu.com.cn/problem/P9068)
## Description
给定长度为 $n$ 的序列 $a_1,a_2,\dots,a_n$。

$(i,j)$ 是一对逆序对，当且仅当 $i<j \land a_i>a_j$。  
定义两个逆序对 $(i,j),(p,q)$ 是不同的，当且仅当 $a_i \ne a_p \lor a_j \ne a_q$。

有 $q$ 次单点修改，你需要求出初始时和每次修改后序列中不同的逆序对数量。
## Solution
首先考虑计算初始的答案，对于修改再计算变化量。

由于需要去重，考虑对于每个值计算逆序对。

对于两个值 $x<y$，如果存在一对 $i,j$，使得 $a_i=x \land a_j=y \land i>j$，那么 $(x,y)$ 对答案有 $1$ 的贡献。

由于 $i>j$ 是独立的，可以只考虑最值。  
记 $fi_x$ 为 $\min_{a_i=x}i$，$la_x=\max_{a_i=x}i$。  
那么 $(x,y)$ 对答案有 $1$ 的贡献当且仅当 $la_x>fi_y$。

答案就是 $\sum_{x,y \in [1,n]}[x<y][la_x>fi_y]$，是一个动态二维偏序的形式。

对于修改只要将答案减去原来的 $a_x$ 的贡献，然后更新 $fi_{a_x},la_{a_x},fi_y,la_y$，加上 $y$ 的贡献即可。

$fi$ 和 $la$ 的维护显然可以对于每一个值开一个 `set` 然后维护两个值的修改，具体细节可以看代码。

对于动态二维偏序，由于卡空间，建议使用 cdq 分治。

时间复杂度 $O((n+q)\log (n+q)\log n)$，空间复杂度 $O(n+q)$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=1e5+5,M=9e5+5;
int n,q;
int A[N];
set <int> s[N];
int fi[N],la[N];
void upd(int x){
  if(s[x].empty()) fi[x]=n+1,la[x]=0;
  else fi[x]=*s[x].begin(),la[x]=*--s[x].end();
}
struct op{
  int val,pos,typ,id;
}a[M],b[M];
int cnt;
void updt(int v,int l,int r,int i){
  if(l!=fi[v]) a[++cnt]={v,l,-1,i},a[++cnt]={v,fi[v],1,i};
  if(r!=la[v]) a[++cnt]={v,r,-2,i},a[++cnt]={v,la[v],2,i};
}
ll ans[N];
#define typ(x) (abs(x.typ))
#define val(x) (x.typ/typ(x))
int t[N];
void add(int p,int x){
  while(p<=n) t[p]+=x,p+=p&-p;
}
int sum(int p){
  int res=0;
  while(p) res+=t[p],p&=p-1;
  return res;
}
void solve(int l,int r){
  if(l>=r) return;
  int mid=(l+r)>>1;
  solve(l,mid);
  solve(mid+1,r);
  int j=l;
  rep(i,mid+1,r){
    while(j<=mid&&a[j].pos<a[i].pos){
      if(typ(a[j])==1) add(n+1-a[j].val,val(a[j]));
      ++j;
    }
    if(typ(a[i])==2) ans[a[i].id]+=sum(n-a[i].val)*val(a[i]);
  }
  rep(i,l,j-1) if(typ(a[i])==1) add(n+1-a[i].val,-val(a[i]));
  j=mid;
  per(i,r,mid+1){
    while(j>=l&&a[j].pos>a[i].pos){
      if(typ(a[j])==2) add(a[j].val,val(a[j]));
      --j;
    }
    if(typ(a[i])==1) ans[a[i].id]+=sum(a[i].val-1)*val(a[i]);
  }
  per(i,mid,j+1) if(typ(a[i])==2) add(a[i].val,-val(a[i]));
  int p=j=l;
  rep(i,mid+1,r){
    while(j<=mid&&a[j].pos<a[i].pos) b[p++]=a[j++];
    b[p++]=a[i];
  }
  while(j<=mid) b[p++]=a[j++];
  rep(i,l,r) a[i]=b[i];
}
int main(){
  ios::sync_with_stdio(false);
  cin.tie(0),cout.tie(0);
  cin>>n;
  rep(i,1,n) cin>>A[i],s[A[i]].insert(i);
  rep(i,1,n){
    upd(i);
    a[++cnt]={i,fi[i],1,0};
    a[++cnt]={i,la[i],2,0};
  }
  cin>>q;
  rep(i,1,q){
    int x,y;
    cin>>x>>y;
    int v=A[x],l=fi[v],r=la[v];
    s[v].erase(x);
    upd(v);
    updt(v,l,r,i);
    v=A[x]=y,l=fi[v],r=la[v];
    s[v].insert(x);
    upd(v);
    updt(v,l,r,i);
  }
  solve(1,cnt);
  rep(i,1,q) ans[i]+=ans[i-1];
  rep(i,0,q) cout<<ans[i]<<'\n';
  return 0;
  }
```
