好神秘啊。

首先这个问题看着完全不能做，我们猜测大部分情况其实是平凡的。

考虑单个环，你发现几乎可以随意调整棋子位置。

考虑把棋子都聚集到边权最大的边两侧，根据环长奇偶性容易计算答案。

考虑树的部分分，我们还是希望把棋子都调整到边权最大的边两侧，考虑如下操作：选一条包含某个空点与边权最大边的极长链，先选空点再不断地依次选链两个端点即可把所有点全部吸引到链上，然后加若这条链上还挂着一个可以通向链外的点，就可以借助这个点把散落到链各处的棋子合并，最终布在边权最大的边两侧。

因此，我们可以说明假若图不是链，那么一定可以把棋子全部调整到边权最大的边的两侧，判一下是否是二分图并算贡献即可。

考虑链怎么做。

注意到棋子相对位置不改变，棋子距离只会减少，并且距离奇偶性不改变，而且产生贡献当且仅当棋子距离为极小值（也就是 $0,1$）时产生。

设计 $dp_{i,j,k}$ 表示考虑到棋子 $i$ 位于位置 $j$ 且最后一段连续的极小距离有 $k$ 个的最大值，转移系数也可以 dp 出来，暴力转移是 $O(n^4)$ 的，常数极小可以通过。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 114;
int n,m,k;
int fa[maxn<<1];
int found(int u){
    return fa[u]=(fa[u]==u?u:found(fa[u]));
}
int x[maxn],c[maxn];
int u[maxn*maxn],v[maxn*maxn],w[maxn*maxn];
vector< pair<int,int> > E[maxn];
int d[maxn];
pair<int,int> info[maxn];
int rk[maxn];//点在链上的 rk
int wei[maxn];//rk[i] rk[i+1] 的边权
int tot;
void dfs(int u,int lst){
    rk[u]=++tot;
    for(pair<int,int> now:E[u]){
        if(now.first!=lst){
            wei[rk[u]]=now.second;
            dfs(now.first,u);
        }
    }
}
int dp[maxn][maxn][maxn];//考虑到第 i 个棋子，其位于第 j 个位置上 k 个连续的 0/1 间隔
int f[maxn][maxn][2];//考虑到第 i 个棋子 j 个连续的 0/1 间隔 间隔前面的 0/1 数量
int F[maxn][maxn][2];//考虑到第 i 个棋子 j 个连续的 0/1 间隔 间隔后面的 0/1 数量
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>k;
    for(int i=1;i<=k;i++) cin>>x[i]>>c[i];
    int mxw=0;
    for(int i=1;i<=2*n;i++) fa[i]=i;
    for(int i=1;i<=m;i++){
        cin>>u[i]>>v[i]>>w[i];
        E[u[i]].push_back({v[i],w[i]});
        E[v[i]].push_back({u[i],w[i]});
        d[u[i]]++;
        d[v[i]]++;
        mxw=max(mxw,w[i]);
        fa[found(u[i]+n)]=found(v[i]);
        fa[found(v[i]+n)]=found(u[i]);
    }
    int mxd=0;
    for(int i=1;i<=n;i++) mxd=max(mxd,d[i]);
    if(m==n-1&&mxd==2){
        int root=0;
        for(int i=1;i<=n;i++){
            if(d[i]==1) root=i;
        }
        dfs(root,0);
        for(int i=1;i<=k;i++) info[i]={rk[x[i]],c[i]};
        sort(info+1,info+k+1);
        for(int i=1;i<=k;i++){
            //f[i][0][*]
            f[i][0][info[i].second]++;
            for(int j=1;j<=n;j++){
                if((info[i].first-info[i-1].first)%2==0) f[i][j][0]=f[i-1][j-1][0],f[i][j][1]+=f[i-1][j-1][1];
                f[i][j][info[i].second]++;
            }
        }
        for(int i=1;i<=k;i++){
            for(int j=1;j<=n;j++){
                if((info[i].first-info[i-1].first)%2==1) F[i][j][0]=f[i-1][j-1][0],F[i][j][1]=f[i-1][j-1][1];
                else F[i][j][0]=F[i-1][j-1][0],F[i][j][1]=F[i-1][j-1][1];
            }
        }
        for(int i=0;i<maxn;i++)
            for(int j=0;j<maxn;j++)
                for(int z=0;z<maxn;z++) dp[i][j][z]=-1e9;
        for(int i=1;i<=n;i++) dp[1][i][0]=0;
        for(int i=1;i<k;i++){
            for(int j=1;j<=n;j++){
                for(int z=0;z<=n;z++){
                    //加一个 0/1 间隔
                    int d=(info[i+1].first-info[i].first)%2;
                    if(j+d<=n&&z+1<=n){
                        //dp[i][j][z] -> dp[i+1][j+d][z+1]
                        dp[i+1][j+d][z+1]=max(dp[i+1][j+d][z+1],dp[i][j][z]+F[i+1][z+1][info[i+1].second^1]*wei[j-(d^1)]);
                    }
                    //往后推
                    //dp[i+1][j+d+2*t][0]
                    for(int t=1;j+d+2*t<=n&&d+2*t<=info[i+1].first-info[i].first;t++){
                        dp[i+1][j+d+2*t][0]=max(dp[i+1][j+d+2*t][0],dp[i][j][z]);
                    }
                }
            }
        }
        int ans=0;
        for(int j=0;j<=n;j++)
            for(int z=0;z<=n;z++) ans=max(ans,dp[k][j][z]);
        cout<<ans<<"\n";
        return 0;
    }
    for(int i=1;i<=n;i++){
        if(found(i)==found(i+n)){
            int cnt[2];
            cnt[0]=cnt[1]=0;
            for(int j=1;j<=k;j++) cnt[c[j]]++;
            cout<<mxw*cnt[0]*cnt[1]<<"\n";
            return 0;
        }
    }
    int cnt[2][2];
    cnt[0][0]=cnt[0][1]=cnt[1][0]=cnt[1][1]=0;
    int col=found(1);
    for(int i=1;i<=n;i++){
        int ty=0;
        if(found(i)==col) ty=1;
        for(int j=1;j<=k;j++){
            if(x[j]==i) cnt[ty][c[j]]++;
        }
    }
    cout<<(cnt[1][0]*cnt[0][1]+cnt[1][1]*cnt[0][0])*mxw<<"\n";
    return 0;
}
```
