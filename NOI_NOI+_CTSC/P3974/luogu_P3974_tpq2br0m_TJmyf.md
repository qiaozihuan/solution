## 这类题的正解一般是优化 DP ，但是这道题的满分做法之一是贪心

先说一下很快想到的费用流：把每个格子当作一个 $2$ 个点，分为进入点和出点，这两个点连上 $2$ 条有向边，一条流量为财宝数量，单价为 $1$ ；另一条流量为 $∞$ ，单价为 $0$ 。再把每个点的出点和右边和下边的格子的入点连分别连一条流量为 $∞$ ，单价为 $0$ 的边即可。把最左上的格子的入店当作源点，最右下的格子的入店当作汇点即可（或者再定义一个源点和汇点），注意每次求最长路是最长路的权值要 $>0$ 才继续，否则终止。~~然后就有了 30pts 的 **code**~~：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll maxn=1010,inf=1e15;
ll T,n,m,a[maxn][maxn],b[maxn][maxn];
ll s,t,cnt,fir[maxn*maxn*2],Flow,Cost;
struct edge
{
	int u,v,c,next,op;
	ll w;
}e[maxn*maxn*4];
void add_edge(int u,int v,ll w,int c)
{
	cnt++,e[cnt].u=u,e[cnt].v=v,e[cnt].w=w,e[cnt].c=c,e[cnt].next=fir[u],fir[u]=cnt;
	cnt++,e[cnt].u=v,e[cnt].v=u,e[cnt].w=0,e[cnt].c=-c,e[cnt].next=fir[v],fir[v]=cnt;
	e[fir[u]].op=fir[v],e[fir[v]].op=fir[u];
}
int dis[maxn*maxn*2],pre[maxn*maxn*2];
queue<int> q;
bool inq[maxn*maxn*2];
bool spfa()
{
	memset(dis,0xbf,sizeof(dis));
	dis[s]=0,q.push(s),inq[s]=1;
	while(!q.empty())
	{
		int x=q.front();
		q.pop(),inq[x]=0;
		for(int i=fir[x];i;i=e[i].next)
		{
			if(e[i].w>0&&dis[e[i].v]<dis[x]+e[i].c)
			{
				dis[e[i].v]=dis[x]+e[i].c,pre[e[i].v]=i;
				if(!inq[e[i].v]) inq[e[i].v]=1,q.push(e[i].v);
			}
		}
	}
	return dis[t]>0;
}
void dfs()
{
	ll np=t,sc=0,mf=inf;
	while(np!=s)
	{
		mf=min(mf,(ll)(e[pre[np]].w));
		sc+=e[pre[np]].c;
		np=e[pre[np]].u;
	}
	Flow+=mf;
	Cost+=1ll*mf*sc;
	np=t;
	while(np!=s)
	{
		e[pre[np]].w-=mf;
		e[e[pre[np]].op].w+=mf;
		np=e[pre[np]].u;
	}
}
void dinic()
{
	while(spfa()) dfs();
}
int main()
{
	scanf("%lld",&T);
	while(T--)
	{
		scanf("%lld%lld",&n,&m);
		memset(fir,0,sizeof(fir));
		cnt=0,s=n*m*2+1,t=s+1,Flow=0,Cost=0;
		int pf=1;
		for(int i=1;i<=n;i++)
			for(int j=1;j<=m;j++)
				scanf("%lld",&a[i][j]),b[i][j]=pf,pf+=2;
		add_edge(s,b[1][1],inf,0);
		add_edge(b[n][m]+1,t,inf,0);
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=m;j++)
			{
				add_edge(b[i][j],b[i][j]+1,a[i][j],1);
				add_edge(b[i][j],b[i][j]+1,inf,0);
				if(j!=m) add_edge(b[i][j]+1,b[i][j+1],inf,0);
				if(i!=n) add_edge(b[i][j]+1,b[i+1][j],inf,0);
			}
		}
		dinic();
		printf("%lld\n",Flow);
	}
	return 0;
}
```

然后考虑贪心。对于二维的问题，我们很容易想到枚举一个维度，然后用数组维护另一个维度的信息。先枚举行数，再维护 $f_j$ 代表第 $j$ 列最多能剩余多少流量给下一行，如果 $f_j≥a_{ij}$ ，就不用再做处理了。 如果 $f_j<a_{ij}$ ，就贪心地找 $f_{j-1}$ ，把它的流量流到 $f_j$ ，如果还是不够 $a_{ij}$ ，就继续向前面找。这里找完的 $f$ 的值因为流给右边的列了，就不能流给下一行了，所以要减去流到右边的值，可以用栈维护，没更新完一个点把这个点的编号放到栈顶，每次如果榨干栈顶的流量，就把它踢掉。如果栈已经空了，但仍然有 $f_j<a_{ij}$ ，就增加答案的值，把 $f_j$ 补到 $a_{ij}$ ， **code**：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int maxn=1010;
ll T,n,m,ans,a[maxn][maxn],f[maxn],len,st[maxn];
int main()
{
	scanf("%lld",&T);
	while(T--)
	{
		scanf("%lld%lld",&n,&m);
		for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) scanf("%lld",&a[i][j]);
		memset(f,0,sizeof(f));
		ans=0;
		for(int i=1;i<=n;i++)
		{
			len=0;
			for(int j=1;j<=m;j++)
			{
				if(f[j]<a[i][j])
				{
					while(len)
					{
						if(f[st[len]]+f[j]>=a[i][j])
						{
							f[st[len]]-=(a[i][j]-f[j]),f[j]=a[i][j];
							break;
						}
						else f[j]+=f[st[len]],f[st[len]]=0,len--;
					}
				}
				if(f[j]<a[i][j]) ans+=(a[i][j]-f[j]),f[j]=a[i][j];
				len++;
				st[len]=j;
			}
		}
		printf("%lld\n",ans);
	}
	return 0;
}
```
