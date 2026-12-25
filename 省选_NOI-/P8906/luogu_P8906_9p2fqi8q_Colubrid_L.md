## 废话时间

被 TLE 教做人了……

## 正文

### 基本思路

- $N\le 300$，$K\le 8$，操作次数 $N^2\le 90000$。
- 删边可以倒过来变为加边。从空图开始，按删除序列的逆序逐条加上边，每次加边后回答询问。
- 由于 $K$ 很小，我们把路径从中间拆开：  
  $1$ 出发恰走 $a$ 步到某个点 $x$，再从 $x$ 出发恰走 $K-a$ 步到 $N$。
- 维护两个 DP 数组：
  - $f[a][i]$：从 $1$ 出发恰走 $a$ 步到达 $i$ 的最短距离
  - $g[b][i]$：从 $i$ 出发恰走 $b$ 步到达 $N$ 的最短距离
- 初始化：没有边时 $f[0][1]=0$，$g[0][N]=0$，其余为无穷大。
- 答案即 $\min_{0\le a\le K,\ 1\le x\le N} \big( f[a][x]+g[K-a][x] \big)$。

### 加边时的更新

加入边 $(u,v)$ 权重 $w$：

- 可能会用 $f[a-1][u]+w$ 去松弛 $f[a][v]$，进而连锁松弛更深层；
- 可能会用 $w+g[b-1][v]$ 去松弛 $g[b][u]$，同样向后传播。

这本质是分层图上的 BFS/SPFA，被松弛的状态 $(step, node)$ 放入队列，逐层向外传播。

### 代码

马蜂已尽力，相信大家看得懂。

我的马蜂真的很难看吗

```cpp
// written by Colubrid_L
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define fi first
#define se second
#define mk make_pair
const int INF=1e18,N=305,K=10,M=9e4+5;
int n,k,w[N][N],f[K][N],g[K][N],ans_now=INF,ans[M],m;
vector<int> out[N],in[N];
pair<int,int> del[M];
void chk_f_ans(int a,int cur){
    if(g[k-a][cur]!=INF){
        int tmp=f[a][cur]+g[k-a][cur];
        if(tmp<ans_now) ans_now=tmp;
    }
}
void chk_g_ans(int b,int cur){
    if(f[k-b][cur]!=INF){
        int tmp=g[b][cur]+f[k-b][cur];
        if(tmp<ans_now) ans_now=tmp;
    }
}
void update_f(int u,int v,int w_uv){
    queue<pair<int,int>> q;
    for(int a=1;a<=k;a++){
        if(f[a-1][u]!=INF){
            int nd=f[a-1][u]+w_uv;
            if(nd<f[a][v]){
                f[a][v]=nd;
                chk_f_ans(a,v);
                q.push(mk(a,v));
            }
        }
    }
    while(!q.empty()){
        int a=q.front().fi,cur=q.front().se;
        q.pop();
        if(a==k) continue;
        for(int i=0;i<out[cur].size();i++){
            int nxt=out[cur][i],nd=f[a][cur]+w[cur][nxt];
            if(nd<f[a+1][nxt]){
                f[a+1][nxt]=nd;
                chk_f_ans(a+1,nxt);
                q.push(mk(a+1,nxt));
            }
        }
    }
}
void update_g(int u,int v,int w_uv){
    queue<pair<int,int>> q;
    for(int b=1;b<=k;b++){
        if(g[b-1][v]!=INF){
            int nd=w_uv+g[b-1][v];
            if(nd<g[b][u]){
                g[b][u]=nd;
                chk_g_ans(b,u);
                q.push(mk(b,u));
            }
        }
    }
    while(!q.empty()){
        int b=q.front().fi,cur=q.front().se;
        q.pop();
        if(b==k) continue;
        for(int i=0;i<in[cur].size();i++){
            int pre=in[cur][i],nd=w[pre][cur]+g[b][cur];
            if(nd<g[b+1][pre]){
                g[b+1][pre]=nd;
                chk_g_ans(b+1,pre);
                q.push(mk(b+1,pre));
            }
        }
    }
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>k,m=n*n;
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
            cin>>w[i][j];
    for(int t=0,u,v;t<m;t++)
        cin>>u>>v,del[t]=mk(u,v);
    for(int a=0;a<=k;a++)
        for(int i=1;i<=n;i++)
            f[a][i]=g[a][i]=INF;
    f[0][1]=g[0][n]=0,ans_now=INF;
    for(int x=1;x<=n;x++){
        for(int a=0;a<=k;a++){
            if(f[a][x]!=INF&&g[k-a][x]!=INF){
                int tmp=f[a][x]+g[k-a][x];
                if(tmp<ans_now) ans_now=tmp;
            }
        }
    }
    ans[m]=(ans_now==INF)?-1:ans_now;
    for(int t=m-1,u,v,w_uv;t>=0;t--){
        u=del[t].fi,v=del[t].se,w_uv=w[u][v];
        out[u].push_back(v),in[v].push_back(u);
        update_f(u,v,w_uv),update_g(u,v,w_uv);
        ans[t]=(ans_now==INF)?-1:ans_now;
    }
    for(int i=1;i<=m;i++)
        cout<<ans[i]<<'\n';
    return 0;
}
```

### 复杂度分析

- 初看加边 $N^2$ 次，每加一次传播可能扫很多点，但实际每个 $(a,node)$ 状态在整个过程中只会被真正松弛常数次（得益于 $K$ 极小），总传播次数约为 $\mathcal O(N^2\cdot K)$ 且常数非常小。

感谢阅读。
