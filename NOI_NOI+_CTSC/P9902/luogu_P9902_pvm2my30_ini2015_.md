## P9902 模拟最大流

交一篇状态设计不一样的题解~

首先最大流转最小割是显然的，之后考虑最小割的定义：

将点集 $V$ 划分为 $S,T$ 且 $1\in S,n\in T$，则 $maxflow = c(S,T)_{\min}=\sum_{u\in S,v\in T}c_{u,v}$，由于 $|u-v|\le 7$，那么对于 $i$ ， $[1,i-k-1]$ 的划分对其无影响，具有无后效性，考虑状压 dp 。

设 $dp[i][j]$ 为考虑到第 $i$ 位，第 $[i-k,i-1]$ 为在 $T$ 集的情况为 $j$ 的时候最小代价，那么转移方程就很容易了，枚举第 $i$ 位选择 $S$ 还是 $T$ ，计算代价即可。

代码很好写，注意的是最小割中只包含 $S\to T$ 的贡献，$T \to S$ 的贡献是不计算的，如果算上这部分的贡献的话就会喜提 90 pts 。

coding:
```
const int N=8e4+5,M=130,INF=1e9;
int n,m,k,s;
vector<PII> e[N]; 
int dp[N][M];
inline void chkmin(int& a,int b){if(a>b)a=b;}
int main(){
	n=read(),m=read(),k=read(),s=1<<k;
	for(int i=1;i<=m;i++){
		int u=read(),v=read(),w=read();
		if(u!=v)e[v].push_back(mkp(u,w)); 
	}
	for(int j=0;j<s;j++)dp[0][j]=0;
	for(int i=1;i<=n;i++){
		for(int j=0;j<s;j++)dp[i][j]=INF;
		if(i!=n)for(int j=0;j<s;j++)chkmin(dp[i][(j<<1)%s],dp[i-1][j]);  //  分到 S 集 
		if(i!=1){	//  分到 T 集 
			for(int j=0;j<s;j++){
				int cost=0; for(auto v:e[i])if(!(j>>(i-v.first-1)&1))cost+=v.second; // S -> T 会产生代价 
				chkmin(dp[i][(j<<1)%s+1],dp[i-1][j]+cost);
			}
		}
	}
	int ans=INF;
	for(int j=0;j<s;j++)chkmin(ans,dp[n][j]);
	cout<<ans<<endl;
	return 0;
}
```
