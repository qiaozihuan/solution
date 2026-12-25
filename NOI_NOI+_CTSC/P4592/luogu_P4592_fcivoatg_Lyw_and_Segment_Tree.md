首先先重剖把 dfn 找出来，因为异或最大这个信息线段树很难处理，所以考虑分块。

把原序列分为若干块，设块长为 $B$，我们考虑对于每个块维护一个字典树，显然空间还会是总的 $O(n \log V)$，但是每次跨越一块只需要 $O(\log V)$ 的复杂度，散块正常使用暴力，这样对于一次区间查询我们就做到了 $O(B + \dfrac{n \log V}{B})$。

这样分块的问题解决了，现在先讨论比较麻烦的操作2。

你发现每次操作2最多有 $O(\log n)$ 条重链要跳，所以单次2操作时间复杂度会是 $O(B \log n + \dfrac{n \log n \log V}{B})$ 吗？显然不是，因为你所有跳过的重链大小加在一起才是 $O(n)$ 级别的，所以其实后面的跨块不用乘上 $O(\log n)$，也就是说单次操作2的复杂度为 $O(B \log n + \dfrac{n \log V}{B})$。

操作1比较容易，对 $u$ 的子树操作相当于操作 $[\text{dfn}_u, \text{dfn}_u + \text{sz}_u - 1]$，直接查询一次就完事了。

考虑平衡复杂度，复杂度大的优先考虑，$B \log n + \dfrac{n \log V}{B} \ge 2\sqrt{n \log n \log V}$，当且仅当 $B = \sqrt{\dfrac{n \log V}{\log n}}$ 的时候取等，代入发现 $B$ 大概 $420$ 左右。

这个时候时间复杂度 $O(q \sqrt{n \log n \log V})$，算出来大约 $7 \times 10^8$，但是有 3s 的时间，加上可以调块长，以及分块和字典树本身不容易跑满，所以其实直接就能过。

最后我进行了一些块长的尝试，发现在原数据下，$B = 3000$ 的时候最大点可以跑到大约 500ms，后面的我也懒得再卡了，有感兴趣的读者可以自己去尝试更优的块长。

放一下代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define endl "\n"
using namespace std;
const ll B=3000;
ll n,q,a[100005],f[100005],dep[100005],sz[100005],dfn[100005],top[100005],zson[100005],id[100005],cnt=0;
ll siz=0,L[505],R[505],bel[100005];
vector<ll> G[100005];
struct trie{
    ll ch[90005][2],tot=1;
    void insert(ll x){
        ll u=1;
        for(ll i=29;i>=0;i--){
            ll p=(x>>i)&1;
            if(!ch[u][p]) ch[u][p]=++tot;
            u=ch[u][p];
        }
    }
    ll query(ll x){
        ll u=1,res=0;
        for(ll i=29;i>=0;i--){
            ll p=(x>>i)&1;
            if(ch[u][p^1]) res+=1ll<<i,u=ch[u][p^1];
            else u=ch[u][p];
        }
        return res;
    }
}tr[35];
void dfs1(ll u,ll fa){
    f[u]=fa,dep[u]=dep[fa]+1,sz[u]=1;
    for(auto v:G[u]){
        if(v==fa) continue;
        dfs1(v,u),sz[u]+=sz[v];
        if(sz[v]>sz[zson[u]]) zson[u]=v;
    }
}
void dfs2(ll u,ll fa,ll x){
    top[u]=x,dfn[u]=++cnt,id[cnt]=u;
    if(zson[u]) dfs2(zson[u],u,x);
    for(auto v:G[u]){
        if(v==fa||v==zson[u]) continue;
        dfs2(v,u,v);
    }
}
ll qry(ll x,ll y,ll z){
    ll res=0;
    if(bel[x]==bel[y]){
        for(ll i=x;i<=y;i++) res=max(res,a[id[i]]^z);
        return res;
    }
    for(ll i=x;i<=R[bel[x]];i++) res=max(res,a[id[i]]^z);
    for(ll i=bel[x]+1;i<bel[y];i++) res=max(res,tr[i].query(z));
    for(ll i=L[bel[y]];i<=y;i++) res=max(res,a[id[i]]^z);
    return res;
}
ll query(ll x,ll y,ll z){
    ll res=0;
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        res=max(res,qry(dfn[top[x]],dfn[x],z));
        x=f[top[x]];
    }
    if(dep[x]>dep[y]) swap(x,y);
    res=max(res,qry(dfn[x],dfn[y],z));
    return res;
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>q,siz=(n-1)/B+1;
    for(ll i=1;i<=n;i++) cin>>a[i];
    for(ll i=1;i<n;i++){
        ll u,v;cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    dfs1(1,0),dfs2(1,0,1);
    for(ll i=1;i<=n;i++) bel[i]=(i-1)/B+1;
    for(ll i=1;i<=siz;i++) L[i]=(i-1)*B+1,R[i]=min(i*B,n);
    for(ll i=1;i<=n;i++) tr[bel[i]].insert(a[id[i]]);
    while(q--){
        ll opt;cin>>opt;
        if(opt==1){
            ll u,x;cin>>u>>x;
            cout<<qry(dfn[u],dfn[u]+sz[u]-1,x)<<endl;
        }else{
            ll u,v,x;cin>>u>>v>>x;
            cout<<query(u,v,x)<<endl;
        }
    }
}
```
