~~刚学最大流，然后随机跳题就给我看这个题。~~
## 题面
[P9409 『STA - R2』交朋友](https://www.luogu.com.cn/problem/P9409)

## 分析
我们不妨假设**同一个人的每一天**不是**同一个点**。在求网络流中，我们一般会将图上的点进行分层，那对于这个题，容易发现某一天的流量一定是前一天传下来。那不就是**分层**吗。于是乎，我们可以将第 $t$ 天当作第 $t$ 层。

对于同一个点，它不能在同一天将自己的毛绒玩具交给不同的**两个人**，那这种情况该怎么处理呢，其实我们只需要将这个点进行**拆点**不就好了嘛，然后入点连接出点，流量最大为 $1$。

在对于编号本是**同一个点**，**层次不同**的点，我们其实可以去令第 $i$ 天的第 $j$ 个的入点定为 $2 \times (i-1) \times t+j$，出点定为 $2 \times (i-1) \times t+n+1$。

超级原点 $s$ 连接第一层的所有入点，超级汇点 $T$ 连最后一层的所有出，注意这里的**超级原点的出边**和**超级汇点的入边**流量都应该为 $1$。

## Code
```cpp
#include<bits/stdc++.h>
//#define int long long
const int inf=0x7f7f7f7f;
using namespace std;
struct node
{
	int nxt,to,w;
}edge[1200010];
int head[600010],tot=1;
int now[600010];
void add(int x,int y,int w)
{
	edge[++tot].nxt=head[x];
	edge[tot].to=y;
	edge[tot].w=w;
	head[x]=tot;
}
inline int read()
{
	int x=0;
	char c=getchar();
	while(!isdigit(c))
	{
		c=getchar();
	}
	while(isdigit(c))
	{
		x=(x<<3)+(x<<1)+(c^48);
		c=getchar();
	}
	return x;
}
int n,s,t,T;
int ans;
int dep[600010];
queue<int> q;
inline int bfs()
{

	while(!q.empty())q.pop();
	memset(dep,inf,sizeof(dep));
	dep[s]=0;
	q.push(s);
	now[s]=head[s];;
	while(!q.empty())
	{
		int x=q.front();
//		cout<<"x="<<x<<endl;
		q.pop();
		for(int i=head[x];i;i=edge[i].nxt)
		{
			int to=edge[i].to,w=edge[i].w;
			if(w>0&&dep[to]==inf)
			{
				dep[to]=dep[x]+1;
				q.push(to);
				now[to]=head[to];
				if(to==t)return 1;
			}
		}
		
	}
	return 0;
}
inline int dfs(int id,int sum)
{
	if(id==t)
	{
		return sum;
	}
	int k=0,cnt=0;
	for(int i=now[id];i&&sum>0;i=edge[i].nxt)
	{
		int to=edge[i].to,w=edge[i].w;
		if(dep[to]==dep[id]+1&&w>0)
		{
			k=dfs(to,min(sum,w));
			if(k==0)dep[to]=inf;
			edge[i].w-=k;
			edge[i^1].w+=k;
			cnt+=k;
			sum-=k;
		}
	}
//	cout<<cnt<<endl;
	return cnt;
}
int main()
{
	T=read(),n=read(),s=2*n*T+1,t=s+1;
	for(int i=1;i<=T;i++)
	{
		int m;
		m=read();
		for(int j=1;j<=m;j++)
		{
			int u,v;
			u=read(),v=read();
			add((i-1)*2*n+u,i*2*n-n+v,1);
			add(i*2*n-n+v,(i-1)*2*n+u,0);
			add((i-1)*2*n+v,i*2*n-n+u,1);
			add(i*2*n-n+u,(i-1)*2*n+v,0);	
		}
	}
	for(int i=1;i<T;i++)
	{
		for(int j=1;j<=n;j++)
		{
			add(i*2*n+j-n,i*2*n+j,1);	
			add(i*2*n+j,i*2*n+j-n,0);	
		}
	}
	for(int i=1;i<=n;i++)
	{
		add(s,i,1);
		add(i,s,0);
		add(i+2*T*n-n,t,1);
		add(t,i+2*T*n-n,0);
	}
	while(bfs())
	{
//		cout<<"QWQ";
		ans+=dfs(s,inf);
	}
	printf("%d",ans);
	return 0;
}
```
