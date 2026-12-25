### T4 Džumbus

一眼树形 DP，看数据范围 $n \leq 1000$，一个经典的状态定义就出现了：
$dp_{i,j,0/1}$ 表示 $i$ 的子树中有 $j$ 个点满足条件，且 $i$ 满足/不满足条件时的最小花费。

接下来考虑如何转移，假设现在枚举到结点 $x$ 以及子节点 $y$。

首先，$dp_{x,i,0}$ 非常好转移，这没什么好说的对吧：

$
dp_{x,i,0}=\min_{j=1}^{j\leq \min(i,sz_y)} dp_{x,i-j,0}+\min(dp_{y,j,0},dp_{y,j,1})
$

对于 $dp_{x,i,1}$ 显然也有一个类似的不新增满足要求节点的转移：

$
dp_{x,i,1}=\min_{j=1}^{j\leq \min(i,sz_y)} dp_{x,i-j,1}+\min(dp_{y,j,0},dp_{y,j,1})
$

接下来我们考虑 $dp_{x,i,1}$ 要新增满足要求节点的转移：

第一种，$x$ 原本不满足要求，且 $y$ 满足要求，现在要让 $x$ 满足要求，因为 $y$ 已经满足要求了，所以加上 $d_x$ 的值就行了，转移式：

$
dp_{x,i,1}=\min_{j=1}^{j < \min(i,sz_y)} dp_{x,i-j-1,0}+dp_{y,j,1}+d_x)
$

第二种，$x$ 满足要求，且 $y$ 原本不满足要求，现在要让 $y$ 满足要求，因为 $x$ 已经满足要求了，所以加上 $d_y$ 的值就行了，转移式：

$
dp_{x,i,1}=\min_{j=1}^{j \leq \min(i,sz_y)} dp_{x,i-j,1}+dp_{y,j-1,0}+d_y)
$

第三种，$x$ 和 $y$ 都不满足要求，现在要让两个数都满足要求，将前两个转移方程结合一下就可以了。

$
dp_{x,i,1}=\min_{j=1}^{j < \min(i,sz_y)} dp_{x,i-j-1,0}+dp_{y,j-1,0}+d_x+d_y)
$

因为图有可能不连通，所以最后我们还要把每棵树的结果都整合起来，记 $s_i$ 表示要求 $i$ 个点满足要求的最小值，对于每次询问我们直接二分就可以了。

复杂度 $O(n^2+q \log n)$，代码贴在下面：
~~~cpp
#include<bits/stdc++.h>
using namespace std;
#define N 1005
#define LL long long
bool vis[N];
vector<int> v[N];
int n,m,q,d[N],sz[N];
LL sum[N],tmp[N],dp[N][N][2];
void dfs(int x){
    vis[x]=sz[x]=1,dp[x][0][0]=0;
    for(auto y:v[x]){
        if(vis[y]) continue;
        dfs(y),sz[x]+=sz[y];
        for(int i=sz[x];i>=0;i--){
            for(int j=min(sz[y],i);j>=0;j--){
                dp[x][i][0]=min(dp[x][i][0],dp[x][i-j][0]+min(dp[y][j][0],dp[y][j][1]));
                dp[x][i][1]=min(dp[x][i][1],dp[x][i-j][1]+min(dp[y][j][0],dp[y][j][1]));
                if(j>=1)    dp[x][i][1]=min(dp[x][i][1],dp[x][i-j][1]+dp[y][j-1][0]+d[y]);
                if(i-j>=1)  dp[x][i][1]=min(dp[x][i][1],dp[x][i-j-1][0]+dp[y][j][1]+d[x]);
                if(i-j>=1&&j>=1)  dp[x][i][1]=min(dp[x][i][1],dp[x][i-j-1][0]+dp[y][j-1][0]+d[x]+d[y]);
            }
        }
    }
}
int main(){
	scanf("%d%d",&n,&m);
    for(int i=1;i<=n;i++)  scanf("%d",d+i);
    for(int i=1,x,y;i<=m;i++){
        scanf("%d%d",&x,&y);
        v[x].push_back(y),v[y].push_back(x);
    }
    memset(dp,0x3f,sizeof dp);
    memset(sum,0x3f,sizeof sum),sum[0]=0;
    memset(tmp,0x3f,sizeof tmp),tmp[0]=0;
    for(int i=1;i<=n;i++){
        if(!vis[i]){
            dfs(i);
            for(int j=1;j<=sz[i];j++)
                for(int k=n;k>=j;k--)
                    sum[k]=min(sum[k],tmp[k-j]+min(dp[i][j][0],dp[i][j][1]));
            for(int j=0;j<=n;j++)  tmp[j]=sum[j];
        }
    }
    scanf("%d",&q);
    for(int i=1,x;i<=q;i++){
        scanf("%d",&x);
        printf("%d\n",upper_bound(sum+1,sum+n+1,x)-sum-1);
    }
}
~~~
