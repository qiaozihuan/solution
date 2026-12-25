## 前言

作为耳分解思想应用的入门题，有必要先了解一下什么是耳分解。

## 耳分解

对于一个图 $G$ 假设它的子图 $G'$ 由点集 $V'$ 组成，其中 $V'$ 中顶点序列 $x_1,x_2,x_3,......,x_{k-1},x_k$ 满足相邻两点之间有边，并且 $x_2,x_3,......,x_{k-1}$ 互不相同，其中如果 $x_1=x_k$ 那么我们称这个子图为一个耳，否则为一个开耳。

耳分解就是指如果对于一个图 $G$ 如果它设其子图序列为 $G_1,G_2,......,G_k$，其中 $G_1$ 为一个简单环或一个点，且 $G_k=G$。 对于每一个 $1 < i \le k$ 中有 $G_{i-1}$ 为 $G_i$ 的子图，且对于 $G_i-G_{i-1}$ 中剩下的图为一个耳，我们称图 $G$ 可以被耳分解，特别地，如果均为开耳，则称图 $G$ 可以被开耳分解。

耳分解形象一点就是每一次选一个环放在图上，最终还原这个图，开耳分解就是链嘛。

注意有且仅有加入的(开)耳的 $x_1,x_k$ 要在被耳分解的子图中。

一个图可以被耳分解当且仅当该图是一个边双连通图。

证明：

1. 充分性：对于初始的环或点，添加一个环，它必然还是一个边双连通图。

2. 必要性：对于一个图 $G$ 构建出的 dfs 树，设一个点 $x$ 不在已被耳分解的连通块内，但是 $fa_x$ 处于连通块内部，由于对于边 $(x,fa_x)$ 不是一条割边，所以必然存在一条非树边覆盖了这一条边，于是我们就可以得到一个耳。

显然的是如果要得到一个耳，那么这个环的边不能在已有的图中，否则就是一个开耳。

同时对于证明一个图可以被开耳分解当且仅当该图为点双连通图的证明方法是一样的。

对于有向图而言，可以被耳分解当且仅当该图为强连通图，证明方法同上。

## solution

显然状压 DP，但是如果直接冲的话会非常难写，我们考虑通过耳分解的视角做。

我们设 $f_{sit}$ 表示当前被耳分解的状态为 $sit$ 的最小花费。

~~嘟嘟嘟，转移不会。~~

其实我们还会设一个辅助数组。

咋想的呢？我们考虑上文提到的一个图是如何被耳分解的，我们将这个做法倒过来，设 $g_{sit,i,j}$ 表示当前子图状态为 $sit$ 一个开耳首尾分别是 $i,j$ 的最小花费。

为啥是开耳呢？因为对于一个开耳，将它变为一个耳可以通过枚举首尾两点的一个可以共同到达的点将其变为一个耳。

通俗一点，你就可以认为是在枚举链，并把链变为环。

然后分类讨论：

1. 我们对于一个已经被耳分解的子图我们可以新加一个点，这样就多形成了一个开耳，然后利用这个开耳转移。

2. 我们对于一个开耳，可以枚举点增加开耳长度，也可以就此闭合形成一个耳，加入答案。

3. 在上面两种情况中我们还漏了两个点的情况，这个直接 $O(n^2)$ 枚举转移即可。

最终复杂度 $O(2^n \cdot n^3)$。

## code

```cpp
#include<bits/stdc++.h>
namespace fast_IO {
#define IOSIZE 1000000
	char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
	template<typename T> inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
	template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
	template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
	inline bool read(char &s) { while (s = getchar(), isspace(s)); return true; }
	inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
	inline void print(char x) { putchar(x); }
	inline void print(char *x) { while (*x) putchar(*x++); }
	inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
	inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
	inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
	inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
	inline void print(bool b) { putchar(b+48); }
	template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
	template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
	struct Fast_IO { ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } } io;
	template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return read(b), io; }
	template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
using namespace std;
#define int long long

const int N=13;
const int inf=0x3f3f3f3f3f3f3f3f;

int f[1<<N];//对于已被耳分解的图的最小花费
int g[1<<N][N][N];//对于一个开耳的状态以及首尾的最小花费
vector<int> mp[N][N];
int n,m,t;

void init()
{
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			mp[i][j].clear();
	memset(f,0x3f,sizeof f);
	memset(g,0x3f,sizeof g);
}

int get_dis(int u,int v)
{
	if(mp[u][v].size()) return mp[u][v][0];
	else return inf;
}

signed main()
{
	cin>>t;
	while(t--)
	{
		cin>>n>>m;
		init();
		for(int i=1;i<=m;i++)
		{
			int u,v,w;
			cin>>u>>v>>w;
			mp[u][v].push_back(w);
			mp[v][u].push_back(w);
		}
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)
			{
				sort(mp[i][j].begin(),mp[i][j].end());
				if(i<j)
				{
					if(mp[i][j].size()>=2)
						f[(1<<(i-1))+(1<<(j-1))]=mp[i][j][0]+mp[i][j][1];
					g[(1<<(i-1))+(1<<(j-1))][i][j]=get_dis(i,j);
				}
			}
		for(int sit=0;sit<(1<<n);sit++)
		{
			for(int i=1;i<=n;i++)
				for(int j=1;j<=n;j++)
					for(int k=1;k<=n;k++)
						if(!(sit&(1<<(i-1)))&&(sit&(1<<(j-1)))&&(sit&(1<<(k-1))))
							g[sit|(1<<(i-1))][i][k]=min(g[sit|(1<<(i-1))][i][k],f[sit]+get_dis(i,j));
			for(int i=1;i<=n;i++)
				for(int j=1;j<=n;j++)
					for(int k=1;k<=n;k++)
						if((sit&(1<<(i-1)))&&(sit&(1<<(j-1)))&&!(sit&(1<<(k-1)))&&i!=j)
						{
							g[sit|(1<<(k-1))][k][j]=min(g[sit|(1<<(k-1))][k][j],g[sit][i][j]+get_dis(i,k));
							if(mp[i][k].size()&&mp[j][k].size())
								f[sit|(1<<(k-1))]=min(f[sit|(1<<(k-1))],min(f[sit],g[sit][i][j])+mp[i][k][0]+mp[j][k][0]);
						}
			for(int i=1;i<=n;i++)
				for(int j=1;j<=n;j++)
					if(!(sit&(1<<(i-1)))&&(sit&(1<<(j-1)))&&mp[i][j].size()>=2)
						f[sit|(1<<(i-1))]=min(f[sit|(1<<(i-1))],f[sit]+mp[i][j][0]+mp[i][j][1]);
		}
		if(f[(1<<n)-1]<inf)	cout<<f[(1<<n)-1]<<endl;
		else cout<<"impossible"<<endl;
	}
	return 0;
}
```
