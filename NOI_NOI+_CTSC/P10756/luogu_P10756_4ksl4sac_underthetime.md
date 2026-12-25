## 题意

给定两个长度 $n$ 的 $1\sim n$ 的排列 $p,q$，给定常数 $k$，定义两个排列的相似度为：在 $p,q$ 中分别选择一段长度为 $k$ 的子数组，两者求交能得到的交集大小的最大值。先对 $p,q$ 求相似度，以及能达到该相似度的子数组选择的方案数，然后有 $Q$ 次操作，每次给定 $i$，求在交换了 $p_i,p_{i+1}$ 后 $p,q$ 的相似度，以及达到该相似度的选择子数组的方案数。操作之间不独立。

$k\le n\le 10^5$，$0\le Q\le 10^5$。

## 题解

对于 $i\in[1,n]$，设 $p_i$ 在 $q_i$ 中的位置是 $r_i$。若固定了 $p$ 里的子数组为 $[l,l+k-1]$，那么此时的答案可以这么求：维护一个初始全 $0$ 的数组 $f$，$\forall i\in[l,l+k-1]$ 将 $f_{r_i}$ 加 $1$，则相似度就是 $f$ 所有长度为 $k$ 的子数组中和的最大值，方案数就是达到该最大值的子数组的数量。

不考虑修改的情况下一个思路是滑动窗口，每次当 $l\gets l+1$ 时需要删掉 $r_l$ 加入 $r_{l+k}$。不妨直接维护 $f$ 中每个长度为 $k$ 的子数组的和，令 $g_i$ 表示 $\sum_{i\le j<i+k}f_j$，那么给 $f_p$ 加 $k$ 就相当于：对所有 $i\in[\max(1,p-k+1),\min(n-k+1,p)]$，令 $g_i\gets g_i+k$，转化为区间加、全局查最值以及最值个数。线段树即可做到。

现在带了修改，但是修改只是交换相邻两个值。也就是说，对于同时包含 $i,i+1$ 的窗口他的答案是不变的，只有 $O(1)$ 个区间的答案会发生变化。考虑把滑动过程中的区间加操作进行标记永久化，那么就可以用可持久化线段树维护出每个窗口的答案，修改时只对这 $O(1)$ 个线段树版本进行修改即可。统计答案时一个无脑的方法是，再开一个线段树维护 $h_i$ 表示答案等于 $i$ 的方案数，当有窗口答案更新时在这个线段树上进行修改，查询就是线段树上二分最后一个大于 $0$ 的位置。

总时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5+5;
int n,k,Q,p[maxn],q[maxn],rq[maxn];pair<int,int>seg[maxn];
typedef long long ll;
struct Segment{
    int mx,cnt,col,ls,rs;
    Segment(int a=0,int b=0){mx=a,cnt=b,col=ls=rs=0;}
}T[maxn<<8];int ncnt,root[maxn];
void update(int rt){
    T[rt].mx=max(T[T[rt].ls].mx,T[T[rt].rs].mx),T[rt].cnt=0;
    if(T[T[rt].ls].mx==T[rt].mx)T[rt].cnt+=T[T[rt].ls].cnt;
    if(T[T[rt].rs].mx==T[rt].mx)T[rt].cnt+=T[T[rt].rs].cnt;
    T[rt].mx+=T[rt].col;
}int build(int l,int r){
    int rt=++ncnt;T[rt]=Segment(0,r-l+1);if(l==r)return rt;
    int mid=(l+r)>>1;T[rt].ls=build(l,mid),T[rt].rs=build(mid+1,r);
    return rt;
}
#define lson l,mid,T[rt].ls
#define rson mid+1,r,T[rt].rs
int modify(int l,int r,int rt,int nowl,int nowr,int k){
    int cur=++ncnt;T[cur]=T[rt];if(nowl<=l&&r<=nowr)return T[cur].mx+=k,T[cur].col+=k,cur;
    int mid=(l+r)>>1;
    if(nowl<=mid)T[cur].ls=modify(lson,nowl,nowr,k);
    if(mid<nowr)T[cur].rs=modify(rson,nowl,nowr,k);
    return update(cur),cur;
}
ll sum[maxn<<2];
void rep(int now,int w){
    int rt=1;for(int l=0,r=k;l<r;){
        int mid=(l+r)>>1;
        now<=mid?(r=mid,rt<<=1):(l=mid+1,rt=rt<<1|1);
    }sum[rt]+=w;
    for(rt>>=1;rt;rt>>=1)sum[rt]=sum[rt<<1]+sum[rt<<1|1];
}
#define mk make_pair
pair<int,ll>solve(){
    int l=0,r=k,rt=1;
    while(l<r){
        int mid=(l+r)>>1;
        if(sum[rt<<1|1])l=mid+1,rt=rt<<1|1;
        else r=mid,rt<<=1;
    }return mk(l,sum[rt]);
}void proc(int x){
    int i=rq[p[x]],j=rq[p[x+k]];
    root[x]=modify(1,n-k+1,root[x+1],seg[i].first,seg[i].second,1);
    root[x]=modify(1,n-k+1,root[x],seg[j].first,seg[j].second,-1);
    rep(T[root[x]].mx,T[root[x]].cnt);
}void upd(int x,int old,int nw){
    rep(T[root[x]].mx,-T[root[x]].cnt);
    int i=rq[nw],j=rq[old];
    root[x]=modify(1,n-k+1,root[x],seg[i].first,seg[i].second,1);
    root[x]=modify(1,n-k+1,root[x],seg[j].first,seg[j].second,-1);
    rep(T[root[x]].mx,T[root[x]].cnt);
}
int main(){
    scanf("%d%d%d",&n,&k,&Q);
    if(k==1){for(int i=1;i<=Q+1;i++)printf("1 %d\n",n);return 0;}
    for(int i=1;i<=n;i++)scanf("%d",&p[i]);
    for(int i=1;i<=n;i++)scanf("%d",&q[i]);
    for(int i=1;i<=n;i++)rq[q[i]]=i,seg[i].first=max(1,i-k+1),seg[i].second=min(n-k+1,i);
    root[n+1]=build(1,n-k+1);
    for(int x=n,i;x>n-k;x--)
        i=rq[p[x]],root[x]=modify(1,n-k+1,root[x+1],seg[i].first,seg[i].second,1);
    rep(T[root[n-k+1]].mx,T[root[n-k+1]].cnt);
    for(int i=n-k;i;i--)proc(i);
    auto[ans,tot]=solve();printf("%d %lld\n",ans,tot);
    for(int i=1,x;i<=Q;i++){
        scanf("%d",&x);int a=p[x],b=p[x+1];
        if(x+1<=n-k+1)upd(x+1,b,a);
        if(x>=k)upd(x-k+1,a,b);
        p[x]=b,p[x+1]=a;auto[ans,tot]=solve();printf("%d %lld\n",ans,tot);
    }
    return 0;
}
```
