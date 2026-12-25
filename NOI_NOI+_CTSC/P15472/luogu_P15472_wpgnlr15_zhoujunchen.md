二分。

已知最小响应时间为 $mid$，从儿子往父亲贪心，维护两个值 $g_u$ 表示 $u$ 子树内最近的消防车到 $u$ 的距离，$f_u$ 表示 $u$ 子树最远的未覆盖（没有距离不大于 $mid$ 的消防车可以到）的点到 $u$ 的距离，没有则为 $-1$。

如果 $f_u+g_u \le mid$，说明能覆盖最远的未覆盖的点，$f_u=-1$。

如果 $f_u+w_u> mid$，说明父节点都超过 $mid$ 了，必须放一台车。

然后把信息合并给到父亲。

```
g[p]=min(g[p],g[u]+w[u]);
if(~f[u])f[p]=max(f[p],f[u]+w[u]);
```

然后再特判一下根节点就好了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int N=1e5+5,INF=1e18;
int n,m,fa[N],w[N],f[N],g[N],ans;
bool check(int mid){
    int cnt=0;
    for(int i=1;i<=n;i++)f[i]=0,g[i]=INF;
    for(int u=n;u>=2;u--){
        if(~f[u]&&g[u]!=INF&&g[u]+f[u]<=mid)f[u]=-1;
        int p=fa[u];
        if(~f[u]&&f[u]+w[u]>mid){
            ++cnt;
            if(cnt>m)return 0;
            g[u]=0,f[u]=-1;
        }
        g[p]=min(g[p],g[u]+w[u]);
        if(~f[u])f[p]=max(f[p],f[u]+w[u]);
    }
    if(~f[1]){
        if(g[1]!=INF&&g[1]+f[1]<=mid)f[1]=-1;
        else ++cnt;
    }
    return cnt<=m;
}
 main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=2;i<=n;i++)cin>>fa[i]>>w[i];
    int l=0,r=1e18;
    while(l<=r){
        int mid=l+r>>1;
        if(check(mid))ans=mid,r=mid-1;
        else l=mid+1;
    }
    cout<<ans;
    return 0;
}
```
