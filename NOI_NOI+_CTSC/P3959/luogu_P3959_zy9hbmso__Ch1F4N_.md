贡献不是特别好转化，我们直接考虑按照贡献定义计算，由于涉及了根到起始点的距离，我们一层层加入所有点，设 $dp_{i,S,T}$ 表示当前考虑第 $i$ 层，已经加入的点集为 $S$，深度为 $i$ 的点集合为 $T$ 的最小代价，设 $w_{S,T}$ 表示 $S$ 中每个点选一个到 $T$ 中的最小边，选出来的边的权值和，转移形如 $dp_{i,S,T} \to dp_{i+1,S \cup Z,Z} + w_{T,Z} \times (i-1)$。$w_{S,T}$ 容易在 $O(3^n \times n)$ 的时间复杂度内处理出来，问题是 $dp_{i,S,T}$ 的转移是 $O(4^n \times n)$ 的。

你发现复杂度太高是因为转移过程中对状态设下的限制太多，考虑去掉对状态的一些限制，也就是去掉状态的一些维。

注意到第 $i$ 层的点被算作第 $j$ 层（$j>i$）的点只会使得答案变劣，所以实际上不用限制新加入的第 $i$ 层的点一定要连向第 $i-1$ 层的点，允许其连向所有前面已经加入的所有点都不会使得答案更优，因此状态精简为 $dp_{i,S}$，转移变为 $dp_{i,S} \to dp_{i+1,S \cup T} + w_{T,S}$，时间复杂度 $O(3^n \times n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxv = (1<<12);
int w[maxv][maxv];//w[S][T] S 中每个点向 T 中点连边
int dp[maxv];
int f[12][maxv];//f[i][S] i 向 S 中点连边
int n,m;
const int inf = 5e7;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    for(int i=0;i<12;i++){
        for(int j=0;j<maxv;j++) f[i][j]=inf;
    }
    for(int i=0;i<maxv;i++){
        dp[i]=inf;
    }
    cin>>n>>m;
    if(n==1){
        cout<<0<<'\n';
        return 0;
    }
    for(int i=1;i<=m;i++){
        int u,v,c;
        cin>>u>>v>>c;
        u--,v--;
        f[u][1<<v]=min(f[u][1<<v],c);
        f[v][1<<u]=min(f[v][1<<u],c);
    }
    for(int i=0;i<n;i++){
        for(int v=0;v<(1<<n);v++){
            for(int p=0;p<n;p++){
                if((1<<p)&v) f[i][v]=min(f[i][v],f[i][v-(1<<p)]);
            }
        }
    }
    for(int S=0;S<(1<<n);S++){
        for(int T=(1<<n)-1-S;T>0;T=(T-1)&((1<<n)-1-S)){
            for(int i=0;i<n;i++){
                if((1<<i)&S) w[S][T]+=f[i][T];
            }            
        }
    }
    for(int S=0;S<(1<<n);S++){
        for(int T=(1<<n)-1-S;T>0;T=(T-1)&((1<<n)-1-S)) w[S][T]=min(w[S][T],inf);
    }
    for(int i=0;i<n;i++){
        dp[1<<i]=0;
    }
    int ans=inf;
    for(int p=2;p<=n;p++){
        for(int S=(1<<n)-1;S>0;S--){
            for(int T=(S-1)&S;T>0;T=(T-1)&S){
                dp[S]=min(dp[S],dp[S-T]+w[T][S-T]*(p-1));
            }          
        }
        for(int S=1;S<(1<<n);S++){
            ans=min(ans,dp[(1<<n)-1]);
        }
    }
    cout<<ans<<'\n';
    return 0;
}

```
