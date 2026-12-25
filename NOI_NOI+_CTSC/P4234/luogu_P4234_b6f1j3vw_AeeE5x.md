## 前言

蹭个板子题题解。

由于我不会 LCT 维护 MST，所以我来水个线段树分治做法。

## Description

求边权集合极差最小的生成树。

## Solution

首先显然答案具有单调性，套上一层二分答案。

记当前二分中点为 $\mathrm{mid}$。

发现问题相当于每条边都存在一个特定的有效时间 $[\max(1,w-\mathrm{mid}),w]$，判定答案时判的就是是否存在一个时间这张图连通。

然后就是套上线段树分治板子，用个可撤销并查集维护一下就可以了。

$w$ 再大点也能做，多个离散化的事。

时间复杂度应该是 $O(n\log^2 n\log V)$。

## Code

用了几个实现上的小技巧。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

int n,m,wmax;
struct edge{
    int x,y,w;
}a[200010];

struct node{
    int l,r;
    vector<edge> v;
}t[40010];

void build(int l,int r,int p=1){
    t[p].l=l,t[p].r=r,t[p].v.clear();
    if(l==r) return;
    int mid=(l+r)>>1;
    build(l,mid,p<<1);
    build(mid+1,r,p<<1|1);
}

void modify(int l,int r,edge v,int p=1){
    if(l<=t[p].l&&t[p].r<=r) return t[p].v.push_back(v),void();
    int mid=(t[p].l+t[p].r)>>1;
    if(l<=mid) modify(l,r,v,p<<1);
    if(r>mid) modify(l,r,v,p<<1|1);
}

stack<pair<int*,int> > stk_fa,stk_siz;

int fa[50010],siz[50010];
static inline int find(int x){while(x!=fa[x]) x=fa[fa[x]];return x;}
static inline bool merge(int x,int y){
    x=find(x),y=find(y);
    if(x==y) return false;
    if(siz[x]>siz[y]) swap(x,y);

    stk_fa.push({&fa[x],fa[x]});
    fa[x]=y;

    stk_siz.push({&siz[y],siz[y]});
    siz[y]+=siz[x];

    return true;
}

void undo(int cnt){
    while(cnt--){
        *stk_fa.top().first=stk_fa.top().second,stk_fa.pop();
        *stk_siz.top().first=stk_siz.top().second,stk_siz.pop();
    }
}

bool solve(int p=1){
    int cnt=0;
    for(edge w:t[p].v) cnt+=merge(w.x,w.y);

    if(t[p].l==t[p].r){
        if(siz[find(1)]==n) return undo(cnt),true;
        return undo(cnt),false;
    }
    if(solve(p<<1)) return undo(cnt),true;
    if(solve(p<<1|1)) return undo(cnt),true;

    return undo(cnt),false;
}

bool check(int md){
    build(1,wmax);
    for(int i=1;i<=m;i++) modify(max(1,a[i].w-md),a[i].w,a[i]);
    return solve();
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m;
    for(int i=1;i<=m;i++) cin>>a[i].x>>a[i].y>>a[i].w;

    for(int i=1;i<=m;i++) wmax=max(wmax,a[i].w);
    for(int i=1;i<=n;i++) fa[i]=i,siz[i]=1;

    int l=0,r=wmax+1;
    while(l<r){
        int mid=(l+r)>>1;
        if(check(mid)) r=mid;
        else l=mid+1;
    }
    cout<<l<<"\n";
    
    # ifdef TakanashiHoshino
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
:::
