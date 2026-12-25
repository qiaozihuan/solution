题意：给定一棵以首都 $0$ 为根的树，每一条边通过需要一天。一个节点收到消息后，必须立即连续地向下发送消息，发送顺序由其所有未收到消息的儿子节点的一个排列决定。也就是说，如果一个节点有 $k$ 个儿子，那么这些儿子收到消息的时间必定是该节点收到时间 $t$ 后的第 $1,2,\dots,k$ 天，且每个儿子对应一个不同的偏移量。每个叶子或内部节点 $i$ 有一个期望时间 $D_i$ 和系数 $C_i$，若实际收到时间为 $t$，愤怒值为 $C_i(D_i-t)^2$。目标是分配每个内部节点的儿子访问顺序，使整棵树的总愤怒值最小。

树形动态规划。设 $dp[u][t]$ 表示节点 $u$ 在时间 $t$ 收到消息时，以 $u$ 为根的子树的最小总愤怒值。对于叶子节点，$dp[u][t]=C_u(D_u-t)^2$。对于内部节点，若其儿子个数为 $k$，儿子列表为 $v_1,\dots,v_k$，则需要将这些儿子分配给偏移量 $1,2,\dots,k$，使得代价 $\sum_{j=1}^{k} dp[v_{\pi(j)}][t+j]$ 最小，其中 $\pi$ 是一个排列。这等价于求一个最小权完美匹配。于是转移为：

$dp[u][t]=C_u(D_u-t)^2+\min_{\pi}\sum_{j=1}^{k}dp[v_{\pi(j)}][t+j]$

其中 $t+j$ 如果超过 $n$ 则视为不可达，代价为无穷大。

最小权匹配可以使用匈牙利算法求解。对于固定的节点 $u$ 和时间 $t$，构造代价矩阵 $cost[i][j]$，第 $i$ 个儿子在第 $j$ 个偏移量下的代价为 $dp[v_i][t+j]$，如果时间超出范围则设为充分大的常数。用匈牙利算法求出最小匹配值，再加上节点自身的愤怒值，就得到 $dp[u][t]$。

使用记忆化搜索计算 $dp[0][0]$。首都编号为 $0$，第一匹马从首都出发，第 $1$ 天到达第一个农庄，而 $dp[0][0]$ 表示首都时间 $0$ 的状态，其儿子收到时间恰好为 $1,2,\dots,k$。最终答案就是 $dp[0][0]$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll inf=1e15;
const int maxn=100005;
int n;
vector<vector<int>> g;
vector<ll> a,b;
vector<vector<ll>> dp;
ll hun(const vector<vector<ll>>& cst){
	int k=(int)cst.size();
	if(k==0){
		return 0;
	}
	for(int i=0;i<k;i++){
		bool allinf=1;
		for(int j=0;j<k;j++){
			if(cst[i][j]<inf/2){
				allinf=0;
				break;
			}
		}
		if(allinf){
			return inf;
		}
	}
	vector<ll> u(k+1,0),v(k+1,0);
	vector<int> p(k+1,0),way(k+1,0);
	for(int i=1;i<=k;i++){
		p[0]=i;
		int j0=0;
		vector<ll> minv(k+1,inf);
		vector<char> used(k+1,0);
		do{
			used[j0]=1;
			int i0=p[j0];
			int j1=0;
			ll dl=inf;
			for(int j=1;j<=k;j++){
				if(!used[j]){
					ll cur=cst[i0-1][j-1]-u[i0]-v[j];
					if(cur<minv[j]){
						minv[j]=cur;
						way[j]=j0;
					}
					if(minv[j]<dl){
						dl=minv[j];
						j1=j;
					}
				}
			}
			if(dl>=inf/2){
				return inf;
			}
			for(int j=0;j<=k;j++){
				if(used[j]){
					u[p[j]]+=dl;
					v[j]-=dl;
				}
				else{
					minv[j]-=dl;
				}
			}
			j0=j1;
		}while(p[j0]!=0);
		do{
			int j1=way[j0];
			p[j0]=p[j1];
			j0=j1;
		}while(j0);
	}
	return -v[0];
}
ll slv(int u,int t){
	if(t>n){
		return inf;
	}
	if(dp[u][t]!=-1){
		return dp[u][t];
	}
	if(g[u].empty()){
		ll df=b[u]-t;
		return dp[u][t]=a[u]*df*df;
	}
	int k=(int)g[u].size();
	vector<vector<ll>> ct(k,vector<ll>(k));
	for(int i=0;i<k;i++){
		int v=g[u][i];
		for(int j=0;j<k;j++){
			int nt=t+j+1;
			if(nt>n){
				ct[i][j]=inf;
			}
			else{
				ct[i][j]=slv(v,nt);
			}
		}
	}
	ll mt=hun(ct);
	if(mt>=inf/2){
		return dp[u][t]=inf;
	}
	ll df=b[u]-t;
	ll sl=a[u]*df*df;
	return dp[u][t]=sl+mt;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	g.resize(n+1);
	a.resize(n+1);
	b.resize(n+1);
	for(int i=1;i<=n;i++){
		int c,d,r;
		cin>>c>>d>>r;
		a[i]=c;
		b[i]=d;
		g[r].push_back(i);
	}
	dp.assign(n+1,vector<ll>(n+1,-1));
	cout<<slv(0,0)<<'\n';
	return 0;
}
```
:::
