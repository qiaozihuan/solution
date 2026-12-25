一开始没看到 $S_i<E_i$ 卡了好久。

---

考虑对 $Y$ 进行根号分治。设阈值为 $B$。

对于 $Y\ge B$ 的部分，每次暴力算，因为最多只有 $\frac{\sum Y}{B}$ 次这样的询问。

对于 $Y<B$ 的部分，对每个点预处理 $k$ 长路，询问扫一遍。预处理用一个堆维护入边的第 $k_i$ 长的最大值，每次把堆的最大值拿出来，再让这条入边的 $k_i$ 加一。注意同一个点即使入边不同也只能贡献一次。

不妨将 $n,q,\sum Y$ 视为同阶，则时间复杂度为 $nB\log n+\frac{nm}{B}+nB$，当 $B=\sqrt{\frac{nm}{n\log n+n}}$ 时时间复杂度取到最优，大致为 $O(n\sqrt{n \log n})$。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5,B=135,inf=1e9;
int n,m,q,dis[N][B+1],frm[N][B+1],dp[N];
bool v[N],f[N];
vector<int>G[N];
void dfs(int x){
    if(v[x]) return ;
    v[x]=1;
    memset(dis[x],-0x3f,sizeof(dis[x]));
    for(int y:G[x]) dfs(y);
    vector<int>it(G[x].size(),1);
    priority_queue<pair<int,int>>q;
    for(int i=0;i<G[x].size();i++) q.push(make_pair(dis[G[x][i]][1],i));
    int i=1;
    auto push=[&](int j){if(++it[j]<=B)q.push(make_pair(dis[G[x][j]][it[j]],j));};
    while(!q.empty()&&i<=B){
        int j=q.top().second;q.pop();
        if(f[frm[G[x][j]][it[j]]]){push(j);continue ;}
        dis[x][i]=dis[G[x][j]][it[j]]+1,frm[x][i]=frm[G[x][j]][it[j]],f[frm[x][i]]=1;
        push(j),i++;
    }
    for(int i=1;i<=B;i++) f[frm[x][i]]=0;
    for(int i=1;i<=B;i++) if(dis[x][i]<0){dis[x][i]=0,frm[x][i]=x;break ;}
}
void solve(){
    int x,k;cin>>x>>k;
    vector<int>vec(k);
    for(int &x:vec) cin>>x,f[x]=1;
    int ans=-inf;
    if(k<B){
        for(int i=1;i<=B;i++) if(!f[frm[x][i]]){ans=dis[x][i];break ;}
    }
    else {
        memset(dp,-0x3f,sizeof(dp)),dp[x]=0;
        for(int i=x;i;i--) if(dp[i]>=0) for(int j:G[i]) dp[j]=max(dp[j],dp[i]+1);
        for(int i=1;i<=x;i++) if(!f[i]) ans=max(ans,dp[i]);
    }
    cout<<(ans<=-inf?-1:ans)<<'\n';
    for(int x:vec) f[x]=0;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m>>q;
    for(int i=1;i<=m;i++){
        int u,v;cin>>u>>v;
        G[v].push_back(u);
    }
    for(int i=1;i<=n;i++) dfs(i);
    while(q--) solve();
    return 0;
}/*
*/
```
:::
