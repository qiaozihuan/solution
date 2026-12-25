好写的做法！

感觉三角形很菜，所以我们把一个边长为 $k$ 的三角形，**分成两个边长为 $\lfloor\frac{k}{2}\rfloor$ 的三角形和一个边长为 $\lceil\frac{k}{2}\rceil$ 的正方形**，如下。

| $\color{EE0000}{x}$ |                     |                     |                     |                     |
| :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: |
| $\color{EE0000}{x}$ | $\color{EE0000}{x}$ |                     |                     |                     |
| $\color{66CCFF}{x}$ | $\color{66CCFF}{x}$ | $\color{66CCFF}{x}$ |                     |                     |
| $\color{66CCFF}{x}$ | $\color{66CCFF}{x}$ | $\color{66CCFF}{x}$ | $\color{00FFCC}{x}$ |                     |
| $\color{66CCFF}{x}$ | $\color{66CCFF}{x}$ | $\color{66CCFF}{x}$ | $\color{00FFCC}{x}$ | $\color{00FFCC}{x}$ |

对于 $k$，可以先计算边长为 $\lfloor\frac{k}{2}\rfloor$ 的三角形的信息再合并，这样递归下去到 $1$，一共 $\log k$ 层。

这个时候，只需要再对于每一层计算边长为 $\lceil\frac{k}{2}\rceil$ 的正方形的信息。

这里可以很好玩，就是你发现有 $|2\lceil\frac{\lfloor\frac{k}{2}\rfloor}{2}\rceil-\lceil\frac{k}{2}\rceil|\le 1$，即前一层的正方形边长的两倍和本层的正方形边长至多差一。

于是**分讨具体的差**之后，用类似**倍增合并**的方式维护一个 $v_{i,j}$，代表 $(i,j)$ 及其上方共 $k$ 个点的信息。把这个丢进单调队列就好了。

那么时间复杂度 $O(nm\log k)$，空间复杂度 $O(nm)$。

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

#define Piii pair<int,Pii>
//诡异。
using namespace std;
const int N=2e3+10;
const int V=1e6+10;
const int rp=1e6+10;

int n,m,k,l,r,t[V],len[N],b[N],p[N][N];
Pii dp[2][N][N],v[2][N][N]; Piii st[N];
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

inline Pii merge(Pii a,Pii b)//合并信息
{
	return a.fi!=b.fi?(a.fi>b.fi?a:b):(Pii){a.fi,a.se+b.se};
}

inline void add(Pii &x,Pii y) {x=merge(x,y);}

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	n=read(); m=read(); b[0]=read(); int nw=0,la=1;
	for(int i=1;i<=n;++i)
		for(int j=1;j<=m;++j)
			dp[nw][i][j]=v[nw][i][j]={p[i][j]=read(),1};//输入，k=1 的初始化
	while(b[k]>1) b[k+1]=b[k]/2,++k; reverse(b,b+k+1);//不显式地递归，所以预处理
	for(int i=0;i<=k;++i) len[i]=(b[i]+1)/2;//每层三角形边长
	for(int i=1;i<=k;++i)
	{
		swap(nw,la);//滚动数组
		memset(v[nw],0,sizeof v[nw]);
		memset(dp[nw],0,sizeof dp[nw]);
		for(int j=1;j<=m;++j)//先算这层的 v
			for(int k=1;k<=n-len[i]+1;++k)
				if(len[i-1]*2==len[i])//恰是两倍，直接合并
				{
					add(v[nw][k][j],v[la][k][j]);
					add(v[nw][k][j],v[la][k+len[i-1]][j]);
				}
				else if(len[i-1]*2+1==len[i])//还缺一个，把她合并上去即可
				{
					add(v[nw][k][j],v[la][k][j]);
					add(v[nw][k][j],v[la][k+len[i-1]][j]);
					add(v[nw][k][j],{p[k+len[i]-1][j],1});
				}
				else//多了一个，中间那个多算了，删之
				{
					add(v[nw][k][j],v[la][k][j]);
					add(v[nw][k][j],v[la][k+len[i-1]-1][j]);
					if(v[nw][k][j].fi==p[k+len[i-1]-1][j])
						--v[nw][k][j].se;
				}
		for(int j=b[i];j<=n;++j)//算这层的 dp！
		{
			l=1; r=0;
			for(int k=2-len[i];k<=m-b[i]+1;++k)
			{
				Pii nwv=v[nw][j-len[i]+1][k+len[i]-1];//第 k+len[i]-1 列
				while(l<=r&&st[l].fi<k)//单调队列，用桶维护总次数
					t[st[l].se.fi]-=st[l].se.se,++l;
				while(l<=r&&st[r].se.fi<nwv.fi)
					t[st[r].se.fi]-=st[r].se.se,--r;
				st[++r]={k+len[i]-1,nwv}; t[nwv.fi]+=nwv.se;//加入一列
				if(k<1) continue;
				add(dp[nw][j][k],{st[l].se.fi,t[st[l].se.fi]});//正方形
				add(dp[nw][j][k],dp[la][j-len[i]][k]);//三角形
				add(dp[nw][j][k],dp[la][j][k+len[i]]);//三角形
			}
			while(l<=r) t[st[r].se.fi]-=st[r].se.se,--r;//清空桶
		}
	}
	for(int i=b[k];i<=n;++i)
		for(int j=1;j<=m-b[k]+1;++j)
			cout<<dp[nw][i][j].fi<<(j<m-b[k]+1?" ":"\n");
	for(int i=b[k];i<=n;++i)
		for(int j=1;j<=m-b[k]+1;++j)
			cout<<dp[nw][i][j].se<<(j<m-b[k]+1?" ":"\n");
	return 0;
}
```

> 我们被困在了家中
>
> ：\
> 早上好 ——
>
> ：\
> 早上好
>
> ：\
> 这是早饭吗
>
> ：\
> 说不定是晚饭
>
> 就像是在反抗外面的混乱世界一样\
> 努力过着和过去一样的日常生活
:::
