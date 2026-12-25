# P16186 [LBA-OI R1 C] 策定乾坤 题解

出题人题解。

![](https://cdn.luogu.com.cn/upload/image_hosting/4q2sczy9.png)

~~出题人刚开始算的也是这个答案来着。~~

## 题意

不可简化，简化题意后少了一步转换，难度略减。

## 思路

### 1. 题意转化

题目是在删边，要求保留的边集满足所给条件。

考虑刻画最优假设的条件，什么情况下最优假设才能满足条件：

考虑刻画选择赢家这一操作，不妨理解为给边定向。

显然如果某个连通块是一棵树那么不行，又由于 $n$ 个点 $n$ 条边，不难想到基环树森林。

证明也是简单的：树边向儿子定向，环边两个方向任意即可。

因此题目转化为如下问题：给定环不共点的仙人掌，求断边断成基环树森林的方案数。

### 2. 做法

对于这种复杂的东西，组合数学不太能做，考虑 dp。

仙人掌上的 dp 可以拆分为以下两个步骤：考虑缩点后树形 dp，每个缩完后的大点内部使用环 dp 来合并。

用人话就是，**树 dp 给出子树答案，环 dp 合并子树的结果后，给到当前的大点的父亲节点**。

由于是考虑断边，dp 的方式显然就是考虑一条边是否断开。

- 树 dp 大概是：设 $f_{u,0/1}$ 表示 $u$ 所在连通块内有 $0/1$ 个环。

- 环 dp 的方式很多，出题人和验题人的好像不太一样。给出我的状态吧：设 $g_{u,0/1,0/1}$ 表示环上第 $u$ 个节点所在连通块内有 $0/1$ 个环，当前是否断过边。

  至于为什么要记是否断过边，看后面分类方式和贡献方式。

  ~~当然可能存在其他的环 dp 方式，反正都不简单。~~

转移思路是简单的，~~只不过很难写罢了~~。

:::info[验题人要我补充环 dp 分类方式和贡献方式，那我就说一嘴吧。]

分类方式大概是这样的：枚举第一条边断不断，再枚举环 dp 的第一个连通块的环个数。

~~转移就不说了，如果要写的话就得长篇大论了。~~

贡献方式是这样的：第一条边断的情况是简单的，考虑第一条边不断的情况。此时应该是第一个连通块环个数加上最后一个连通块环个数总和为 $1$ 的贡献到 $f_1$，总和为 $0$ 的贡献到 $f_0$。

这也是为啥我要记录当前是否断过边，不然转移不了啊。。。

:::

然后由于环过大，先把二度点缩掉然后再做即可。

然后就做完了，时间复杂度 $O(n\log n)$，瓶颈在排序。

## STD

代码内容可能与上述表述略有差异，仅供参考。

出题人的码力过于弱了，写了 2k+，场上被很多人用简单写法爆完了。

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
int in()
{
	int k=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=2e6+10,mod=998244353;
int n,a[N],t[N];
vector<int>id[N],cnt[N],ID[N];
struct node{int i,v,j;};vector<node>e[N];
void input()
{
	n=in();
	for(int i=1;i<=n;i++)a[i]=in();
	for(int u=2;u<=n;u++)
	{
		int v=in(),i=in(),j=in();
		e[v].push_back({j,u,i}),id[u].push_back(i),id[v].push_back(j);
	}
	if(n==1)out(1),exit(0);
}
void dfs(int u,int x){t[u]=x;for(auto k:e[u])dfs(k.v,k.j);}
void init()
{
	for(int i=1;i<=n;i++)
	{
		sort(id[i].begin(),id[i].end());
		id[i].erase(unique(id[i].begin(),id[i].end()),id[i].end());
		cnt[i].resize(id[i].size());
		cnt[i][0]=a[i]-id[i].back()+id[i][0];
		for(int j=1;j<(int)id[i].size();j++)cnt[i][j]=id[i][j]-id[i][j-1];
	}
	dfs(1,id[1][0]);
	for(int i=1;i<=n;i++)
	{
		vector<int>tmp1,tmp2;ID[i]=id[i];
		int p=lower_bound(id[i].begin(),id[i].end(),t[i])-id[i].begin();
		for(int j=p+1;j<(int)id[i].size();j++)tmp1.push_back(cnt[i][j]),tmp2.push_back(id[i][j]);
		for(int j=0;j<=p;j++)tmp1.push_back(cnt[i][j]),tmp2.push_back(id[i][j]);
		cnt[i]=tmp1,id[i]=tmp2;
		for(int j=0;j<(int)id[i].size();j++)id[i][j]=lower_bound(ID[i].begin(),ID[i].end(),id[i][j])-ID[i].begin();
	}
}
int f[N][2],ff[2][2],g[N][2];
void solve(int u,int tp)
{
	for(int i=0;i<(int)id[u].size()-1;i++)
	{
		int s00=ff[0][0],s01=ff[0][1],s10=ff[1][0],s11=ff[1][1];
		int v=id[u][i],s=cnt[u][i],k=tp?(s11+s10):(s11+s00);
		ff[0][0]=1ll*f[v][0]*s00%mod;
		ff[1][0]=(1ll*s00*f[v][1]%mod+1ll*s10*f[v][0]%mod)%mod;
		ff[0][1]=(1ll*s01*f[v][0]%mod+1ll*k*f[v][0]%mod*s%mod)%mod;
		ff[1][1]=((1ll*s11*f[v][0]%mod+1ll*s01*f[v][1]%mod)%mod+1ll*k*f[v][1]%mod*s%mod)%mod;
	}
}
void dp(int u)
{
	for(auto k:e[u])dp(k.v);
	for(int p:id[u])f[p][0]=1,f[p][1]=0;
	for(auto k:e[u])
	{
		int v=k.v,p=lower_bound(ID[u].begin(),ID[u].end(),k.i)-ID[u].begin();
		f[p][1]=(1ll*(g[v][0]+g[v][1])*f[p][1]%mod+1ll*g[v][1]*f[p][0]%mod)%mod;
		f[p][0]=1ll*(g[v][0]+g[v][1])*f[p][0]%mod;
	}
	int o0=f[id[u].back()][0],o1=f[id[u].back()][1];
	ff[0][0]=1ll*cnt[u].back()*o0%mod,ff[1][0]=1ll*cnt[u].back()*o1%mod,ff[1][1]=ff[0][1]=0;
	solve(u,1),g[u][1]=(0ll+g[u][1]+ff[1][0]+ff[1][1])%mod;
	ff[0][0]=1ll*cnt[u].back()*o0%mod,ff[1][0]=1ll*cnt[u].back()*o1%mod,ff[1][1]=ff[0][1]=0;
	solve(u,0),g[u][0]=(0ll+g[u][0]+ff[0][0]+ff[1][1])%mod;
	ff[0][0]=o0,ff[1][0]=o1,ff[1][1]=ff[0][1]=0;
	solve(u,1),g[u][1]=(0ll+g[u][1]+ff[0][0]+ff[0][1])%mod;
	ff[0][0]=o0,ff[1][0]=o1,ff[1][1]=ff[0][1]=0;
	solve(u,0),g[u][1]=(g[u][1]+ff[1][1])%mod,g[u][0]=(g[u][0]+ff[0][1])%mod;
}
int main(){input(),init(),dp(1),out(g[1][1]);return 0;}
```
