这种一看就没法合并信息的静态询问，考虑扫描线，把询问挂在 $r$ 上扫描。

然后观察到当 $r$ 固定时，对于每个剧团而言，$l$ 越小其越容易退场，这是显然的，因为 $l$ 越小越可能在前面退场并且干扰其退场的队伍越少。

于是考虑在扫描到 $r$ 时对于每个剧团动态维护 $d$ 表示 $l$ 至多是多少，其才会退场，那么这个剧团就会对所有满足 $l < d$ 的询问产生贡献。

显然可以在扫描到一个 $r$ 时把 $a_r$ 取出来然后 $d_{a_r} = \max_{a_r \to u} d_u$，不过这样做是 $O(n^2)$ 的。

由于度数之和是 $O(m)$ 的，所以考虑对点的度数根号分治，对于度数小于 $B$ 的点可以暴力，对于度数大于 $B$ 的点，其不超过 $\frac{m}{B}$ 个，于是考虑在扫描完 $a_r$ 后对于 $a_r$ 连向的所有度数大于 $\frac{m}{B}$ 的点打上一个 $d_u \gets \max(d_u,tag_u)$ 的标记，注意这里并不是直接更新 $d_u$，而是只更新标记 $tag_u$，在扫描到 $u$ 时再下放标记。

于是像这样扫描线，扫描到 $a_r$ 时通过暴力更新或者下放标记的办法更新 $d_{a_r}$，并在树状树组上描述这个更新，以便于查询多少个 $d_u < l$。

时间复杂度 $O(q \log n + k \times (B + \frac{m}{B}))$，取 $B = \sqrt m$ 得到 $O(q \log n + k \sqrt m)$。

注意不管是度数大的点还是度数小的点，特判其可以直接抵达节点 $1$ 的情况。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+114;
int d[maxn],tag[maxn];
const int warma = 500;
vector<int> In[maxn];
vector<int> Out[maxn];
int tr[maxn];
int n,m,k,q;
void add(int u,int v){
    u++;
    while(u<maxn) tr[u]+=v,u+=(u&(-u));
}
int pre(int u){
    u++;
    int res=0;
    while(u>0) res+=tr[u],u-=(u&(-u));
    return res;
}
int answer[maxn],L[maxn];
vector<int> Query[maxn];
int a[maxn];
int vis[maxn];
int c;
int main(){
    //freopen("show2.in","r",stdin);
    //freopen("show2.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>c;
    cin>>n>>m>>k>>q;
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        Out[u].push_back(v);
    }
    for(int i=1;i<=n;i++){
        if(Out[i].size()>warma){
            for(int v:Out[i]) In[v].push_back(i);
        }
    }
    for(int i=1;i<=k;i++) cin>>a[i];
    for(int i=1;i<=q;i++){
        int r;
        cin>>L[i]>>r;
        Query[r].push_back(i);
    }
    for(int i=2;i<=n;i++) add(d[i],1);
    for(int i=1;i<=n;i++){
        for(int v:Out[i]){
            if(v==1) vis[i]=1;
        }
    }
    for(int r=1;r<=k;r++){
        add(d[a[r]],-1);
        if(vis[a[r]]==1) d[a[r]]=r;
        if(Out[a[r]].size()<=warma){
            for(int v:Out[a[r]]){
                if(v==1) d[a[r]]=r;
                else d[a[r]]=max(d[a[r]],d[v]);
            }
        }
        d[a[r]]=max(d[a[r]],tag[a[r]]);
        tag[a[r]]=0;
        add(d[a[r]],1);   
        for(int id:Query[r]) answer[id]=pre(L[id]-1);
        for(int v:In[a[r]]){
            tag[v]=max(tag[v],d[a[r]]);
        }
    }
    for(int i=1;i<=q;i++) cout<<answer[i]<<'\n';
    return 0;
}
```
