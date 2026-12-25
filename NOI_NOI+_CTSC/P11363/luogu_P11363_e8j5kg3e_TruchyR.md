赛时似乎打出来了的样子。

下文称关键边为起始边，设 $d_i$ 为点 $i$ 的度数。

## 第一步
先考虑 $k=1$ 的情况。

思考这个深搜的过程，对于每个点连出的 $d_i$ 条边，它们见一定是有连边的。

由于 dfs 树的优良性质，把这 $d_i$ 条边连起来后一定是条链。

规定了一个起始边后每个点连出的边中作为链起点的边是固定的，其余的边连接顺序可以随意安排。

答案即 $\prod_{i=1}^{n} (d_i-1)!$。  

## 第二步
当起始点变多后直接把这个答案乘上 $k$ 显然是错误的，我们要减去重复的方案。

先设 $f_i$ 表示钦定了 $i$ 条边后满足同时可以以这 $i$ 条边作为起始边的 dfs 树的方案数，最终答案就是 $\sum_{i=1}^{k} (-1)^{i-1}f_i$。  

考虑一个方案满足同时以多条边作为起始边需要满足什么条件。

根据第一步的推导，一个点连出的 $d_i$ 条边连起来后一定是链。

那么链只有两个端点，那么从那些起始边深搜过来一定也只能是两个方向来的。  

由此，条件就是**这些边都在一条链上**。

考虑找到一条链满足第一条边和最后一条边都是关键边。

对于链中间的点，确定了两个作为链起点或终点的边，所以贡献会变为 $(d_i-2)!$，也就是相比于原来除以了 $d-1$。  

假如这么算出的方案数为 $w$，这条链上一共有 $l$ 个关键边，那么对于 $f_i$ 的贡献就是 $C_{l-2}^{i-2}\times w$。

这里第一条边和最后一条边一定要选上，这样才不会算多。  

这样做下去应该可以做到 $O(n^{2}k)$ 或者 $O(nk)$。

## 第三步
考虑上一步算出的贡献对总答案造成的贡献。

代入前文的式子可得到 $(-1)^{i-2}C_{l-2}^{i-2}\times w$。

根据组合数的一个性质我们发现一个重要的事实，所有 $l\geq 3$ 的链对答案都是没有贡献的。

所以我们算 $l=2$ 的链对答案的贡献即可。

对于怎么快速的算出来，可以断开每条关键边，然后对于每棵树进行换根 dp。

注意预处理逆元即可，时间复杂度是 $O(Tn)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define MX 100005
#define GP pair<int,int>
#define MP make_pair
using namespace std;int read();
const int mod=1000000007;
GP e[MX];vector<int> v[MX],g[MX];
int n,k,d[MX],fa[MX],w[MX],kid[MX];
int frc[MX],inv[MX],cnt,ans,cal[MX];
void init(int o){
	frc[0]=frc[1]=inv[0]=inv[1]=1;
	for(int i=2;i<=o;i++){
		frc[i]=frc[i-1]*i%mod;
		inv[i]=inv[i-(mod%i)]*(mod/i+1)%mod;
	}
}
void dfs(int t){
	cal[t]=w[t];kid[t]=1;
	for(auto i:g[t]){
		if(fa[t]==i) continue;
		fa[i]=t;dfs(i);
		cal[t]=(cal[t]+cal[i])%mod;
	}cal[t]=cal[t]*d[t]%mod;
}
void Solve(int t,int bs){
	int ww=w[t]*(cal[t]+bs+mod-d[t])%mod;
	ans=(ans+mod-ww)%mod;
	//cout<<t<<' '<<ww<<'\n';
	for(auto i:g[t]){
		if(fa[t]==i) continue;
		int upd=(cal[t]+mod-(d[t]*cal[i]%mod))%mod;
		Solve(i,d[i]*(bs+upd)%mod);
	}
}
void solve(int t){
	fa[t]=0;
	dfs(t);Solve(t,0);
}
signed main(){
	//freopen("traverse.in","r",stdin);
	//freopen("traverse.out","w",stdout);
	init(MX-5);
	int C=read();int T=read();while(T--){
		n=read();k=read();
		for(int i=1;i<=n;i++){
			v[i].clear();g[i].clear();
			d[i]=w[i]=kid[i]=0;
		}
		for(int i=1;i<n;i++){
			int x=read();int y=read();
			e[i]=MP(x,y);d[x]++;d[y]++;
			v[x].push_back(y);
			v[y].push_back(x);
		}
		cnt=1,ans=k*2;
		for(int i=1;i<=n;i++){
			cnt=cnt*frc[d[i]-1]%mod;
			d[i]=inv[d[i]-1];
		}
		for(int i=1;i<=k;i++){
			int x=read();
			w[e[x].first]++;
			w[e[x].second]++;
			kid[x]=1;
		}
		for(int i=1;i<n;i++){
			if(kid[i]){kid[i]=0;continue;}
			int x=e[i].first,y=e[i].second;
			g[x].push_back(y);
			g[y].push_back(x);
		}
		for(int i=1;i<=n;i++){
			if(kid[i]) continue;
			solve(i);
		}
		//printf("%lld %lld / ",cnt,ans);
		cnt=cnt*ans%mod;
		cnt=cnt*500000004%mod;
		printf("%lld\n",cnt);	
	}
	return 0;
}
int read(){
	int Ca=0,Cf=1;char Cr=' ';
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-Cf;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```
