## 前置知识
[网络最大流](https://www.luogu.com.cn/problem/P3376)、[无源汇上下界可行流](https://www.luogu.com.cn/problem/P14578)

你需要知道：
- 可行流：满足所有边流量上下界约束，且除源点汇点外所有节点流量守恒的流。
- 最小流：所有可行流中流量值最小的那个。
- 流量守恒：对任何非源非汇节点，流入流量之和等于流出流量之和。

### 题外话
[更好的阅读体验](https://blog.csdn.net/2503_92296128/article/details/156118816)。

## 算法过程
### 大致思路
- 转换为无源汇网络。
- 求解无源汇上下界可行流。
- 判断是否存在可行流。
- 求解有源汇上下界最大流。

### 具体实现
需要找到最大流，我们首先需要找到可行流。

我们可以通过给 $s$ 与 $t$ 连容量为无限的边，这样子我们就可以把**有源汇上下界可行流**转换成**无源汇上下界可行流**。

这样子我们再重新建一个**新的**汇点和源点，就可以跑无源汇上下界可行流，判断是否有可行流。
![](https://cdn.luogu.com.cn/upload/image_hosting/sli6rtxb.png)

#### 判断可行流
在转换为**无源汇上下界可行流**后，我们求出他的期望流量和实际流量是否相等。如果相等，那就是存在可行流；如果不相等，那就是不存在可行流。

详细可见[无源汇上下界可行流题解](https://www.luogu.com.cn/article/mgazwdta)。

然后，我们怎么找**最小流**呢？

我们不难发现，最小流等于初始可行流减去还能退掉的流量。

这是因为如果我们要寻找最小流其实就是在原可行流上尝试**退流**，也就是说退流操作相当于在已经满足流量下界的前提下，尽可能地将多余的流量从汇点退回到源点，从而得到最小可能的净流量。
![](https://cdn.luogu.com.cn/upload/image_hosting/4vwunszk.png)

### 代码思路
1. 首先通过增量网络建出可行图。详细可见[无源汇上下界可行流题解](https://www.luogu.com.cn/article/mgazwdta)。
2. 去掉 $s$ 与 $t$ 之间的连边，变成**有源汇上下界可行流**。
3. 在残量网络上，以 $t$ 为源点，$s$ 为汇点，求最大流，而此时最大流就是能从 $t$ 退回到 $s$ 的最大流量。
4. 答案就是用可行流量减去能退掉的最大流量。

到这里我们不难发现，其实**有源汇上下界最小流**和**有源汇上下界最大流**无太大差异，只是前者用可行流减去最多能退掉的流量，也就是从 $t$ 到 $s$ 跑最大流；后者用可行流加上最多能增加的流量，也就是从 $s$ 到 $t$ 跑最大流。

这里附上[有源汇上下界最大流](https://www.luogu.com.cn/article/5cgwqgay)。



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
	s=T;t=S;
	e[m].w=0;e[m+1].w=0;
	cout<<ans-dinic();
	return 0;
}
```
