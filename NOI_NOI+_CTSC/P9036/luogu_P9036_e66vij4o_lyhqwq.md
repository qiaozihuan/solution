# Solution

喵喵题。

注意到 $n-k$ 很大而 $k$ 很小，我们就可以把找独立集转化为找大小为 $k$ 的覆盖。

对于入度 $>k$ 的节点，它一定包含在覆盖里，否则与它相连的每一个节点都会被包含，与覆盖的大小为 $k$ 矛盾。

我们用一个类似拓扑的方式，把一定要选的点找出来，已经被覆盖的边删除。

剩下的边我们考虑暴捜。对于一条没有被覆盖的边，我们钦定他的两个端点是否被选择，如果所有的边都被覆盖，那么剩下的点就可以随意选择，用组合数计算答案。

这样看似是 $O(2^m)$ 的，但是我们剩余的节点的度数都 $\leq k$ ，即每选择一个节点，我们最多会覆盖 $k$ 条边。而我们最多再选择 $k$ 个结点，所以当剩余的边数 $>k^2$ 时答案为 $0$。

时间复杂度不会分析，为 $O(\text{能过})$。

# Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=100005;
const int Mod=998244353;
int _;
int n,m,k,ans;
int vis[N];
int fac[N],inv[N];
set<int> s[N];
vector<pair<int,int> > e;
int qpow(int a,int b){
    int ans=1;
    for(;b;b>>=1,a=a*a%Mod) if(b&1) ans=ans*a%Mod;
    return ans;
}
int C(int n,int m){
    if(n<m) return 0;
    return fac[n]*inv[m]%Mod*inv[n-m]%Mod;
}
void dfs(int rst,int now){
    if(now>k) return;
    int id=-1;
    for(int i=0;i<e.size();i++){
        if(vis[e[i].first]!=1&&vis[e[i].second]!=1){
            id=i;
            break;
        }
    }
    if(id==-1){
        ans=(ans+C(rst,k-now))%Mod;
        return;
    }
    int u=e[id].first,v=e[id].second;
    if(vis[u]==2&&vis[v]==2) return;
    if(vis[u]==2&&vis[v]==0) vis[v]=1,dfs(rst-1,now+1),vis[v]=0;
    if(vis[u]==0&&vis[v]==2) vis[u]=1,dfs(rst-1,now+1),vis[u]=0;
    if(vis[u]==0&&vis[v]==0){
        vis[u]=1,vis[v]=2,dfs(rst-2,now+1);
        vis[u]=2,vis[v]=1,dfs(rst-2,now+1);
        vis[u]=1,vis[v]=1,dfs(rst-2,now+2);
        vis[u]=vis[v]=0;
    }
}
signed main(){
    //freopen("P9036_110.in","r",stdin);
    //freopen("114.out","w",stdout);
    scanf("%lld",&_);
    fac[0]=1;
    for(int i=1;i<N;i++) fac[i]=fac[i-1]*i%Mod;
    for(int i=0;i<N;i++) inv[i]=qpow(fac[i],Mod-2);
    while(_--){
        scanf("%lld%lld%lld",&n,&m,&k);
        ans=0;
        for(int i=1;i<=n;i++) vis[i]=0,s[i].clear();
        e.clear();
        for(int i=1,u,v;i<=m;i++){
            scanf("%lld%lld",&u,&v);
            s[u].insert(v);
            s[v].insert(u);
        }
        int cnt=0;
        while(cnt<=k){
            int p=0;
            for(int i=1;i<=n;i++) if(s[i].size()>s[p].size()) p=i;
            if(s[p].size()<=k-cnt) break;
            vis[p]=1,++cnt;
            for(auto i:s[p]) s[i].erase(p);
            s[p].clear();
        }
        if(cnt>k){puts("0");continue;}
        for(int i=1;i<=n;i++){
            for(auto j:s[i]){
                if(j<=i) continue;
                e.push_back(make_pair(i,j));
            }
        }
        if(e.size()>k*(k-cnt)){puts("0");continue;}
        dfs(n-cnt,cnt);
        printf("%lld\n",ans);
    }
    return 0;
}

```
