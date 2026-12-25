**这是一个偏理解性的个人题解**

直接开始分析

这题前置知识点：最小割以及最大流

最小割最经典的问题就是把一堆物品分到两个集合中，利用最小割等于最大流的知识点快速求出最小把物品分割成两类的费用。

这道题非常妙的是什么呢？把每个人选择的方式（n*m)种选择变成点，相同人不同套题横向连边，首先连成一个线（图中（1，1）和（1，2）是存在的选择套题方法，（1，3）是虚点）![图1](https://cdn.luogu.com.cn/upload/image_hosting/5zulfvf7.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

然后向源点和汇点连边，然后你会发现把这堆点如果分成两个集合就是相当于选了某个套题，很自然容量也会自己定义了，相邻(i,j)和(i,j+1)连接一条当前人做该套题期望值的容量但是最后要加个末尾点，如下图。

![图2](https://cdn.luogu.com.cn/upload/image_hosting/or1esf2x.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

这时候我们发现如果没有人之间的约束，如下图，答案就很简单，每条路上取个最小值就行了。
![图三](https://cdn.luogu.com.cn/upload/image_hosting/oqpjmh13.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

这时候我们考虑约束，假设上图，我们来个约束 1 2 1。说白了就是1必须得在2的后面选套题。你该如何做呢？先别慌，做最小割的题目如果你要表示某些点必须在一起或者不可分开你会怎么做？当然就是**产生一条容量为inf的边**。因为如果选了这条边作为最小割割边你就是走投无路没有可选择的其他边了。这就是这道题解题关键！

然后开始想如何设置？有了前面的提醒你会直觉把（2，j)连上（1，j+1）。为什么有这种直觉？因为连上后你会发现如果选了（1，j）或者左边的点，这条inf边还是会连通后面的点，你只能选后面开始断开产生最小割。

![图四](https://cdn.luogu.com.cn/upload/image_hosting/q4ns92gi.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

至此，最主要的部分就结束了。但是这样连边不能保证全对，为什么呢？你会发现这么连边上图2，2没有限制了，我们甚至可以1和2都选2套题达成最小割。这时候你会看到（1，3）点没有用，如果把（2，2）和（1，3）连接inf边会发生什么呢？只要选了（2，2），1号选手无论怎么段都不能产生最小割，因为（1，3）直接把前面点屏蔽掉了，（x，m+1)这些虚点直接连向汇点，而且连边大小是inf，这个性质让虚点可以承担这个角色。

所以补足方法自然就出来了，原本x+k如果大于m+1,就连向m+1。这样这些套题就是j不能选的。对了，别忘了这个k可以是负数，自己特殊处理一下，还有一点，无解的时候这个流很大，可能会超时，要特判中途退出。


为美好的世界献上丑陋的代码QAQ
```cpp
#include<bits/stdc++.h>
using namespace std;
#define M_P make_pair
#define fi first
#define se second
typedef long double ld;
typedef long long ll;
typedef unsigned long long ull;
#define PLL pair<ll,ll>
#define PIL pair<int,ll>
#define mm(a,b) memset(a,b,sizeof(a))
#define pf push_front
#define pb push_back
#define INF 0x3f3f3f3f3f3f3f3f
#define inf 70000000000
#define M1 998244353
#define M2 1000000007
#define TLE ios::sync_with_stdio(0),cin.tie(0),cout.tie(0)
#define N 7000
#define eps 0.00000001
ll c[N],n,m,p,t,y;
ld f[N][N];
struct node{
	ll to,nex;
	ld w;
	node(ll _to=0,ld _w=0.0,ll _nex=0):to(_to),w(_w),nex(_nex){}
}edg[100*N];
ll dis[N],iter[N],S,T,head[N],cnt;
void add(ll u,ll v,ld w)
{
	
	edg[cnt].to=v,edg[cnt].w=w,edg[cnt].nex=head[u];head[u]=cnt++;
	edg[cnt].to=u,edg[cnt].w=0,edg[cnt].nex=head[v];head[v]=cnt++;//
}
void bfs(int s,int t)
{
	deque<int>que;
	mm(dis,-1);
	que.pb(s);
	dis[s]=0;
	while(que.size())
	{
		int now=que.front();
		que.pop_front();
		for(auto v=head[now];v!=-1;v=edg[v].nex)
		{
			ll to=edg[v].to;
			ld w=edg[v].w;
			if(dis[to]==-1&&w>eps)
			{
				dis[to]=dis[now]+1;
				if(to==t)return;
				que.pb(to);
			}
		}
	}
}
ld dfs(int u,int t,ld flow)
{
	if(u==t)
		return flow;
	for(auto &v=iter[u];v!=-1;v=edg[v].nex)
	{
		ll to=edg[v].to;
		ld w=edg[v].w;
		if(dis[to]==dis[u]+1&&w>eps)
		{
			ld d=dfs(to,t,min(flow,w));
			if(d>eps)
			{
				edg[v].w-=d;
				edg[v^1].w+=d;
				return d;
			}
		}	
	}
	return 0;
}
ld Dinic(int s,int t)
{
	ld ans=0;
	bfs(s,t);
	while(dis[t]!=-1)
	{
		ld d=0;
		for(int i=s;i<=t;i++)
			iter[i]=head[i];
		while((d=dfs(s,t,inf))>eps)
		{
			if(ans>inf)break;
			ans+=d;
		}
		if(ans>inf)break;
		bfs(s,t);//重新分层
	}
	return ans;
}
int main()
{
 	TLE;
 	cout<<fixed<<setprecision(4);
 	cin>>t;
 	while(t--)
 	{
 		mm(head,-1);
 		cnt=0;//清空这些就行了
		cin>>n>>m>>p>>y;
 		for(ll i=1;i<=p;i++)
 			cin>>c[i];
 		for(ll j=1;j<=m;j++)//枚举
 		{
 			
 			for(ll i=1;i<=n;i++)
 			{
 				ld P=1.0,sc=0,pi;
 				for(ll k=1;k<=p;k++)
 				{
 					cin>>pi;
 					P*=pi;
 					sc+=P*c[k];//算的是每个值提供贡献的概率乘上每个值的贡献
				}
				f[i][j]=sc;
			}
		}
		for(ll i=1;i<=n;i++)
		{
			add(i*(m+1),n*(m+1)+1,inf);//每一行的虚点连向汇点
			add(0,(i-1)*(m+1)+1,inf);//源点连向每一行的第一个点
		}
			
		for(ll i=1;i<=n;i++)
		{
			for(ll j=1;j<=m;j++)
			{
				ll now=(i-1)*(m+1)+j;
				add(now,now+1,f[i][j]);//相邻连边
			}
		}
		for(ll i=1,u,v,ki;i<=y;i++)
		{
			cin>>u>>v>>ki;
			for(ll j=1;j<=m;j++)//开始加限制
			{
				ll pre;
				if(ki<0)pre=max(1ll,j+ki);
				else pre=min(m+1,j+ki);
				add((v-1)*(m+1)+j,(u-1)*(m+1)+pre,inf);//加个inf就是不可断绝的关系
			}
		}
		ld ans=Dinic(0,n*(m+1)+1);
		if(ans<inf)cout<<ans<<'\n';//合法情况
		else cout<<-1<<'\n';
	}
 	return 0;
}
```
