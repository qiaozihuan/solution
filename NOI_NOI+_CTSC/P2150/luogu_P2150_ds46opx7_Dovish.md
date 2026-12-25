~~笔者瞪了一天不会最简单的状压 DP，红温之后开始暴力出奇迹，没想到真有奇效~~。

分享一篇 $O((n+p2^k)B(k+1))$ 的做法，其中 $p$ 是质因数个数，$B$ 是贝尔数，也就是集合划分数量，$k$ 是 $\le \sqrt n$ 的质因数个数，本题最大为 $8$。
## 思路
枚举一个子集，这个子集是我们两个集合最终会选择的元素的并集，现在考虑将每个元素分配给两个集合的方案。

容易发现，题意如当是说：若两个数不互质，则两个数属于同一个集合。

所以直接对着当前选取出来的集合 $S$ 的两两元素之间合并，答案就是2的连通块次幂。

考虑不互质的定义是存在质因数的非空交集，并且此类题在质因数上做文章一般会比较有前途。所以将上述过程转化为：对于一个集合 $S$ 的每一个元素，设其质因数构成的集合是 $P$，将 $P$ 内元素合并在一起。

记存在一个数是当前连通块内某个质因数的倍数的连通块数为 $c$，最终答案是 $2^c$。(注意如果一个质因数没有出现过，那么这个连通块是不做贡献的。)

此时问题是一个非常优雅的和积式，感觉非常可以 DP 了！

所以我们可以设 $f_{i,S}$ 表示前 $i$ 个数，此时前 $8$ 个质因数的合并的情况为 $S$。后者状态数是不超过 $B(9)=21147$ 的。

考虑将数分为两类，一类是只含 $\le \sqrt n$ 的质因数的，另一类是含 $>\sqrt n$ 的质因数的。

考虑首先加入第一类数。计算贡献，直接 DP 即可，复杂度 $O(B(k+1)n)$（$k+1$ 是因为还要存一个标记记录这个质因数是否存在）。

对于具有相同 $>\sqrt n$ 的质因数的数我们归为一类，在此前的DP状态上处理。

对于一类：

如果一个都不选，显然不用考虑什么。

否则，我们可以求出对于 $2^8$ 种小质数的选取情况的各自数量。

如果选择了至少一个小质因数，那么直接在原先的 8 个点上合并。否则说明我们单独选择了一个质数，方案权值乘 2。

这么做的正确性是当前这个大质因数的贡献在之前之后都不会被影响到。

复杂度 $O(2^k\sqrt n+pB(k+1)2^k)$，精细实现可以做到更优，但是本身代码就很难写了，能过就行，笔者就没有进一步优化了。
## code

一些实现细节在注释里边。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define per(i,a,b) for(int i=(a);i>=(b);--i)
#define edge(i,u) for(int i=head[u];i;i=e[i].next)
#define lc (u<<1)
#define rc (u<<1|1)
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
#define fst first
#define sed second
#define Max(a,b) (a=max(a,b))
#define Min(a,b) (a=min(a,b))
using namespace std;
const int N=500+10,M=3e4+10,inf=1e9;
bool MS;int used;
int n,mod;
int qpow(int a,int b){int res=1;while(b){if(b&1)res=1ll*res*a%mod;a=1ll*a*a%mod;b>>=1;}return res;}
int inv(int a){return qpow(a,mod-2);}
inline void Mul(int&a,int b){a=1ll*a*b%mod;}
inline void Add(int&a,int b){a+=b;if(a>=mod)a-=mod;}
inline void Dec(int&a,int b){a-=b;if(a<0)a+=mod;}
inline int mul(int a,int b){return 1ll*a*b%mod;}
inline int add(int a,int b){return a+b>=mod?a+b-mod:a+b;}
inline int dec(int a,int b){return a-b<0?a-b+mod:a-b;}
unordered_map<int,int>p;//根据一个并查集的情况映射到一个数
int res;
int tr[M][256];//一个状态在 S 内部两两合并完之后的状态 
int val[M];//合并的贡献系数 
int f[N],ls[N];
int dp[N][M];
int g[M];
int cnt[N][256];
void check1()
{
	int r=0;
	rep(i,1,8)r*=10,r+=f[i];
	p[r]=++res;
	val[res]=1;
	rep(i,1,8)if(f[i]==i)val[res]*=2;
}
void dfs1(int deep)
{
	if(deep==9)
	{
		check1();
		return;
	}
	f[deep]=0;
	dfs1(deep+1);
	f[deep]=deep;
	rep(i,1,deep)
	{
		if(f[i]==i)
		{
			f[deep]=i;
			dfs1(deep+1);
			f[deep]=deep;
		}
	}
}
void check2()
{
	int now=0;
	rep(i,1,8)now*=10,now+=f[i];
	now=p[now];
	tr[now][0]=now;
	rep(i,1,255)
	{
		int r=0,minn=inf;
		rep(l,1,8)
		{
			ls[l]=f[l];
			if((i>>l-1)&1)
			{
				if(f[l])Min(minn,f[l]);
				else Min(minn,ls[l]=l);
			}
		}
		rep(l,1,8)
		if((i>>l-1)&1)
		ls[ls[l]]=minn;
		rep(l,1,8)
		{
			ls[l]=ls[ls[l]];
			r*=10,r+=ls[l];
		}
		tr[now][i]=p[r];
	}
}//预处理转移，实际上精细实现可以做到更优
void dfs2(int deep){
	if(deep==9)
	{
		check2();
		return;
	}
	f[deep]=0;
	dfs2(deep+1);
	f[deep]=deep;
	rep(i,1,deep)
	{
		if(f[i]==i)
		{
			f[deep]=i;
			dfs2(deep+1);
			f[deep]=deep;
		}
	}
}
bitset<N>bit[N];
bool tag[N],Big[N];
int pr[N],res_prime;
int dit[N];//这个数的小质因数的状压表达 
void init(){
	dfs1(1);
	dfs2(1);
	rep(i,2,N-1)
	{
		if(!tag[i])pr[++res_prime]=i;
		rep(j,1,res_prime)
		{
			if(i*pr[j]>=N)break;
			tag[i*pr[j]]=1;
			if(i%pr[j]==0)
			break;
		}
	}
	rep(i,1,res_prime)
	{
		int now=pr[i];
		while(now<N)
		{
			bit[now][i]=1;
			Big[now]=(i>8);
			now+=pr[i];
		}
	}
	rep(i,2,N-1)
	{
		rep(j,1,8)
		if(bit[i][j])
		dit[i]|=(1<<j-1);
	}
}
bool MT;
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	rep(i,1,8)f[i]=i;
	init();
	cin>>n>>mod;
	int c=0;
	dp[0][1]=1;
	rep(i,2,n)
	{
		if(Big[i])continue;
		c++;
		rep(u,1,res)
		if(dp[c-1][u])
		{
			Add(dp[c][tr[u][dit[i]]],dp[c-1][u]);//选这个数 
			Add(dp[c][u],dp[c-1][u]);//不选这个数 
		}
	}
	cnt[1][0]=1;
	rep(i,1,(n/23)-1)
	rep(j,0,(1<<8)-1)
	{
		cnt[i+1][j]+=cnt[i][j];
		cnt[i+1][j|dit[i+1]]+=cnt[i][j];
	}
	rep(prime,9,res_prime)
	{
		if(pr[prime]>n)break;
		rep(i,1,res)g[i]=dp[c][i];
		int lim=n/pr[prime];
		c++;
		rep(j,0,(1<<8)-1)
		if(cnt[lim][j])
		rep(i,1,res)
		Add(dp[c][tr[i][j]],1ll*dp[c-1][i]*cnt[lim][j]%mod);
		rep(i,1,res)
		Mul(dp[c][i],2);//由于我们没有考虑 pr[prime] 这个数，所以方案乘2
		rep(i,1,res)
		Add(dp[c][i],g[i]);//由于我们计算单独只选一个 pr[prime] 时贡献*2，而上边又恰好计算了一次这样的情况，所以这里算一次。
	}
	int ans=0;
	rep(i,1,res)
	Add(ans,1ll*dp[c][i]*val[i]%mod);
	cout<<ans<<'\n';
	cerr<<"Memory:"<<(&MS-&MT)/1048576.0<<"MB Time:"<<clock()/1000.0<<"s\n";
}
```
