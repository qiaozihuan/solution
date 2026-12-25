# 题目大意

选择一些位置获得收益，并建造一些墙，并且不同类型的收益在不同的联通块中。

# 题目分析

 如果有做过关于最小割建模的题，如 [AT_arc107_f [ARC107F] Sum of Abs](https://www.luogu.com.cn/problem/AT_arc107_f) ，那么不难看出此题的最小割建模。

 建立超级源点 $s$，超级汇点 $t$。如果 $(i,j)$ 位置上的房子 $a_{i,j}>0$ 则与 $s$ 连边，如果 $a_{i,j} < 0$ 则与 $t$ 连边，容量都为 $|a_{i,j}|$。

 对于围墙，那么将隔开的两个位置连 **双向边**，容量为建造围墙的费用。

 答案为 $\sum |a_{i,j}| - c(S,T)_{min}$。由最大流最小割定理，跑最大流算法即可。

正确性：
 
 首先要满足连通性的约束，由于最终给一个人的房子一定与 $s$ 相连，另一个人与 $t$ 相连，这等价于 $s,t$ 不在一个集合中，所以一个合法的划分一定是一个割。

同时考虑一个最小割中的割边的意义：

1. 如果与 $s$ 相连，那么代表没有选这个房子。
2. 与 $t$ 相连，同理，只不过属于另一个人。
3. 其他情况，这些边割掉相当于建墙。

感性理解一个割一定是一个合法方案：

由于这个图建出来十分完全，代表如果一个点不给它划分出一个联通块区域，它一定可以通过一条路径找到另一个人的房子，这样就表明了 $S,T$ 集合被这一条路径连通了，与割的定义矛盾。

# 代码


```cpp
#include <bits/stdc++.h>
#ifndef ONLINE_JUDGE
#include <debug.h>
#endif
#define pii pair<int,int>
#define all(x) x.begin(),x.end()
#define ull unsigned long long
#define uint unsigned int
#define rg register
#define il inline
#define rep(i,a,b) for(rg int i=(a);i<=(b);++i)
#define sqr(x) ((x)*(x))
using namespace std;
const int INF=0x3f3f3f3f;
inline int read()
{
    int w=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
        w=(w<<1)+(w<<3)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(int x)
{
    if(x<0)
    {
        putchar('-');
        x=-x;
    }
    if(x>9) write(x/10);
    putchar(x%10+'0');
}

const int N=2e5+10,M=2e5+10;
int s,t,n,m;
int cur[N],dep[N],vis[N];
int tot=1,head[N],cnt;
struct edge
{
    int u,v,w,nxt;
}e[M<<1];
il void add(int u,int v,int w)
{
    e[++tot]={u,v,w,head[u]},head[u]=tot;
    e[++tot]={v,u,0,head[v]},head[v]=tot;
}
il bool bfs()
{
    for(int i=1;i<=cnt;++i)
    {
        dep[i]=vis[i]=0;cur[i]=head[i];
    }
    queue<int> Q;
    Q.push(s);dep[s]=vis[s]=1;
    while(!Q.empty())
    {
        int u=Q.front();
        Q.pop();
        for(int i=head[u],v,w;i;i=e[i].nxt)
        {
            v=e[i].v,w=e[i].w;
            if(!vis[v]&&w)
            {
                vis[v]=1,dep[v]=dep[u]+1;
                Q.push(v);
            }
        }
    }
    return dep[t];
}
int dfs(int u,int flow)
{
    int res=0;
    if(u==t)
    {
        return flow;
    } 
    int used=0;
    for(int i=cur[u];i;i=e[i].nxt)
    {
        cur[u]=i;
        int v=e[i].v;
        if(e[i].w&&dep[v]==dep[u]+1)
        {
            res=dfs(v,min(flow-used,e[i].w));
            used+=res;
            e[i].w-=res;e[i^1].w+=res;
            if(!res) dep[v]=-1;
            if(used==flow) break;
        }
    }
    return used;
}
il int dinic()
{
    int maxflow=0;
    while(bfs())
    {
        maxflow+=dfs(s,INF);
    }
    return maxflow;
}
int ans;
int id(int x,int y)
{
	return (x-1)*m+y;
}
int main()
{
    #ifndef ONLINE_JUDGE
    //freopen("in.txt","r",stdin);
    #endif
    cin>>n>>m;
    s=n*m+1,cnt=t=s+1;
    for(int i=1,a;i<=n;++i)
    {
		for(int j=1;j<=m;++j)
		{
			a=read();
			ans+=abs(a);
			if(a>0) add(s,id(i,j),a);
			if(a<0) add(id(i,j),t,-a);
		}
	}
	for(int i=1,x;i<n;++i)
	{
		for(int j=1;j<=m;++j)
		{
			x=read();
			add(id(i,j),id(i+1,j),x);
			add(id(i+1,j),id(i,j),x);
		}
	}
	for(int i=1,x;i<=n;++i)
	{
		for(int j=1;j<m;++j)
		{
			x=read();
			add(id(i,j),id(i,j+1),x);
			add(id(i,j+1),id(i,j),x);
		}
	}
	cout<<ans-dinic()<<endl;
    return 0;
}

```

# 总结

关于划分成两个有一定性质集合的问题，可以将一种类型与 $s$ 连边，另一种类型与 $t$ 连边。

开始时默认都选上，将不满足条件需要删除的代价简称边，利用最小割模型，使得最终得到的解满足条件且代价最小。
