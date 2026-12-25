任意合法定向方案，反转所有边后一定也合法，而且两种方案的贡献和是 $m$，因此答案就是定向方案数量乘上 $\frac{m}{2}$。

不妨 $dp_{S}$ 表示将 $S$ 中的点构成的导出子图定向为 DAG 的方案，考虑每次将 DAG 中所有零度点剥去以递归到子状态，但是你发现钦定剩下的点度数大于 $0$ 不太现实，考虑一个非常牛的容斥，枚举零度点的一个非空子集 $T$ 然后 $dp_{S} \gets dp_{S} + dp_{S - T} \times (-1)^{|T|+1}$，你发现对于所有的 DAG 其零度点的每个子集都对这个 DAG 产生了一次贡献，又因为带了容斥系数所以每个 DAG 刚好就被算了一遍，对于 $T$ 的限制是将给定的有向边视作无向边后其为一个独立集，可以在 $O(n \times 2^n)$ 的时间复杂度内预处理，而 dp 的复杂度是 $O(3^n)$ 的，因此总复杂度就是 $O(n \times 2^n + 3^n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;
const int maxv = (1<<18);
int dp[maxv],pop[maxv];
int n,m;
int E[maxv];
int vis[maxv];
//#define lowbit(x) (x&(-x))
//#define bp push_back
//#define sz size
//#define cl clear
signed main(){
	cin>>n>>m;
	for(int i=1;i<(1<<n);i++) pop[i]=pop[i/2]+(i&1);
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		E[u-1]|=((1<<(v-1)));
		E[v-1]|=((1<<(u-1)));
	}
	vis[0]=1;
	for(int i=1;i<(1<<n);i++){
		for(int j=0;j<n;j++){
			if((1<<j)&i){
				if((E[j]&(i-(1<<j)))==0) vis[i]|=vis[i-(1<<j)];
			}
		}
	}
	dp[0]=1;
	for(int i=1;i<(1<<n);i++){
		for(int j=i;j;j=(j-1)&i){
			if(vis[j]==1) dp[i]=(dp[i]+dp[i-j]*(pop[j]%2==0?mod-1:1)%mod)%mod;
		}
	}
	cout<<dp[(1<<n)-1]*m%mod*((mod+1)/2)%mod<<'\n';
	return 0;
}
```
