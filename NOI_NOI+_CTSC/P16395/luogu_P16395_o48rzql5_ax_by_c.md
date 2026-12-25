这个题主要说的是，假若得到了路径的权值线段树，那么直接爆搜所有 $sum>w=\frac{|S|}{k}$ 的节点，此时一层搜 $O(\frac{|S|}{w})=O(k)$ 个节点，时间复杂度 $O(k\log n)$。

拆成四个到根链，主席树维护即可，时间复杂度 $O((n+\sum k)\log n)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define clr clear
using namespace std;
namespace c0dE1ng{
typedef vector<int> arr;
constexpr int N=1e5+5;
constexpr int LN=20;
struct DS1{
    struct node{int s,ls,rs;}tr[N*LN];int idx,rt[N];
    int cpy(int x){return tr[++idx]=tr[x],idx;}
    void upd(int &u,int l,int r,const int p){
        tr[u=cpy(u)].s++;if(l==r)return ;int mid=l+r>>1;
        if(p<=mid)upd(tr[u].ls,l,mid,p);else upd(tr[u].rs,mid+1,r,p);
    }
    void dfs(int x1,int x2,int y1,int y2,int l,int r,int val,arr &to){
        if(tr[x1].s+tr[x2].s-tr[y1].s-tr[y2].s<=val)return ;
        if(l==r)return to.pb(l),void();int mid=l+r>>1;
        dfs(tr[x1].ls,tr[x2].ls,tr[y1].ls,tr[y2].ls,l,mid,val,to);
        dfs(tr[x1].rs,tr[x2].rs,tr[y1].rs,tr[y2].rs,mid+1,r,val,to);
    }
}tr;
int n,q,a[N];arr g[N];int fa[N],de[N],lt[N];
void dfs(int u){
    int t=de[u]-de[lt[u]]==de[lt[u]]-de[lt[lt[u]]]?lt[lt[u]]:u;
    tr.rt[u]=tr.rt[fa[u]],tr.upd(tr.rt[u],1,n,a[u]);
    for(auto v:g[u])if(v!=fa[u])fa[v]=u,de[v]=de[u]+1,lt[v]=t,dfs(v);
}
int lca(int x,int y){
    if(de[x]>de[y])swap(x,y);while(de[x]<de[y])y=de[x]<=de[lt[y]]?lt[y]:fa[y];
    while(x!=y)lt[x]!=lt[y]?(x=lt[x],y=lt[y]):(x=fa[x],y=fa[y]);return x;
}
void slv(){
    cin>>n>>q;rep(i,1,n)cin>>a[i];
    rep(i,1,n)g[i].clr();rep(i,1,n-1){int x,y;cin>>x>>y;g[x].pb(y),g[y].pb(x);}
    tr.idx=0,de[1]=1,dfs(1);rep(_,1,q){
        int x,y,k;cin>>x>>y>>k;int g=lca(x,y),w=(de[x]+de[y]-de[g]*2+1)/k;
        arr res;tr.dfs(tr.rt[x],tr.rt[y],tr.rt[g],tr.rt[fa[g]],1,n,w,res);
        if(res.empty())cout<<"-1\n";else{for(auto u:res)cout<<u<<' ';cout<<'\n';}
    }
}
void main(){
    cin.tie(0)->sync_with_stdio(0);
    int T;cin>>T;
    while(T--)slv();
}
}
int main(){
    auto _Tbe=TIME;c0dE1ng::main();auto _Ted=TIME;
    return cerr<<"\nTIME:"<<_Ted-_Tbe<<"ms\n",0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;./% < A.in > A.out
*/
```
:::
