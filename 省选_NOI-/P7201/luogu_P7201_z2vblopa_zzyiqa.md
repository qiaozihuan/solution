# P7201

## 题目分析：

两个人会互相分享，很明显可以视作两个人之间有一条边，而不会再次分享到同一个人，显然这个图是一个有向无环图，即一棵树，从而考虑树形 DP。

## 题目思路：

首先来定义**状态**：

看一眼数据，$n\le1000$，于是很容易想到一个相当常用的状态：定义 $dp_{i,j}$ 在  $i$ 的子树内选了 $j$ 个人参加派对的最小花费。~~然后扣了很久没写出来~~ ，于是考虑加状态，重新定义：$dp_{i,j,0/1}$ 表示在 $i$ 的子树内选了 $j$ 个人参加派对，且第 $i$ 个人是否参加（$0$ 表示参加，$1$ 反之）的最小花费。

考虑如何**转移**：

枚举 $x$ 的儿子 $y$，则 $dp_{i,j,0}$ 的转移相当显然,枚举 $y$ 的子树内选了几个，和原来的**不选** $x$ 的最优解并在一起就可以了，如下式：

$$dp_{x,i,0}=\min_{j=1}^{j\le\min(si[y],i)}dp_{x,i-j,0}+\max(dp_{y,j,1},dp_{y,j,0})$$ 

 显然的，$dp_{x,j,1}$ 也具有性质相同的转移：

$$dp_{x,i,1}=\min_{j=1}^{j\le\min(si[y],i)}dp_{x,i-j,1}+\max(dp_{y,j,1},dp_{y,j,0})$$

接下来考虑让 $dp_{x,i,1}$ 自己增加要选的点：

首先，考虑 $x$ 和 $y$ 本来都不选，现在要选的情况，很明显，即两种情况下的 $dp$ 再加上选两个人的代价，即加上 $d_{x}$ 与 $d_{y}$，只需要注意一下两者选的人数都需要减一（其实很明显，因为要选上 $x$ 和 $y$ 了）,写出来就是：

$$dp_{x,i,1}=\min_{j=1}^{j\le\min(si[y],i)}dp_{x,i-j-1,0}+dp_{y,j-1,0}+d_{x}+d_{y}$$

其次，考虑 $x$ 本来选了，但是 $y$ 没选的情况，实际上直接就是在 $y$ 不选的 $dp$ 加上 $d_y$，同样的，注意人数减一，转移如下：

$$dp_{x,i,1}=\min_{j=1}^{j\le\min(si[y],i)}dp_{x,i-j,1}+dp_{y,j-1,0}+d_{y}$$

最后，考虑 $x$ 本来没选，但是 $y$ 选了的情况，同第二种，实际上直接加上 $d_x$ 即可，转移如下：

$$dp_{x,i,1}=\min_{j=1}^{j\le\min(si[y],i)}dp_{x,i-j-1,0}+dp_{y,j,1}+d_{x}$$

本题~~本蒟蒻认为~~的**坑点**来了！这个图可能不连通！于是需要我们开一个 $sum$ 数组来记录在选多少人时的最大答案。

最后根据 $sum$ 数组二分一下答案即可。

## AC Code：

```cpp
#include<bits/stdc++.h>
#include<vector>
#define ll long long//十年 oi 一场空，不开 long long 见祖宗
//友情简介：下文只要输 ll 就是 long long 
using namespace std;
const ll N=1005;
ll n,m,d[N],st=1,dp[N][N][2],si[N],q,sum[N];
vector<ll> v[N];
bool vis[N];
void dfs(ll x){
	si[x]=1,dp[x][0][0]=0;//初始化 
	vis[x]=true;
	for(ll to=0;to<v[x].size();to++){
		ll y=v[x][to];//找儿子 
		if(vis[y]==true) continue;
		dfs(y);
		si[x]+=si[y]; 
		for(ll i=si[x];i!=0;i--){//枚举 x 一共选几个 
			for(ll j=min(si[y],i);j>=0;j--){//枚举 y 选了几个 
				ll now=min(dp[y][j][0],dp[y][j][1]);//提前求出哪一个更小，在下面直接用 
				dp[x][i][0]=min(dp[x][i][0],dp[x][i-j][0]+now);
				dp[x][i][1]=min(dp[x][i][1],dp[x][i-j][1]+now);
				if(i>=j)//很明显 i-j-1 要大于等 0 啊喂 
					dp[x][i][1]=min(dp[x][i][1],dp[x][i-j-1][0]+dp[y][j][1]+d[x]);
				if(j>0)//很明显 j-1 也要大于等于 0 啊喂 
					dp[x][i][1]=min(dp[x][i][1],dp[x][i-j][1]+dp[y][j-1][0]+d[y]);
				if(i>=j && j>0)//很明显 i-j 和 j 都要大于零啊喂 
					dp[x][i][1]=min(dp[x][i][1],dp[x][i-j-1][0]+dp[y][j-1][0]+d[x]+d[y]);
			}
		}
	}
}
int main(){
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(ll i=1;i<=n;i++) cin>>d[i];//输入 
	for(ll i=1,x,y;i<=m;i++){
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);//建边 
	}
	memset(dp,0x3f,sizeof(dp));
	memset(sum,0x3f,sizeof(sum));//初始化 
	sum[0]=0;//不选任何一个人当然是 0 啊 
	for(ll i=1;i<=n;i++)//枚举以谁为根 
		if(vis[i]==false){//只有没有跑过的点才考虑为根 
			dfs(i);//树形 dp 
			for(ll k=n;k>=0;k--) for(ll j=1;j<=min(si[i],k);j++)
				sum[k]=min(sum[k],sum[k-j]+min(dp[i][j][0],dp[i][j][1]));//统计答案 
		}
	cin>>q;
	for(ll i=1,x;i<=q;i++){
		cin>>x;
		cout<<upper_bound(sum+1,sum+n+1,x)-sum-1<<"\n";//二分出答案
		//友情讲解： upper_bound 是求第一个大于它的数，在这里就是大于 x 
	}
	return 0;//优雅结束+完结散花 
}
```

**感受**：是一道很好的树形 DP 练手题目，思维含量适中，码量适中，可以一写。

求过。
