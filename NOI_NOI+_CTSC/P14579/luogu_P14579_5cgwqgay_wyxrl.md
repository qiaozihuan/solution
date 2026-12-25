## 前置知识
[网络最大流](https://www.luogu.com.cn/problem/P3376) 、
[无源汇上下界可行流](https://www.luogu.com.cn/problem/P14578) 

首先你需要知道：
- 可行流：满足所有边流量上下界约束，且除源点汇点外所有节点流量守恒的流。
- 最小流：所有可行流中流量值最小的那个。
- 流量守恒：对任何非源非汇节点，流入流量之和等于流出流量之和。

#### 题外话
[更好的阅读体验](https://blog.csdn.net/2503_92296128/article/details/156118371)
## 算法介绍

### 大致思路
- 转换为无源汇网络。
- 求解无源汇上下界可行流。
- 判断是否存在可行流。
- 求解有源汇上下界最大流。

### 具体实现

 需要找到最大流我们首先需要找到可行流。

我们可以通过给 $s$ 与 $t$ 连容量为 $∞$ 边，这样子我们就可以把**有源汇上下界可行流**转换成**无源汇上下界可行流**。

这样子我们再重新建一个**新的**汇点和源点，就可以跑 $S$ 到 $T$ 的无源汇上下界可行流，判断是否有可行流。
![](https://cdn.luogu.com.cn/upload/image_hosting/sli6rtxb.png)

#### 判断可行流
在转换为**无源汇上下界可行流**后，我们求出他的期望流量和实际流量是否相等。如果相等，那就是存在可行流；如果不知道，那就是不存在可行流。

详细可见 [无源汇上下界可行流题解](https://www.luogu.com.cn/article/mgazwdta) 。

然后，我们怎么找**最大流**呢？

我们先去掉 $s$ 与 $t$ 的连边，重新转换为**有源汇上下界可行流**，然后在这个图上跑从 $s$ 到 $t$ 的最大流。
![](https://cdn.luogu.com.cn/upload/image_hosting/4vwunszk.png)

### 注意
$s$ 表示**题目中所给**的源点，$t$ 表示**题目中所给**的汇点；$S$ 我们**新建**的源点，$T$ 表示我们**新建**的汇点。
## AC代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 100;
const int M = 1e7 + 100;
const int INF = 1e9 + 1000;
struct node{
	int to,nxt;
	int w;
}e[N*2];
int cnt=1,head[N];
int n,m,S,T,maxn,x,y,l,r,ans,sum=0;
int s,t;
int a[N];
int dep[N],now[N];
void add(int x, int y, int z) {
	e[++cnt].to=y;e[cnt].nxt=head[x];e[cnt].w=z;head[x]=cnt;
	e[++cnt].to=x;e[cnt].nxt=head[y];e[cnt].w=0;head[y]=cnt;
}
bool bfs(){
	memset(dep,0,sizeof(dep));
	queue<int> q;
	q.push(s);
	dep[s]=1;
	now[s]=head[s];
	while(!q.empty()){
		int u=q.front();q.pop();
		for(int i=head[u];i>0;i=e[i].nxt){
			int v=e[i].to;
			if(!dep[v]&&e[i].w>0){
				dep[v]=dep[u]+1;
				now[v]=head[v];
				q.push(v);
				if(v==t)	return 1;
			}
		}
	}
	return 0;
}
int dfs(int u,int sum){
	if(u==t)	return sum;
	int flow=0,k=0;
	for(int &i=now[u];i>0;i=e[i].nxt){
		int v=e[i].to;
		//cout<<v<<endl;
		if(dep[v]==dep[u]+1&&e[i].w>0){
			k=dfs(v,min(sum,e[i].w));
			if(k<=0)	dep[v]=0;
			e[i].w-=k;
			e[i^1].w+=k;
			sum-=k;
			flow+=k;
			if(sum<=0)	break;
		}
	}
	return flow;
}
int dinic(){
	int ans=0;
	while(bfs()){
		ans+=dfs(s,INF);
	}
	return ans;
}
int main (){
	cin>>n>>m>>S>>T;
	
	s=n+1;t=s+1;
	for(int i=1;i<=m;i++)
	{
		cin>>x>>y>>l>>r;
		add(x,y,r-l);
		a[y]+=l;  a[x]-=l;
	}add(T,S,INF);
	for(int i=1;i<=n;i++)
	{
		//cout<<a[i]<<endl;
		if(a[i]>0){
			add(s,i,a[i]),sum+=a[i];
		}
		else{
			if(a[i]<0) add(i,t,-a[i]);
		}
	}
	ans=dinic();
	if(sum!=ans)
	{
		cout<<'N';
		return 0;
	}
	m=(m+1)<<1;
	ans=e[m|1].w;
	s=S;t=T;
	e[m].w=0;e[m+1].w=0;
	cout<<ans+dinic();
	return 0;
}
```
