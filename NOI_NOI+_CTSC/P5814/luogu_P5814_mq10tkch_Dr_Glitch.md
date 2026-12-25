# 最大费用最大流
[题目传送门](https://www.luogu.com.cn/problem/P5814)
## 分析
分析题目内容后，基本确定了费用流的做法，因为要方案的安全程度最高，所以是最大费用最大流，其中流量用于统计假消息是否可以完全传达，费用用于统计安全程度。

一眼看上去本题是很模板的费用流，但是在费用的计算方法上和常规的费用流有很大的区别。原始的费用计算方法是**流量乘以单位费用**，而本题中费用的计算方法则是**单位费用的流量次方**，退流时也**不是按负费用**计算，而是**原费用的倒数**计算，这里用快速幂进行费用的计算即可。
## 建图分析
设 $S$ 为源点，$s$ 为盟军总部，$t$ 为敌军情报部门（即汇点），$spy$ 表示可以和总部或其他间谍交流的间谍（即流量和费用不为 $0$）。

- $S \to s$ 连接一条流量为 $k$，费用为 $1$ 的单向边，表示总共有 $k$ 条假消息需要透露；
- $s \to spy_i$ 连接一条流量为 $AM_i$，费用为 $AS_i$ 的单向边，表示总部和间谍之间的交流；
- $spy_i \leftrightarrow spy_j$ 连接一条流量为 $M_{i,j}$，费用为 $S_{i,j}$ 的双向边，表示间谍之间的交流；
- $spy_i \to t$ 连接一条流量为 $inf$，费用为 $1$ 的单向边，表示间谍和敌军情报部门的交流。

## 细节提示

1. 有一些费用流的写法习惯在 dfs 过程中计算费用，这里可能会导致常数较大或较难实现推流操作的问题，所以建议在 dfs 结束以后再进行费用的计算；
2. 本题的要求是**保留 $5$ 位有效数字**，这里需要对结果进行处理，直接用 `setprecision(5)` 是会出问题的，原因是当小数位数较大时会自动输出**科学计数法**的结果，这和小数形式不同，会导致 WA 掉。具体转化方法详见代码，我的代码里用了一个叫 `stringstream` 的东西，可以很便捷地将 `int` 类型和 `string` 类型进行转换，用法和 `cin` 和 `cout` 类似，其余读者可以自行了解；
3. 其余细节详见代码部分。

## 代码
```cpp
#include<bits/stdc++.h>
#define init read()
using namespace std;
const int INF=0x7f7f7f7f;
const double eps=1e-12; //注意精度限制
const int N=305;
int n,k,s,t,S,tot=1,anss=0,cnt=0;
int am[N];
double as[N],ans=1;
bool vis[N];
int First[N*N],cur[N*N],Next[N*N],to[N*N],c[N*N];
double w[N*N],dis[N*N];
stringstream qwq; //用于 int 类型和 string 类型之间的转换
char opt[15];
inline int read()
{
	int mmm=0,ff=1;char xx=getchar();
	while((xx<'0'||xx>'9')&&xx!='-')xx=getchar();
	if(xx=='-')ff=-1,xx=getchar();
	while(xx>='0'&&xx<='9')
	mmm=mmm*10+xx-'0',xx=getchar();
	return mmm*ff;
}
inline void write(int x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>9)write(x/10);
	putchar('0'+x%10);
}
inline double quick_pow(double x,int y)
{
	double res=1;
	while(y)
	{
		if(y&1)res*=x;
		x*=x;
		y>>=1;
	}
	return res;
}
inline void Add(int u,int v,int flow,double cost)
{
	Next[++tot]=First[u];
	First[u]=tot;
	to[tot]=v;
	c[tot]=flow;
	w[tot]=cost;
	Next[++tot]=First[v];
	First[v]=tot;
	to[tot]=u;
	c[tot]=0;
	w[tot]=1.0/cost; //注意反向边的费用是原费用的倒数
}
inline bool spfa() //使用 deque 随机加入节点，防止 spfa 被卡
{
	memset(vis,false,sizeof(vis));
	for(int i=1;i<=n+2;i++)dis[i]=0; //s 点不用赋为 0
	deque<int>q;dis[s]=1;vis[s]=true;
	q.emplace_back(s);
	while(!q.empty())
	{
		int u=q.front();q.pop_front();
		vis[u]=false;
		for(int i=First[u];i;i=Next[i])
		{
			int v=to[i];
			if(c[i]>0&&w[i]!=0&&dis[u]*w[i]-dis[v]>eps)
			{
				dis[v]=dis[u]*w[i];
				if(!vis[v])
				{
					vis[v]=true;
					if(!q.empty()&&dis[v]<dis[q.front()])q.emplace_front(v);
					else q.emplace_back(v);
				}
			}
		}
	}
	return dis[t]!=0;
}
inline int dfs(int u,int f)
{
	if(u==t||f==0)
	{
		if(u==t)vis[t]=true;
		return f;
	}
	int used=0;vis[u]=true;
	for(int &i=cur[u];i;i=Next[i])
	{
		int v=to[i];
		if(c[i]>0&&w[i]!=0&&dis[v]-dis[u]*w[i]<=eps&&!vis[v])
		{
			int tmp=dfs(v,min(f,c[i]));
			if(!tmp)continue;
			c[i]-=tmp;c[i^1]+=tmp;
			used+=tmp;f-=tmp;
			if(f==0)break;
		}
	}
	if(used==0)dis[u]=0;
	return used;
}
inline int dinic()
{
	int mflow=0;
	while(spfa())
	{
		vis[t]=true;
		while(vis[t])
		{
			memset(vis,false,sizeof(vis));
			memcpy(cur,First,sizeof(First));
			int tmp=dfs(s,INF);
			mflow+=tmp;
			ans*=quick_pow(dis[t],tmp); //得到流量后再计算费用
		}
	}
	return mflow;
}
int main()
{
	n=init;k=init;S=n+1;t=n+2;s=n+3;Add(s,S,k,1);
	for(int i=1;i<=n;i++)scanf("%lf",&as[i]);
	for(int i=1;i<=n;i++)am[i]=init;
	for(int i=1;i<=n;i++)
	{
		if(am[i])Add(S,i,am[i],as[i]);
		int x=init;
		if(x)Add(i,t,INF,1.0);
	}
	while(true)
	{
		int x=init,y=init;
		if(x==-1&&y==-1)break;
		double ss;scanf("%lf",&ss);
		int m=init;if(ss==0)continue;
		Add(x,y,m,ss);Add(y,x,m,ss);
	}
	if(dinic()!=k)
	{
		puts("0");return 0;
	}
	while(ans<10000)
	{
		ans*=10;cnt++;
	}
	anss=round(ans);
	ans=anss;string opt1,opt2="lf\n";
	qwq<<cnt;qwq>>opt1; //int 和 string 的转换
	while(cnt--)
	{
		ans=ans/10;
	}
	opt[0]='%';opt[1]='0';opt[2]='.';int i=0;
	for(;(unsigned)i<opt1.size();i++)opt[i+3]=opt1[i];
	for(int j=0;(unsigned)j<opt2.size();j++)opt[i+3+j]=opt2[j];
	printf(opt,ans);
	return 0;
}
```
