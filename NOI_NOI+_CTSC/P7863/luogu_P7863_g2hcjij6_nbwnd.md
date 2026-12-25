## solution

首先要先明确一点，给定点是没用的。

我们很难找到最小的代价，所以考虑转化最小的代价。

设 $x$ 为第一种行走方式的次数。

显然可以转化成 $n \cdot m - x$。

然后你会发现，第一种行走方式跟体力没有关系，那体力咋求？

你观察一下，体力是如何计算的。
$$
\sum_{i=1}^{m}st_i-ed_i
$$
由于有 $st_{i+1} = ed_i$ 所以上式可以变为 $st_1-ed_m$。

由此你就可以得出体力值消耗等于，在进行多次跳跃时第一次跳跃的高度与最后一次跳跃的高度的差。

所以这玩意结合第一问，它就与我们跳跃的初始点和终点有关，我们就可以做出这样的建模，一个点，如果可以跳到相邻点，那么连流量为 $1$ 代价为 $h_{u,v}-h_{u',v'}$ 的边，然后就做完了。

如何理解这种建边呢？就是说你飞上去和跳下来的路程是一样的，可以相互转化。

但是由于每个点都可以是结束点，所以都要连边，但是如果这条边同时接上源汇点就错了，所以我们还需要拆一下点。

经过这么转化该问题就变为了费用流的板子，跑一遍就行了。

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

const int N=1e6+15;
const int M=55;
const int inf=1e9;

int h[N],to[N],ne[N],fl[N],cost[N],idx=-1;
int cur[N];
int ans1,ans2;
int n,m,x,y;
int st,ed;
int dis[N],vis[N];
int height[M][M];
int stepx[5]={0,0,0,1,-1};
int stepy[5]={0,1,-1,0,0};
int cnt=0;

void add(int u,int v,int flow,int w)
{
	to[++idx]=v;
	ne[idx]=h[u];
	h[u]=idx;
	fl[idx]=flow;
	cost[idx]=w;
	swap(u,v);
	to[++idx]=v;
	ne[idx]=h[u];
	h[u]=idx;
	fl[idx]=0;
	cost[idx]=-w;
	cnt+=2;
}

bool bfs()
{
	queue<int> q;
	for(int i=1;i<=ed;i++) dis[i]=inf,cur[i]=h[i];
	dis[st]=0;
	q.push(st);
	while(!q.empty())
	{
		int u=q.front();
		q.pop();
		vis[u]=0;
		for(int i=h[u];i!=-1;i=ne[i])
		{
			int v=to[i];
			if(dis[v]>dis[u]+cost[i]&&fl[i])
			{
				dis[v]=dis[u]+cost[i];
				if(!vis[v])
					q.push(v),vis[v]=1;
			}
		}
	}
	return dis[ed]!=inf;
}

int dfs(int u,int flow)
{
	if(!flow||u==ed)
		return flow;
	int res=0;
	vis[u]=1;
	for(int &i=cur[u];i!=-1;i=ne[i])
	{
		int v=to[i];
		if(dis[v]==dis[u]+cost[i]&&fl[i]&&!vis[v])
		{
			int f=dfs(v,min(fl[i],flow));
			fl[i]-=f;
			fl[i^1]+=f;
			flow-=f;
			res+=f;
			ans2+=cost[i]*f;
			if(res==flow)
				return res;
		}
	}
	vis[u]=0;
	return res;
}

void dinic()
{
	while(bfs())
	{
		int res=dfs(st,inf);
		while(res)
		{
			ans1+=res;
			res=dfs(st,inf);
		}
	}
}

signed main()
{
	memset(h,-1,sizeof h);
	cin>>n>>m>>x>>y;
	st=n*m*2+1;
	ed=n*m*2+2;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			cin>>height[i][j];
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			for(int k=1;k<=4;k++)
			{
				int sx=i+stepx[k];
				int sy=j+stepy[k];
				if(sx>=1&&sx<=n&&sy>=1&&sy<=m&&height[i][j]>height[sx][sy])
					add((i-1)*m+j,(sx-1)*m+sy+n*m,1,height[i][j]-height[sx][sy]);
			}
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			add(st,(i-1)*m+j,1,0),add((i-1)*m+j+n*m,ed,1,0);
//	cout<<cnt<<endl;
	dinic();
	cout<<n*m-ans1<<" "<<ans2<<endl;
	return 0;
}
```
