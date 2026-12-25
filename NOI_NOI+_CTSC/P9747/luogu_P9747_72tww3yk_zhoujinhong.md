前言：还记得初二刚来 cj 打的第一场洛谷比赛就是这场，一道都不会获得了 $20$ 分，那时和低一届的训练，他们都有 $\ge 100$ 分，就幻想着日后我也能过题，如今我已经可以独立做出这题了，~~虽然做了一晚上~~。

# Sol

### Part 1

显然要找区间合法的充要条件。

如果没看出来可以手模一下 $a_i\le 3$ 的特殊性质，可能有所启发。

猜测每一个出现过的二进制位都会留下，即最终的数是区间的或和，一个简单的证明是区间或和是不会变的。

设区间或和为 $v$。  

若 $v$ 出现 $\ge 2$ 次则区间必然合法，证明考虑直接构造。

若 $v$ 没出现定然不合法。

若 $v$ 出现恰好 $1$ 次猜测充要条件是左边或者右边的或和为 $v$，充分性显然，必要性考虑若不是，发现每次操作完后 $v$ 还是 $1$ 个且左右的异或值不会变大。

### Part 2

DS 水平高的同学应该可以迅速想到剩下的优化。

显然合法区间 $[a,b]$ 可以表示为若干形如 $a\in[l,r],b\in[L,R]$。

具体的，对每个 $i$，求出区间或为 $a_i$ 的极长区间 $[L_i,R_i]$，还有值相同的前驱和后继设为 $pre$ 和 $suf$，容易 ST 表加二分求出。

则有 $a\in[L_i,pr],b\in[x,R_i]$ 和 $a\in[L_i,x],b\in[sf,R_i]$。

类似的处理只出现一次的情况。

### Part 3

看到区间所有子区间我的第一想法是历史和线段树，但是这太难了，我不会呀，~~实际是我不想写~~。

直接分讨，显然左右端点的限制区间要么被询问包含要么包含询问端点。

##### 都包含询问端点

答案就是询问区间长度，区间加和单点查即可。

##### 都被询问区间包含

答案是固定的 $R-l+1$，单点插和区间最大值即可。

##### 一个包含端点一个被询问区间包含

这个稍微复杂一点。

我的第一想法是在线段树每个节点上开 set ，标记永久化，但插入和询问都是两个老哥，不知道能不能过。

其实唐了，直接线段树二分替换 set 即可。

代码不是很难写，细节不多，就是有点长。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pb push_back
#define pii pair<int,int>
#define mp make_pair
#define ls u<<1
#define rs u<<1|1
const int N=2e6+5;
int n,q,a[N],l[N],r[N],pr[N],sf[N],st[N][25],ans[N];
map<int,int>M;
struct node{
  int l,r,L,R;
};
vector<node>add;
vector<pii>ve[N],ad[N];
vector<int>ad2[N],ad3[N];
struct Seg1{//区间加,单点查
  int tr[N<<2];
  void cl(){
    for(int i=1;i<=4*n;i++) tr[i]=0;
    return ;
  }
  void upd(int u,int l,int r,int L,int R,int v){
    if(l>=L && r<=R){ tr[u]+=v; return ; }
    int mid=l+r>>1;
    if(mid>=L) upd(ls,l,mid,L,R,v);
    if(mid+1<=R) upd(rs,mid+1,r,L,R,v);
    return ;
  }
  int qry(int u,int l,int r,int p){
    if(l==r) return tr[u];
    int mid=l+r>>1;
    return tr[u]+(p<=mid?qry(ls,l,mid,p):qry(rs,mid+1,r,p));
  }
}T1;
struct Seg2{
  int tr[N<<2];
  void cl(){
    for(int i=1;i<=4*n;i++) tr[i]=0;
    return ;
  }
  void up(int u){
    tr[u]=max(tr[ls],tr[rs]);
    return ;
  }
  void upd(int u,int l,int r,int p,int v){
    if(l==r){ tr[u]=max(tr[u],v); return ; }
    int mid=l+r>>1;
    (p<=mid?upd(ls,l,mid,p,v):upd(rs,mid+1,r,p,v)),up(u);
    return ;
  }
  int qry(int u,int l,int r,int L,int R){
    if(l>=L && r<=R) return tr[u];
    int mid=l+r>>1,mx=0;
    if(mid>=L) mx=max(mx,qry(ls,l,mid,L,R));
    if(mid+1<=R) mx=max(mx,qry(rs,mid+1,r,L,R));
    return mx;
  }
}T2;
struct Seg3{
  int tr[N<<2];
  void cl(){
    for(int i=1;i<=4*n;i++) tr[i]=0;
    return ;
  }
  void up(int u){
    tr[u]=tr[ls]+tr[rs];
    return ;
  }
  void upd(int u,int l,int r,int p,int v){
    if(l==r){ tr[u]+=v; return ; }
    int mid=l+r>>1;
    (p<=mid?upd(ls,l,mid,p,v):upd(rs,mid+1,r,p,v)),up(u);
    return ;
  }
  int qryl(int u,int l,int r,int L,int R){//[L,R]中第一个为1的
    if(!tr[u]) return 0;
    if(l>=L && r<=R){
      if(l==r) return l;
      int mid=l+r>>1;
      if(tr[ls]) return qryl(ls,l,mid,L,R);
      else return qryl(rs,mid+1,r,L,R);
    }
    int mid=l+r>>1,as=0;
    if(mid>=L) as=qryl(ls,l,mid,L,R);
    if(mid+1<=R && !as) as=qryl(rs,mid+1,r,L,R);
    return as;
  }
  int qryr(int u,int l,int r,int L,int R){//[L,R]中最后一个为1的
    if(!tr[u]) return 0;
    if(l>=L && r<=R){
      if(l==r) return l;
      int mid=l+r>>1;
      if(tr[rs]) return qryr(rs,mid+1,r,L,R);
      else return qryr(ls,l,mid,L,R);
    }
    int mid=l+r>>1,as=0;
    if(mid+1<=R) as=qryr(rs,mid+1,r,L,R);
    if(mid>=L && !as) as=qryr(ls,l,mid,L,R);
    return as;
  }
}T3;
int rmq(int l,int r){
  if(l>r) return -1;//不能设0
  int k=__lg(r-l+1);
  return st[l][k]|st[r-(1<<k)+1][k];
}
int qryl(int l,int r,int v){//最小的x:[l,r]使[x,r]的或和<=x
  int x=r;
  while(l<r){
    int mid=l+r>>1;
    if(rmq(mid,x)<=v) r=mid;
    else l=mid+1;
  }
  return l;
}
int qryr(int l,int r,int v){//最大的x:[l,r]使[l,x]的或和<=x
  int x=l;
  while(l<r){
    int mid=(l+r+1)>>1;
    if(rmq(x,mid)<=v) l=mid;
    else r=mid-1;
  }
  return l;
}
void wk(int x){
  int l=qryl(1,x,a[x]),r=qryr(x,n,a[x]);//区间或为a[x]的最左最右端点
  if(pr[x]>=l){
    add.pb({l,pr[x],x,r});
  }
  if(sf[x]<=r){
    add.pb({l,x,sf[x],r});
  }
  int pl=max(l,pr[x]+1),pr=min(r,sf[x]-1);
  if(rmq(pl,x-1)==a[x]){//[pl,x-1]二进制位一定是a[x]的严格子集
    int L=qryl(pl,x-1,a[x]-1)-1;
    add.pb({pl,L,x,pr});
  }
  if(rmq(x+1,pr)==a[x]){//同理
    int R=qryr(x+1,pr,a[x]-1)+1;
    add.pb({pl,x,R,pr});
  }
  return ;
}
void solve(){
  cin>>n>>q;
  for(int i=1;i<=n;i++) cin>>a[i],st[i][0]=a[i],ve[i].clear(),ad[i].clear(),ad2[i].clear(),ad3[i].clear();
  M.clear();
  for(int i=1;i<=n;i++){
    if(M.find(a[i])!=M.end()) pr[i]=M[a[i]];
    else pr[i]=0;
    M[a[i]]=i;
  }
  M.clear();
  for(int i=n;i>=1;i--){
    if(M.find(a[i])!=M.end()) sf[i]=M[a[i]];
    else sf[i]=n+1;
    M[a[i]]=i;
  }
  for(int j=1;j<=__lg(n);j++){
    for(int i=1;i+(1<<j)-1<=n;i++) st[i][j]=(st[i][j-1]|st[i+(1<<(j-1))][j-1]);
  }
  add.clear();
  for(int i=1;i<=n;i++) wk(i);
  for(auto [l,r,L,R]:add){
    ad[L].pb(mp(l,r));
    ad[R+1].pb(mp(-l,-r));
    ad2[R].pb(l);
    ad3[L].pb(l);
    ad3[R+1].pb(-l);
  } 
  for(int i=1;i<=q;i++){
    cin>>l[i]>>r[i];ve[r[i]].pb(mp(l[i],i)),ans[i]=1;
  }
  T1.cl(),T2.cl(),T3.cl();
  for(int r=1;r<=n;r++){
    for(auto [l,r]:ad[r]){
      if(l<0) T1.upd(1,1,n,-l,-r,-1);
      else T1.upd(1,1,n,l,r,1);
    }
    for(auto l:ad2[r]) T2.upd(1,1,n,l,r-l+1);
    for(auto l:ad3[r]) T3.upd(1,1,n,abs(l),(l>0?1:-1));
    for(auto [l,id]:ve[r]){
      if(T1.qry(1,1,n,l)) ans[id]=max(ans[id],r-l+1);
      ans[id]=max(ans[id],T2.qry(1,1,n,l,r));
      int sl=T3.qryl(1,1,n,l,n);
      if(sl) ans[id]=max(ans[id],r-sl+1);
    }
  }
  T3.cl();
  for(int i=1;i<=n;i++) ad3[i].clear(),ve[i].clear();
  for(auto [l,r,L,R]:add){
    ad3[r].pb(R);
    ad3[l-1].pb(-R);
  }
  for(int i=1;i<=q;i++) ve[l[i]].pb(mp(r[i],i));
  for(int l=n;l>=1;l--){
    for(auto r:ad3[l]) T3.upd(1,1,n,abs(r),(r>0?1:-1));
    for(auto [r,id]:ve[l]){
      int sr=T3.qryr(1,1,n,1,r);
      if(sr) ans[id]=max(ans[id],sr-l+1);
    }
  }
  for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
  return ;
}
int main(){
  freopen("binary4.in","r",stdin);
  freopen("binary.out","w",stdout);
  ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
  int T,id;cin>>T>>id;
  while(T--) solve();
  return 0;
}
```
