# 思路
首先我们有一个 $O(nk)$ 的 dp 做法，也就是设 $dp[u][i]$ 为在根节点为 $u$ 的子树中当前选的果子的最大成熟时间为 $i$ 时的最大果汁量。

状态不好优化就优化转移，发现可以通过线段树合并来优化转移，于是我们需要在动态开点线段树上做区间求最大值、合并和单点修改。

合并两个线段树 $a$ 和 $b$ 的话就把两个线段树上的每个点 $p$ 权值改为 $a$ 的前缀最大值和 $b$ 的前缀最大值的最大值就行了。

# code

```cpp
#include<bits/stdc++.h>//~~~∈ 这是鸡爪
#define int long long
#define pii pair<int ,int >
using namespace std;
int n,m,k,ans[100005],fa[100005],tot,root[100005];
vector<int >ve[100005];
vector<pii >w[100005];
struct seg{int maxx,lson,rson,lazy;}tree[7000005];
void pushup(int x){tree[x].maxx=max(tree[tree[x].lson].maxx,tree[tree[x].rson].maxx);}
void pushdown(int x){
    if(tree[x].lson){
        tree[tree[x].lson].maxx+=tree[x].lazy;
        tree[tree[x].lson].lazy+=tree[x].lazy;
    }
    if(tree[x].rson){
        tree[tree[x].rson].maxx+=tree[x].lazy;
        tree[tree[x].rson].lazy+=tree[x].lazy;
    }
    tree[x].lazy=0;
}
void modify(int x,int y,int z,int l,int r){
    int mid=l+r>>1;
    if(y<=mid){if(!tree[x].lson){tree[x].lson=++tot;}}
    else {if(!tree[x].rson){tree[x].rson=++tot;}}
    pushdown(x);
    if(l==r){
        tree[x].maxx=z;
        return ;
    }
    if(y<=mid){modify(tree[x].lson,y,z,l,mid);}
    else {modify(tree[x].rson,y,z,mid+1,r);}
    pushup(x);
}
int merge(int x,int y,int l,int r,int lei_de_wang,int han_bao){
    pushdown(x),pushdown(y);
    int mid=l+r>>1;
    if(x==0&&y==0)return 0;
    if(x==0){
        tree[y].maxx+=lei_de_wang;
        tree[y].lazy=lei_de_wang;
        return y;
    }
    if(y==0){
        tree[x].maxx+=han_bao;
        tree[x].lazy=han_bao;
        return x;
    }
    if(l==r){
        tree[x].maxx=max(tree[y].maxx,han_bao)+max(tree[x].maxx,lei_de_wang);
        return x;
    }   
    int xx=tree[tree[x].lson].maxx,yy=tree[tree[y].lson].maxx;
    tree[x].lson=merge(tree[x].lson,tree[y].lson,l,mid,lei_de_wang,han_bao);
    tree[x].rson=merge(tree[x].rson,tree[y].rson,mid+1,r,max(lei_de_wang,xx),max(han_bao,yy));
    pushup(x);
    return x;
}
int ask(int x,int ll,int rr,int l,int r){
    int mid=l+r>>1;
    pushdown(x);
    int ans=0;
    if(l>rr||r<ll||x==0||ll>rr)return 0;
    if(l>=ll&&r<=rr)return tree[x].maxx;
    ans=max(ask(tree[x].lson,ll,rr,l,mid),ans);
    ans=max(ask(tree[x].rson,ll,rr,mid+1,r),ans);
    return ans;
}
void dfs(int x){
    for(int i:ve[x]){
        dfs(i);
        if(root[x]==0)root[x]=root[i];
        else root[x]=merge(root[i],root[x],1,k,0,0);
    }
    if(!root[x]){root[x]=++tot;}
    for(pii i:w[x]){modify(root[x],i.first,i.second+ask(root[x],1,i.first,1,k),1,k);}    
    ans[x]=tree[root[x]].maxx;
}
void sol(){
    cin>>n>>m>>k;
    for(int i=2;i<=n;++i){
        int a,b;
        cin>>a;
        ve[a].push_back(i);
    }
    for(int i=1;i<=m;++i){
        int a,b,c;
        cin>>a>>b>>c;
        w[a].push_back({b,c});
    }
    dfs(1);
    cout<<ans[1]<<'\n';
}
signed main(){
    int t=1;
    while(t--){sol();}
}
```
