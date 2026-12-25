# [P9542](https://www.luogu.com.cn/problem/P9542)       

比较有意思的一个题。

看一下部分分，先想一下一个环该怎么做。发现环上因为必定有两个方向的简单路径，所以每一步相当于每个棋子任选一个方向走，考虑将棋子走到最大那条边的两端，最后答案简单计算即可。        

树的部分分有点困难，于是再思考一下环的这一档部分分有什么启发。             

对于普通的有环连通图，进行一系列操作之后，可以将所有棋子都合并到不多于两个点上，做法是简单的，将棋子都引导到环上，如果环被覆盖完了，任选一个空点，则环上可以合并空点连到环上的两侧的点的棋子，否则选环上的一个空点，即可任意操纵棋子走向合并。            

如果这个图不是二分图，所有棋子可以合并到一个点，否则按黑白染色分到两个相邻的点。接下来将棋子分到一条边的两个端点上，然后带着这两拨棋子走到最大的那条边上即可。二分图不需要分棋子，否则将黑棋子分一拨，白棋子分一拨。于是非树的问题就解决了。        

树上真的不能这样做吗？             

手玩一下发现可以使用大于二度的点来合并棋子。具体的，先将所有棋子合成连通块，这一部分是简单的，不断选有多个子树内有棋子的空点即可。        

然后随便找一个大于二度的点 $u$，将连通块引导到 $u$ 上，当 $u$ 的邻点至少有两个被覆盖的时候，向没有覆盖的那个方向引导（如果没有这个方向就随便找空点）。于是最后棋子被合并成了不多于两个点，可以套用上面的解法。           

剩下链的问题。         

直接考虑顺着 dp 了，令 $dp_{i,j,k}$ 表示点 $i$ 上包含了 $[j,k]$ 的棋子，枚举下一个位置和包含的棋子连续段。具体限制有位置不能太远，以及奇偶性要满足限制。乍一看是 $O(n^5)$ 的，但因为连续段之间的距离不能太远，所以是 $O(n^4)$ 的。           

~~丑陋的~~代码：        


```cpp
#include<bits/stdc++.h>
#define int long long
#define inf 1000000000000000000ll
using namespace std;
int n,m,k,p[50003][2],e[50003][3],rd[50003],spv,col[50003],sum[5][5],mxv,k1,k2,k3,k4,k5,k6,k7,k8,k9,perm[50003],idx,val[50003],qz[50003],dp[203][203][203];
int stk[50003],tot,prewz[503][2],pre[503][2],ans;
vector<int>E[50003];
void dfs(int now,int mk){
    if((col[now]&mk)!=0)return;
    col[now]|=mk;
    for(auto i:E[now])dfs(i,3-mk);
    return;
}
void dfs2(int now,int p){
    perm[now]=++idx;
    for(auto i:E[now])if(i!=p)dfs2(i,now);
    return;
}
bool chk(int l,int r,int v){
    if(prewz[r][v^1]-prewz[l-1][v^1]!=0)return false;
    return true;
}
int calc(int l1,int r1,int l2,int r2){return (pre[r1][0]-pre[l1-1][0])*(pre[r2][1]-pre[l2-1][1])+(pre[r1][1]-pre[l1-1][1])*(pre[r2][0]-pre[l2-1][0]);}
signed main(){
    ios::sync_with_stdio(false);
    cin>>n>>m>>k;
    for(int i=1;i<=k;i++)cin>>p[i][0]>>p[i][1];
    for(int i=1;i<=m;i++){
        cin>>e[i][0]>>e[i][1]>>e[i][2];
        rd[e[i][0]]++;
        rd[e[i][1]]++;
        E[e[i][0]].emplace_back(e[i][1]);
        E[e[i][1]].emplace_back(e[i][0]);
    }
    for(int i=1;i<=n;i++)if(rd[i]>2)spv=1;
    for(int i=1;i<=n;i++)if(rd[i]==1)k1=i;
    if(k1==0)spv=1;
    if(spv){
        dfs(1,1);
        mxv=e[1][2];
        for(int i=1;i<=m;i++)mxv=max(mxv,e[i][2]);
        for(int i=1;i<=k;i++)sum[col[p[i][0]]][p[i][1]]++;
        if(col[1]==3)cout<<mxv*sum[3][0]*sum[3][1];
        else cout<<mxv*(sum[1][0]*sum[2][1]+sum[1][1]*sum[2][0]);
        return 0;
    }
    dfs2(k1,0);
    for(int i=1;i<=k;i++)p[i][0]=perm[p[i][0]];
    for(int i=1;i<=m;i++){
        e[i][0]=perm[e[i][0]];
        e[i][1]=perm[e[i][1]];
        if(e[i][0]>e[i][1])swap(e[i][0],e[i][1]);
        val[e[i][0]]=e[i][2];
    }
    for(int i=1;i<=k;i++)qz[p[i][0]]=p[i][1]+1;
    for(int i=1;i<=n;i++)if(qz[i])stk[++tot]=i;
    for(int i=0;i<=200;i++){
        for(int j=0;j<=200;j++){
            for(int u=0;u<=200;u++)dp[i][j][u]=-inf;
        }
    }
    dp[0][0][0]=0;
    for(int i=1;i<=tot;i++){
        prewz[i][0]=prewz[i-1][0]+(stk[i]%2==0);
        prewz[i][1]=prewz[i-1][1]+(stk[i]%2==1);
        pre[i][0]=pre[i-1][0]+(qz[stk[i]]==1);
        pre[i][1]=pre[i-1][1]+(qz[stk[i]]==2);
    }
    for(int i=0;i<n;i++){
        for(int j=0;j<tot;j++){
            for(int u=j;u<tot;u++){
                for(int o=u+1;o<=tot;o++){
                    for(int wz=i+1;wz<=n;wz++){
                        if(u!=0&&wz-i>stk[u+1]-stk[u])break;
                        if(u!=0&&(!chk(u+1,o,(stk[j]-i+wz)%2)))continue;
                        if((!chk(u+1,o,0))&&(!chk(u+1,o,1)))continue;
                        if(wz!=i+1)dp[wz][u+1][o]=max(dp[wz][u+1][o],dp[i][j][u]);
                        else dp[wz][u+1][o]=max(dp[wz][u+1][o],dp[i][j][u]+calc(j,u,u+1,o)*val[i]);
                    }
                }
            }
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=tot;j++)ans=max(ans,dp[i][j][tot]);
    }
    cout<<ans;
    return 0;
}
```
