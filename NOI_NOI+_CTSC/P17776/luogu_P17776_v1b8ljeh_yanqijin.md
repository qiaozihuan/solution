首杀！！

发现 $nm\le 10^5$，考虑根号分治。

首先写 $O(n^2m)$ 的暴力是简单的，直接按照题意模拟就是 $O(n^2m)$ 的。

考虑想一个 $O(m^2n)$ 或带个 $\log$ 的做法。

首先拆式子，发现如果想让复杂度多个 $m$，就要从 $x^2$ 入手。不妨考虑将其拆成 $\binom{x}{2}$ 状物，去用实际意义刻画，于是将题目中的 $g(x)$ 变成 $2A\binom{x}{2}+(A+B)x+C$。

发现 $\binom{x}{2}$ 的实际意义就是计数从 $m$ 个图选出两个使得这两个点在这两个图中同时在一个连通块中的方案数。

为了方便，可以先不考虑 $lca=u$ 的这个限制，转而维护子树内点互相的贡献，再减去儿子算出的这个值就是答案。

于是考虑 $dsu$ 去维护这种东西。

每次加点处理二次项时，就遍历 $m^2$ 个图，依次查询在这两个图中，已加入的点在与它相同的连通块的个数。处理一次项时，类似地遍历 $m$ 个图去查。用桶维护即可。

这样就是 $O(m^2n\log n)$ 的了。注意可能需要给每个点的 $m^2$ 个图的连通块预处理一个标号，方便使用桶维护。

平衡一下就是根号下 $log$ 的级别，可以通过。

（赛时代码可能实现有点差，跑的有点慢）
:::success[code]
```
#include<bits/stdc++.h>
#define mod 998244353
using namespace std;
long long n,m,a,b,c,f[100005],ans,cnt,s[100005],gg[100005],siz1[100005];
long long siz[100005],gson[100005],anss[100005];
long long summ=0;
long long g[3005][3005];
vector<long long>edge[100005];
vector<long long >ff[50];
vector<long long>h[50];
long long hh[100005*40];
unordered_map<long long,unordered_map<long long,long long> >hhh[50][50];
vector<long long>tt[100005];
long long fid(long long a){return f[a]==a?a:f[a]=fid(f[a]);}
void dfss(long long o,long long fa){
	
	s[++cnt]=o;
	for(int v:edge[o])
	{
		if(v==fa) continue;
		dfss(v,o);
	}
}
void dfs(long long o,long long fa){
	
	for(int v:edge[o])
	{
		if(v==fa) continue;
		dfs(v,o);
	}
	long long num=1,sum=g[o][o];
	gg[1]=o;
	for(int v:edge[o])
	{
		if(v==fa) continue;
		dfss(v,o);
		
		for(int j=1;j<=num;j++) for(int k=1;k<=cnt;k++) sum+=g[gg[j]][s[k]]*2;
		
		for(int j=1;j<=cnt;j++) gg[++num]=s[j];
		cnt=0;
	}
	sum%=mod;
	(ans*=sum)%=mod;
}
void add(long long o)
{
	for(int i=1;i<=m;i++) h[i][ff[i][o]]++;
	for(int v:tt[o]) hh[v]++;
}
void dfss1(long long o,long long fa,bool bz)
{
	for(int v:edge[o])
	{
		if(v==fa) continue;
		if(v==gson[o]) continue;
		dfss1(v,o,1);
	}
	if(gson[o])
	{
		dfss1(gson[o],o,0);
	}
	long long num=siz[gson[o]];
	
	
	for(int v:tt[o]) summ+=a*hh[v]%mod*4;
	for(int i=1;i<=m;i++) summ+=h[i][ff[i][o]]*(a+b)%mod*2;
	summ%=mod;
	(summ+=num*c%mod*2)%=mod;
	add(o);
	num++;
	
	for(int v:edge[o]){
		if(v==fa) continue;
		if(v==gson[o]) continue;
		dfss(v,o);
		
		for(int l=1;l<=cnt;l++)
		{
			for(int v:tt[s[l]]) summ+=a*hh[v]%mod*4;
			for(int i=1;i<=m;i++) summ+=h[i][ff[i][s[l]]]*(a+b)%mod*2;
			summ%=mod;
			(summ+=num*c%mod*2)%=mod;
			num++;
			add(s[l]);
		}
		cnt=0;
	}
	long long ss=summ;
	for(int v:edge[o]){
		if(v==fa) continue;
		(ss+=mod-anss[v])%=mod;
	}
	anss[o]=summ;
	(ans*=(ss+a*m%mod*m+b*m+c)%mod)%=mod;
	if(bz)
	{
		dfss(o,fa);
		for(int l=1;l<=cnt;l++) for(int i=1;i<=m;i++) h[i][ff[i][s[l]]]=0;
		for(int l=1;l<=cnt;l++) for(int v:tt[s[l]]) hh[v]=0;
		cnt=0;
		summ=0;
	}
}
void dfss2(long long o,long long fa)
{
	siz[o]=1;
	long long mx=0;
	for(int v:edge[o])
	{
		if(v==fa) continue;
		dfss2(v,o);
		siz[o]+=siz[v];
		if(siz[v]>mx) mx=siz[v],gson[o]=v;
	}
}
int main()
{
	read(n);read(m);read(a);read(b);read(c);
	a%=mod;a+=mod;a%=mod;b%=mod;b+=mod;b%=mod;c%=mod;c+=mod;c%=mod;
	long long k,u,v;
	for(int i=1;i<=m;i++)
	{
		for(int j=1;j<=n;j++) f[j]=j,siz1[j]=1;
		read(k);
		for(int j=1;j<=k;j++)
		{
			read(u);read(v);
			u=fid(u);v=fid(v);
			if(u==v) continue;
			if(siz1[u]>siz1[v]) swap(u,v);
			f[u]=v;
		}
		
		if(n<=3000)
		{
			for(int j=1;j<=n;j++) for(int k=j+1;k<=n;k++)
			{
				g[j][k]+=fid(j)==fid(k);
			}
		}
		else
		{
			ff[i].resize(n+5);
			for(int j=1;j<=n;j++) ff[i][j]=fid(j);
			h[i].resize(n+5);
		}
	}
	for(int i=1;i<n;i++)
	{
		read(u);read(v);
		edge[u].push_back(v);
		edge[v].push_back(u);
	}
	ans=1;
	if(n<=3000)
	{
		for(int j=1;j<=n;j++) for(int k=1;k<=n;k++) g[j][k]=max(g[j][k],g[k][j]);
		for(int j=1;j<=n;j++) g[j][j]=m;
		for(int j=1;j<=n;j++) for(int k=1;k<=n;k++)
		{
			long long xx=g[j][k];
			g[j][k]=(a*xx%mod*xx+b*xx+c)%mod;
		}
		dfs(1,0);
		write(ans); 
	}
	else
	{
		long long num=0;
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=m;j++) for(int k=j+1;k<=m;k++)
			{
				if(!hhh[j][k][ff[j][i]][ff[k][i]])hhh[j][k][ff[j][i]][ff[k][i]]=++num;
			}
		}
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=m;j++) for(int k=j+1;k<=m;k++)
			{
				tt[i].push_back(hhh[j][k][ff[j][i]][ff[k][i]]);
			}
		}
		dfss2(1,0);
		dfss1(1,0,0);
		write(ans);
	}
	return 0;
}
```
:::
