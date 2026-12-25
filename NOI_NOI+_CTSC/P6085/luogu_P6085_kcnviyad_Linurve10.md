咋没有模拟退火题解，来一发。

观察到 $n,k$ 都很小，这启示我们进行乱搞。

我们直接对经过关键边的顺序进行退火，现在我们要做的就是在边的经过顺序确定的情况下找一个最小回路，这可以通过 dp 解决。

设 $dp_{i,0/1}$ 表示正向或反向经过前 $i$ 条关键边的最短路径，$dis_{i,j}$ 表示点 $i$ 到点 $j$ 的最短路径，$x_i,y_i,w_i$ 分别表示一条正向的关键边的起点、终点和权值，则：

$$dp_{i,0}=\min(dp_{i-1,0}+dis_{y_{i-1},x_i},dp_{i-1,1}+dis_{x_{i-1},x_i})+w_i$$

$$dp_{i,1}=\min(dp_{i-1,0}+dis_{y_{i-1},y_i},dp_{i-1,1}+dis_{x_{i-1},y_i})+w_i$$

初始状态为 $dp_{1,0}=dis_{1,x_1}+w_1,dp_{1,1}=dis_{1,y_1}+w_1$。

最小回路的值即为 $\min(dp_{k,0}+dis_{y_k,1},dp_{k,1}+dis_{x_i,1})$。

然后就可以愉快的退火了。

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=105;
int n,m,k,ans=LLONG_MAX;
int dis[N][N],dp[N][2];
struct node{int x,y,w;}a[N];
int calc(){
    memset(dp,0x3f,sizeof dp);
    dp[1][0]=dis[1][a[1].x]+a[1].w;
    dp[1][1]=dis[1][a[1].y]+a[1].w;
    for(int i=2;i<=k;i++){
        dp[i][0]=min(dp[i-1][0]+dis[a[i-1].y][a[i].x],dp[i-1][1]+dis[a[i-1].x][a[i].x])+a[i].w;
        dp[i][1]=min(dp[i-1][0]+dis[a[i-1].y][a[i].y],dp[i-1][1]+dis[a[i-1].x][a[i].y])+a[i].w;
    }
    int t=min(dp[k][0]+dis[a[k].y][1],dp[k][1]+dis[a[k].x][1]);
    ans=min(ans,t);
    return t;
}
void SA(){
    double T0=1e6,Te=1e-5,Tx=0.99;
    for(;T0>Te;T0*=Tx){
        int x=rand()%k+1,y=rand()%k+1;
        int cur=calc();
        swap(a[x],a[y]);
        int nxt=calc(),d=cur-nxt;
        if(d<0&&exp(d/T0)<(double)rand()/RAND_MAX) swap(a[x],a[y]);
    }
}
signed main(){
    srand(time(0));
    scanf("%lld%lld",&n,&k);
    memset(dis,0x3f,sizeof dis);
    for(int i=1;i<=n;i++) dis[i][i]=0;
    for(int i=1;i<=k;i++){
        scanf("%lld%lld%lld",&a[i].x,&a[i].y,&a[i].w);
        dis[a[i].x][a[i].y]=dis[a[i].y][a[i].x]=a[i].w;
    }
    scanf("%lld",&m);
    for(int i=1,x,y,z;i<=m;i++){
        scanf("%lld%lld%lld",&x,&y,&z);
        dis[x][y]=dis[y][x]=min(dis[x][y],z);
    }
    for(int ii=1;ii<=n;ii++){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++) dis[i][j]=min(dis[i][j],dis[i][ii]+dis[ii][j]);
        }
    }
    while((double)clock()/CLOCKS_PER_SEC<0.97) SA();
    printf("%lld\n",ans);
    return 0;
}
```
