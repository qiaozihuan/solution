一道 ds 好题。  

## 解法

对于这种多组区间询问的问题，有一个技巧：  
我们离线所有询问，使用扫描线，枚举所有的 $r$，在此过程中使用某种数据结构维护 $f_l$（$1 \le l\le r,f_l$ 是以 $l$ 为左端点的最大答案）。  
而对于这种两端分别需要满足一个条件的问题，也有一个技巧：  
我们钦定右端点满足其中一个条件，求出此时所有问题的答案；再钦定右端点满足另一个条件，求出此时所有问题的答案，两者取最优。  

在这题中，我们钦定右端点为最大值，考虑加入一个数 $a_r$ 会产生什么影响。  
设 $f_l$ 为 $l$ 最远可以到达的右端点，没有则为 $0$。  
首先区间 $[l+1,r]$ 的 $f_i$ 可能更新为 $r$，其中 $l$ 为满足 $l<r$ 且 $a_l>a_r$ 的最大整数。  
我们可以维护一个递减的单调栈来快速求出这个 $l$。  
考虑有哪些 $f_i$ 不能更新为 $r$，显然对于一个点 $l$ 来说，它不能更新当且仅当 $\exist k\in[l,r],a_l>a_k$。  
我们可以维护一个递增的单调栈来快速求出这个 $l$，注意这些不能更新的点仍然可能对答案产生贡献。  

对于每个操作，我们开一颗线段树维护以下信息：  

- 当前区间能以 $r$ 为右端点且合法的第一个点，没有则为 $0$。  
- 每个点作为左端点的最大合法区间长度。  
- 更新右端点的懒标记。  
  
接下来考虑钦定右端点为最小值，其实我们只需要将所有数取反在跑一遍上述算法即可。  
时间复杂度 $O(n\log n)$，可以通过此题。  

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
namespace fisher{
#define int long long
#define per(i,a,b) for(int i=(a);i<=(b);i++)
#define rep(i,b,a) for(int i=(b);i>=(a);i--)
#define all(x,l,r) &(x)[l],&(x)[r]+1
#define epb emplace_back
#define ls(i) (i<<1)
#define rs(i) (i<<1|1)
#define mid (((l)+(r))>>1)
const int N=5e5+5;
struct ques{
    int l,id;
    ques(int _l=0,int _id=0){
        l=_l;id=_id;
    }
};
struct tree{
    int p,len,tag;
}t[N<<2];
int n,m,a[N],ans[N];
int topl,topr,stl[N],str[N];
vector <ques> q[N];
void push_up(int i){
    t[i].len=max(t[ls(i)].len,t[rs(i)].len);
    t[i].p=(t[ls(i)].p?t[ls(i)].p:t[rs(i)].p);
}
void modify(int i,int tag){
    t[i].tag=max(t[i].tag,tag);
    if(t[i].p) t[i].len=max(t[i].len,t[i].tag-t[i].p+1);
}
void push_down(int i){
    if(!t[i].tag) return;
    modify(ls(i),t[i].tag);
    modify(rs(i),t[i].tag);
    t[i].tag=0;
}
void build(int i,int l,int r){
    t[i]={0,0,0};
    if(l==r) return;
    build(ls(i),l,mid);
    build(rs(i),mid+1,r);
    push_up(i);
}
void updatel(int nx,int l,int r,int i,int k){
    if(l==r){
        t[i].p=k;
        return;
    }
    push_down(i);
    if(nx<=mid) updatel(nx,l,mid,ls(i),k);
    else updatel(nx,mid+1,r,rs(i),k);
    push_up(i);
}
void updater(int nl,int nr,int l,int r,int i,int k){
    if(nl<=l&&r<=nr) return modify(i,k);
    push_down(i);
    if(nl<=mid) updater(nl,nr,l,mid,ls(i),k);
    if(mid<nr) updater(nl,nr,mid+1,r,rs(i),k);
    push_up(i);
}
int query(int nl,int nr,int l,int r,int i){
    if(nl<=l&&r<=nr) return t[i].len;
    push_down(i);
    int res=0;
    if(nl<=mid) res=max(res,query(nl,nr,l,mid,ls(i)));
    if(mid<nr) res=max(res,query(nl,nr,mid+1,r,rs(i)));
    return res;
}
void solve(){
    topl=topr=0;
    build(1,1,n);
    per(i,1,n){
        while(topl&&a[stl[topl]]<=a[i]) topl--;
        stl[++topl]=i;
        while(topr&&a[str[topr]]>a[i]){
            updatel(str[topr],1,n,1,0);
            topr--;
        }
        str[++topr]=i;
        updatel(i,1,n,1,i);
        updater(stl[topl-1]+1,i,1,n,1,i);
        for(auto x:q[i]) ans[x.id]=max(ans[x.id],query(x.l,i,1,n,1));
    }
}
void main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin>>n;
    per(i,1,n) cin>>a[i];
    cin>>m;
    for(int i=1,l,r;i<=m;i++){
        cin>>l>>r;
        q[r].epb(l,i);
    }
    solve();
    per(i,1,n) a[i]*=-1;
    solve();
    per(i,1,m) cout<<ans[i]<<'\n';
}}
signed main(){
    fisher::main();
    return 0;
}
```
