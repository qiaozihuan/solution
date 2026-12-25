## 题目分析

首先考虑这个当主管的顺序怎么求。你可以每次把当前主管的子节点扔到堆里，然后就求完了。

考虑拉黑的影响，现在你是 $x$ 员工。你拉黑的一定不可以是你的祖先，否则会把你封死。在此基础上你会尽量希望拉黑一个在自己前面当主管的点，同时它对应的子节点在 $x$ 之前当主管尽量多。

考虑树剖线段树，你按顺序求员工拉黑的贡献，每次相当于把当前点的根链整体增加 $1$，表示这些点的子节点多了一个可以在规定时间前出现的。然后你需要查询不在链上的所有节点的最大值，这个看似不好做实则链被剖成 $O(\log n)$ 段，那么剩下的段也是 $O(\log n)$ 段，直接查询即可。

时间复杂度 $O(n\log^2 n+q)$，可能可以用全局平衡二叉树或者 LCT 之类的优化成 $O(n\log n+q)$ 但我不会。

## 代码

```cpp
#include<bits/stdc++.h>
#define ALL(x) (x).begin(),(x).end()
using namespace std;
constexpr int N(3e5+1);
int n,q,fa[N],a[N],siz[N],son[N],dfn[N],dtot,top[N],tot,rt,ans[N];
vector<int>e[N],p;
struct SegmentTreeNode{
    int l,r,ls,rs,val,tag;
    SegmentTreeNode(int l=0,int r=0):l(l),r(r),ls(0),rs(0),val(0),tag(0){}
}f[N<<1];
void pushup(int cur){
    f[cur].val=max(f[f[cur].ls].val,f[f[cur].rs].val);
    return;
}
void addp(int cur,int val){
    f[cur].val+=val,f[cur].tag+=val;
    return;
}
void pushdown(int cur){
    if(f[cur].tag){
        addp(f[cur].ls,f[cur].tag),addp(f[cur].rs,f[cur].tag);
        f[cur].tag=0;
    }
    return;
}
void build(int l,int r,int&cur){
    f[cur=(++tot)]=SegmentTreeNode(l,r);
    if(l==r)
        return;
    int mid(midpoint(l,r));
    build(l,mid,f[cur].ls),build(mid+1,r,f[cur].rs);
    return pushup(cur);
}
void modify(int l,int r,int cur){
    if(l<=f[cur].l&&f[cur].r<=r)
        return addp(cur,1);
    int mid(midpoint(f[cur].l,f[cur].r));
    pushdown(cur);
    if(l<=mid)
        modify(l,r,f[cur].ls);
    if(mid<r)
        modify(l,r,f[cur].rs);
    return pushup(cur);
}
int query(int l,int r,int cur){
    if(l<=f[cur].l&&f[cur].r<=r)
        return f[cur].val;
    int mid(midpoint(f[cur].l,f[cur].r)),ret(0);
    pushdown(cur);
    if(l<=mid)
        ret=max(ret,query(l,r,f[cur].ls));
    if(mid<r)
        ret=max(ret,query(l,r,f[cur].rs));
    return ret;
}
void calc(){
    priority_queue<pair<int,int> >q;
    q.push({a[1],1});
    while(!q.empty()){
        auto[val,u](q.top());
        q.pop();
        p.push_back(u);
        for(auto v:e[u]){
            if(v==fa[u])
                continue;
            q.push({a[v],v});
        }
    }
    return;
}
int dfs_info(int u){
    int maxs(0);
    siz[u]=1;
    for(auto v:e[u]){
        if(v==fa[u])
            continue;
        siz[u]+=dfs_info(v);
        if(siz[v]>maxs)
            maxs=siz[son[u]=v];
    }
    return siz[u];
}
void dfs_chain(int u,int tp){
    dfn[u]=(++dtot),top[u]=tp;
    if(son[u])
        dfs_chain(son[u],tp);
    for(auto v:e[u]){
        if(v==fa[u]||v==son[u])
            continue;
        dfs_chain(v,v);
    }
    return;
}
void addchain(int x){
    while(x){
        modify(dfn[top[x]],dfn[x],rt);
        x=fa[top[x]];
    }
    return;
}
int querynochain(int x){
    static vector<pair<int,int> >seg;
    int ret(0);
    seg.clear();
    while(x){
        seg.push_back({dfn[top[x]],dfn[x]});
        x=fa[top[x]];
    }
    reverse(ALL(seg));
    seg.push_back({n+1,n+1});
    for(int i(0),lst(1);i<seg.size();i++){
        if(lst<seg[i].first)
            ret=max(ret,query(lst,seg[i].first-1,rt));
        lst=seg[i].second+1;
    }
    return ret;
}
string program(){
    cin>>n>>q;
    for(int i(2);i<=n;i++){
        cin>>fa[i];
        e[fa[i]].push_back(i),
        e[i].push_back(fa[i]);
    }
    for(int i(1);i<=n;i++)
        cin>>a[i];
    calc();
    dfs_info(1),dfs_chain(1,1);
    build(1,n,rt);
    for(int rk(0);auto u:p){
        addchain(u),
        ans[u]=(rk++)-querynochain(u);
    }
    for(int x;q;q--){
        cin>>x;
        print("{} ",ans[x]);
    }
    return"H17";
}
string H17(program());
int main(){
    return 0;
}
```
