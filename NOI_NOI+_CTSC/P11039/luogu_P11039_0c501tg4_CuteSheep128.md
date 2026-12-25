大致题意：

给定一颗有根树 $T$ 和一个点集 $S$，求有多少颗有根树 $T'$，使得点集 $S$ 中的任意一对点的最近公共祖先在这两棵树中都相同。

我们考虑我们涉及的点是 $S$ 和他们两两的 LCA，那么先把虚树建出来，假设有 $K$ 个点。

现在假定虚树的根就是我们的 $T'$ 的根。 

那考虑从虚树上加点，要么他在虚树的边上，显然不会影响答案，要么他是这些点的儿子不在边上，也不会影响答案，那么枚举多少个在边上。

假设有 $i$ 个，选出 $i$ 个点，共有 $\binom{n-K}i$ 种，接着插入，共有 $(K-1)^{\overline{i}}$ 种方法。

接着考虑剩下的 $n-K-i$ 个节点，这个相当于和那个 $K+i$
 的大块连 $n-K-i$ 条边使得联通的方案数，这个套 prufer，我们知道有 $(K+i)n^{n-K-i-1}$ 种（边界处有特判）。

最后为：

$$\sum_{i=0}^{n-m}\binom{n-K}i(K-1)^{\overline{i}}(K+i)n^{n-K-i-1}$$

还没完由于我们假定了虚树根，实际上他有可能是别节点为根，共有 $(n-K)$ 个，然后加谁都一样，所以把那个当成根加入到虚树里头，再跑一遍上面的式子即可。

代码如下：


```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353;
long long fpow(long long a,long long b){
	long long ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		b>>=1;
		a=a*a%mod;
	}
	return ans;
}long long K=0;
int n,m,fa[26][1000005],b[1000005],cnt,dfn[1000005],dep[1000005];
vector<int>vec[1000005];
bool book[1000005];
void dfs(int u){
	bool ok=book[u];
	for(int i=0;i<vec[u].size();i++){
		int v=vec[u][i];
		dfs(v);
		ok|=(book[u]&&book[v]);
		book[u]|=book[v];
		
	}
	K+=ok;
}
bool cmp(int x,int y){
	return dfn[x]<dfn[y];
}

long long fac[2000005];
long long calc(long long K,long long cnt){
	//cnt+K
	//n-K-cnt+1
	if(cnt==n-K)return 1;
	return (K+cnt)*(fpow(n,n-K-cnt-1))%mod;
}
long long calc2(long long n,long long K){
	long long ans=0;
	for(int i=0;i<=n-K;i++){
//		cout<<(fac[n-K]*fpow(fac[i]*fac[n-K-i]%mod,mod-2)%mod)*(fac[K+i-2]*fpow(fac[K-2],mod-2)%mod)%mod<<"\n";
		ans=(ans+(fac[n-K]*fpow(fac[i]*fac[n-K-i]%mod,mod-2)%mod)*(fac[K+i-2]*fpow(fac[K-2],mod-2)%mod)%mod*calc(K,i)%mod)%mod;
//	cout<<ans<<"\n";
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=2;i<=n;i++){
		cin>>fa[0][i];
		vec[fa[0][i]].push_back(i);
	}
	dep[1]=1;
	for(int i=1;i<=m;i++)cin>>b[i],book[b[i]]=1;
	dfs(1);
//	for(int i=2;i<=m;i++){
//		book[b[i]]=1;
//		book[lca(b[i],b[i-1])]=1;
//		//3 5
//	}
//	for(int i=1;i<=n;i++)cout<<book[i]<<" ";
	/*
	3 5
	   1
	 2  3
	4 5
	*/
	
	
//	for(int i=1;i<=n;i++)K+=(book[i]==1);
	fac[0]=1;
	for(int i=1;i<=n*2;i++)fac[i]=fac[i-1]*i%mod;
	long long ans=calc2(n,K);
//	cout<<K<<"\n";
//	cout<<ans<<"\n";
	if(K<n)ans=(ans+(n-K)*calc2(n,K+1)%mod)%mod;
	cout<<ans<<"\n";
}
```
