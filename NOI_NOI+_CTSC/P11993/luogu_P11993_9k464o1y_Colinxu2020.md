## 简要题意

给定一棵树，点有点权，支持把所有深度为 $x$ 的点的点权给到他深度为 $y$ 的父亲上和单点加，单点查三种操作。

## 题解

首先这个东西是和深度强相关的，因此最直接的想法是按 BFS 序去做，但仔细想一下发现第一个操作很难处理，因为每个数会去不同的目标位置，而这个是不好处理的。因为是 BFS 序也没办法用子树之类的性质不去找目标位置。

观察下这为什么是难的，因为找目标位置并合并是难的，于是考虑干脆不合并，就让他留在这里，只是把它从对 $x$ 这个深度的点有贡献改为对 $y$ 这个深度的点有贡献，对于查询再让查询去统计子树中对这个点的深度有贡献的点即可，但还有问题就是我们很难分辨哪些对于某一个深度有贡献，考虑按深度隔离，对于每个深度分别建立一颗动态开点线段树，我们需要实现合并、单点加和区间求和。线段树合并即可。

复杂度线性对数，注意空间一定要开够，线段树节点的左右端点不要放在结构体里，要在递归的时候带上。

## 代码

```cpp
#include<iostream>
#include<vector>
using namespace std;

#define ll long long
const int maxn=2e6+10;
int n,fa[maxn],dfn[maxn],lst[maxn],dep[maxn],tim,rt[maxn],treesz;
vector<int> grp[maxn];
struct{ ll sum; int ls,rs; } tree[maxn*50];

void dfs(int cur){
    dfn[cur]=++tim;
    for(auto x:grp[cur])dep[x]=dep[cur]+1,dfs(x);
    lst[cur]=tim;
}

void add(int& k, int l, int r, int p, int v){
    if(!k)k=++treesz;
    tree[k].sum+=v;
    if(l==r)return;
    int mid=(l+r)/2;
    if(p>mid)add(tree[k].rs,mid+1,r,p,v);
    else add(tree[k].ls,l,mid,p,v);
}
ll query(int k, int l, int r, int L, int R){
    if(L<=l&&r<=R)return tree[k].sum;
    if(!k)return 0;
    int mid=(l+r)/2; ll res=0;
    if(L<=mid)res+=query(tree[k].ls,l,mid,L,R);
    if(mid<R)res+=query(tree[k].rs,mid+1,r,L,R);
    return res;
}
int merge(int k1, int k2){
    if(!k1)return k2; if(!k2)return k1;
    int nw=++treesz; tree[nw].sum=tree[k1].sum+tree[k2].sum;
    tree[nw].ls=merge(tree[k1].ls,tree[k2].ls);
    tree[nw].rs=merge(tree[k1].rs,tree[k2].rs);
    return nw;
}



int main(){
    cin>>n;
    for(int i=2;i<=n;i++)cin>>fa[i],grp[fa[i]].push_back(i);
    dfs(1);
    for(int i=1;i<=n;i++){
        int v; cin>>v;
        add(rt[dep[i]],1,n,dfn[i],v);
    }
    int q; cin>>q;
    while(q--){
        int op; cin>>op;
        if(op==1){
            int s,t; cin>>s>>t;
            rt[t]=merge(rt[t],rt[s]);
            rt[s]=0;
        }else if(op==2){
            int p,v; cin>>p>>v;
            add(rt[dep[p]],1,n,dfn[p],v);
        }else{
            int p; cin>>p;
            cout<<query(rt[dep[p]],1,n,dfn[p],lst[p])<<endl;
        }
    }
}
```
