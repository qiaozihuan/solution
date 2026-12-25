首先想想静态怎么做，这是个经典问题，考虑对树做长剖后取前 $k$ 大长链即可。

考虑换根怎么做，你发现我们完全可以在换根的过程中维护长链，具体而言，根从 $u$ 到其的一个儿子 $v$ 时，从 $v$ 子树内出发延伸到 $u$ 的长链会被砍去边 $u,v$ 的长度，然后你会把 $u$ 子树外以及除了 $v$ 以外的子树内到 $u$ 的最长链加上边 $u,v$ 的长度，所有操作可以转变为 $O(n)$ 次可重集加数删数求前 $k$ 大，由于 $k$ 固定，用一个可删对顶堆维护即可，这里我懒得写可删堆就用 multiset 代替了，时间复杂度 $O(n \log n)$。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 1e5+114;
int maxdep[maxn],son[maxn];
int cmaxdep[maxn],cson[maxn];
int n,k;
multiset<int> S1,S2;
int sum;
void ins(int u){
    if(u==0) return ;
    S1.insert(u);
    sum+=u;
    if(S1.size()>k){
        int minv=(*S1.begin());
        sum-=minv;
        S1.erase(S1.find(minv));
        S2.insert(minv);
    }
}
void del(int u){
    if(u==0) return ;
    if(S1.find(u)!=S1.end()){
        sum-=u;
        S1.erase(S1.find(u));
    }else{
        S2.erase(S2.find(u));
        return ;
    }
    if(S1.size()<k&&S2.size()>0){
        int maxv=(*S2.rbegin());
        S2.erase(S2.find(maxv));
        S1.insert(maxv);
        sum+=maxv;
    }
}
vector< pair<int,int> > E[maxn];
int ans[maxn];
void dfs1(int u,int fa){
    for(pair<int,int> nxt:E[u]){
        int v=nxt.first,w=nxt.second;
        if(v==fa) continue;
        dfs1(v,u);
        if(maxdep[v]+w>maxdep[u]){
            son[u]=v;
            maxdep[u]=maxdep[v]+w;
        }
    }
    for(pair<int,int> nxt:E[u]){
        int v=nxt.first,w=nxt.second;
        if(v==fa||v==son[u]) continue;
        if(maxdep[v]+w>cmaxdep[u]){
            cson[u]=v;
            cmaxdep[u]=maxdep[v]+w;
        }
        ins(maxdep[v]+w);
    }
}
void dfs2(int u,int fa,int wfa){//换根维护长剖
    ans[u]=sum;
    for(pair<int,int> nxt:E[u]){
        int v=nxt.first,w=nxt.second;
        if(v==fa) continue;
        del(maxdep[v]+w);
        ins(maxdep[v]);
        int mx=max(wfa,(v==son[u])?cmaxdep[u]:maxdep[u])+w;
        del(mx-w);
        ins(mx);
        dfs2(v,u,mx);
        del(mx);
        ins(mx-w);
        del(maxdep[v]);
        ins(maxdep[v]+w);
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;
    for(int i=1;i<n;i++){
        int u,v,w;
        cin>>u>>v>>w;
        E[u].push_back(make_pair(v,w));
        E[v].push_back(make_pair(u,w));
    }
    dfs1(1,0);
    ins(maxdep[1]);
    dfs2(1,0,0);
    for(int i=1;i<=n;i++) cout<<ans[i]<<'\n';
    return 0;
}
```
