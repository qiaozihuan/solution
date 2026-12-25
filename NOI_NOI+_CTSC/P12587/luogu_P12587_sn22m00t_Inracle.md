给出一个线性做法！

首先考虑把区间以任意一个最大值 $h_x$ 为界，分成两个部分。

对于右边的 $[x,r]$，每个点若有水，其水位即为它右边最高的点的高度。所以建立一个**单调不增栈**，这边的答案就是 $\sum_{i=2}^{top} (st_i-st_{i-1})h_{st_i}-\sum_{i=x+1}^{r} h_i$。

左边的 $[l,x]$ 也可以这么做（因为 $x$ 点一定没有水，所以可以重复计算），我们就有了 $O(nq)$ 做法。

然后，怎么优化。发现每次重新建栈太慢了，而每一次询问用到的栈，可以视为 $[1,r]$ 从前往后的栈的后缀，和 $[l,n]$ 从后往前的栈的后缀。所以可以从前往后、从后往前提前各建出来一棵**可持久化单调栈**，在记录栈的树上前缀和一下答案，可以做到 $O(1)$ 查询，预处理也是 $O(n)$ 的。

这个时候写一个 $O(n) - O(1)$ RMQ 找区间最大值，总时间复杂度就变成了 $O(n+q)$。（虽然代码在实现上并未使用）

关于可持久化单调栈：推荐 P15412。

可以看看代码，意外地简短。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define ll long long
#define ull unsigned long long
#define db double
#define ldb long double
#define Pii pair<int,int>
#define fi first
#define se second
#define f(x,y) fixed<<setprecision(y)<<x
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,rp,stdin),p1==p2)?EOF:*p1++)

using namespace std;
const int N=5e5+10;
const int rp=1e6+10;

int n,q,fr[20][N],dp[20][N]; ll s[N];
char buf[rp],*p1=buf,*p2=buf;

inline int read()
{
	int x=0,f=1; char c=0;
	while(!isdigit(c)) {if(c=='-') f=-1; c=gc();}
	while(isdigit(c)) x=(x<<3)+(x<<1)+(c^48),c=gc();
	return x*f;
}

inline char read_ch()
{
	char c=0;
	while((!isalpha(c))&&(!isdigit(c))) c=gc();
	return c;
}

struct sta
{
	int top,a[N],st[N]; ll dp[N];
	vector<int> vt[N];
	
	inline void dfs(int x,int f)
	{
		dp[x]=dp[f]+1ll*(x-f)*a[x];//对答案式子的第一个 \sum 求前缀和
		for(auto a:vt[x]) dfs(a,x);
	}
	
	inline void build()
	{
		for(int i=1;i<=n;++i)
		{
			while(top&&a[st[top]]<a[i]) --top;//单调栈
			vt[st[top]].push_back(i); st[++top]=i;//连边
		}
		dfs(0,0);//根节点是 0
	}
}l,r;//l 是从前往后的那个，r 是从后往前的那个

inline void rmq(vector<int> vt)//这是 O(nlogn)-O(1) RMQ，顺便找了最大值位置
{
	for(int i=1;i<=n;++i) dp[0][i]=vt[i-1],fr[0][i]=i;
	for(int i=1;i<20;++i)
		for(int j=1;j<=n-(1<<i)+1;++j)
			dp[i][j]=max(dp[i-1][j],dp[i-1][j+(1<<(i-1))]),
			fr[i][j]=dp[i][j]==dp[i-1][j]?fr[i-1][j]:fr[i-1][j+(1<<(i-1))];
}

inline int get(int l,int r)
{
	int k=__lg(r-l+1);
	return dp[k][l]>dp[k][r-(1<<k)+1]?fr[k][l]:fr[k][r-(1<<k)+1];
}

void init(vector<int> vt)
{
	n=vt.size();
	for(int i=1;i<=n;++i) l.a[i]=r.a[n-i+1]=vt[i-1];//r 的倒过来，里面就可以写得一样了
	for(int i=1;i<=n;++i) s[i]=s[i-1]+vt[i-1];
	rmq(vt); l.build(); r.build();
}

ll query(int x,int y)
{
	int nw=get(x,y);
	return l.dp[y]-l.dp[nw]+r.dp[n-x+1]-r.dp[n-nw+1]//注意 r 的下标是倒了过来的
	-s[y]+s[x-1]+s[nw]-s[nw-1];//减去答案的第二个 \sum，即 l~r 除了 x 以外的和
}
```

> ：\
> 这是…真的吗
>
> ：\
> 只是众多神话故事中的一个\
> 巨人的尸体形成了宇宙、上帝在做汤的时候形成了宇宙…\
> 这些是真的吗…当然 全都是真的\
> 既然我们永远无法接触到这个世界之外的东西\
> 那么这些既可以是童话故事…又可以是真实发生的\
> 都是一样的\
> 我们都生活在书中\
> …今天山下同学没和你在一起吗
>
> ：\
> 一直在一起 但…\
> 走散了…
>
> ：\
> 是吗…\
> …………
:::
