说人话，我们现在要求的是：本质不同的染色方案，两个染色方案本质相同，当且仅当它们互相同构。

直接上 Pólya 定理：$|X/G|=\frac{1}{|G|}\sum_{g\in G}k^{c(g)}$。

发现 $G$ 是一个置换群，然后 $n\le 10$，因此我们直接枚举所有可能的置换，然后检验是否合法即可。

这样连 $i$ 到 $p_i$ 的边，形成若干环，暴力算 $c(g)$ 即可。

代码非常简单：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=100010;
const int INF=0x3f3f3f3f3f3f3f3f;
const int mod=10007;
int n,m,k;
int ans;
int G[110][110];
int p[N];
int ksm(int a,int b){
	int z=1;
	while(b){
		if(b&1)z=z*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return z;
}
int inv(int x){return ksm(x,mod-2);}
bool check(){
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)if(G[i][j]^G[p[i]][p[j]])return false;
	return true;
}
int vis[N];
int calc(){
    for(int i=1;i<=n;i++)vis[i]=0;
	int c=0;
	for(int i=1;i<=n;i++){
		if(vis[i])continue;
		int u=i;
		while(!vis[u]){
			vis[u]=1;
			u=p[u];
		}
		c++;
	}
	return c;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		G[u][v]=G[v][u]=1;
	}
	int cnt=0;
	for(int i=1;i<=n;i++)p[i]=i;
	do{
		if(!check())continue;
		cnt++;
		ans=(ans+ksm(k,calc()))%mod;
	}
	while(next_permutation(p+1,p+n+1));
	cout<<ans*inv(cnt)%mod<<"\n";
	return 0;
}
/*

*/
```
