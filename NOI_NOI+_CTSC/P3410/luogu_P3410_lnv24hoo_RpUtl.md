这个东西好像叫最大权闭合子图？

# 思路分析

**闭合子图**定义如下：对于有向图 $G(V,E)$，存在点集 $S$，使得 $S\subseteq V$ 且对于任意 $(u,v)\in E,u\in S$，$v$ 也位于集合 $S$ 中，则称 $S$ 对应的子图为闭合子图。

**最大权闭合子图**定义如下：假设有向图内的每一个节点 $u$ 都拥有一个权值 $w_u$，最大化 $\sum_{u\in S}w_u$ 的值的闭合子图的点集 $S$ 即最大权闭合子图。

我们以本题样例为例：

我们将每个“拍照请求”和“下属”看成点。“拍照请求”对应的点的点权为拍照的人给出的酬劳，“下属”对应的点的点权为下属索要的**酬劳的相反数**。将每个“拍照请求”向对应的“下属”连有向边，得到一张点带权的有向图 $G$，**此时 $G$ 的任意闭合子图均为一种合法方案**，可自行模拟。

根据题意，我们要求出有向图 $G$ 的最大权闭合子图的点权和，通用的方法为最小割。

### 建模方法：

1. 建立超级源点 $s$ 和超级汇点 $t$。

2. 对所有正点权的点 $u$ 连有向边 $s\to u$，边权为 $u$ 的点权。

3. 对所有负点权的点 $v$ 连有向边 $v\to t$，边权为 $v$ 的**点权的相反数**。

4. 原有向图中节点正常连边 $u\to v$，边权为 $\infty$。

5. 答案即为**所有正点权之和减去最小割的值**。

### 正确性证明：

首先给出定义：

**简单割**：对于网络 $G(V,E)$ 中，如果存在边集 $E'\subseteq E$ 且删去 $E'$ 后 $s,t$ 不联通，则称 $E'$ 为一组简单割。

**最小割**：对于每条边 $(u,v)$，用 $c(u,v)$ 表示这条边的容量，最小化 $\sum_{(u,v)\in E'}c(u,v)$ 的简单割 $E'$ 即为最小割。

显然，最小割只会割去 $s\to u$ 或 $v\to t$ 这两种边（因为 $u\to v$ 边容量为 $\infty$，求的是最小割，割去显然不优）。对于点 $u$，我们认为割去 $s\to u$ 边等价于**不选择点** $u$。对于点 $v$，我们认为割去 $v\to t$ 边等价于**选择点** $v$（为什么这样解释可关注下文）。

>- 证明选择的方案合法：
>
>**我们思考那些方案是不合法的**：对于原有向图 $G(V,E)$，假设在求出最小割后，存在 $(u,v)\in E$ 且选择 $u$ 但没有选择 $v$，则方案不合法。
>
>这**等价于**保留 $s\to u$ 的同时也保留 $v\to t$。因为 $s\to u\to v\to t$ 路径上边的剩余容量均大于 $0$，则存在一条增广路，可以继续增广。因为此时已经求出了最小割，**显然和“最小割等于最大流定理”相矛盾**。
>
>故假设不成立，合法性显然。

---------

>- 证明选择的方案最优：
>
>对于**任意**简单割 $E$，我们令其**对应**的闭合子图为 $T$。
>
>$E$ 的容量和有两部分，分别是 $s\to u$ 的容量和（**等价于不选择的 $u$ 的权值和**）以及 $v\to t$ 的容量和（**等价于选择的 $v$ 的权值和的相反数**），记两者分别是 $w_1,-w_2$，$E$ 的容量和为 $W_E$。同理，我们也可以将 $T$ 分为两部分，分别是选择的正点权和以及选择的负点权和。分别记为 $w_3,w_2$，$T$ 的权值和为 $W_T$。
>
>我们将 $E,T$ 的容量和与权值和相加，得到 $W_E+W_T=w_1+w_3$，即为原有向图 $G$ 中所有正点权之和。故**任意一组简单割既其对应的闭合子图权值之和一定**。
>
>为了使 $W_T$ 部分尽可能大，必须令 $W_E$ 部分尽可能小，根据最小割定义，按照上述方式求得的方案最优性显然。

综上所属，可证的该算法的正确性。

# Code：

```cpp
#include <iostream>
#include <cstdio>
#include <queue>
using namespace std;
const int N=210,M=40205,inf=1e9+10;
int n,m,s,t,ver[N],to[M],val[M],nxt[M],idx=1,sum,d[N],now[N],mincut;
queue<int>q;
void add(int x,int y,int z){
	to[++idx]=y,nxt[idx]=ver[x],ver[x]=idx,val[idx]=z;
	to[++idx]=x,nxt[idx]=ver[y],ver[y]=idx,val[idx]=0;
}
bool bfs(){
	while(q.size())q.pop();
	for(int i=s;i<=t;i++)d[i]=0,now[i]=ver[i];
	d[s]=1,q.push(s);
	while(q.size()){
		int x=q.front();q.pop();
		for(int i=ver[x];i;i=nxt[i]){
			if(val[i]&&!d[to[i]]){
				d[to[i]]=d[x]+1,q.push(to[i]);
				if(to[i]==t)return 1;
			}
		}
	}
	return 0;
}
int dinic(int x,int flow){
	if(x==t||!flow)return flow;
	int used=0,f;
	for(int i=now[x];i;i=nxt[i]){
		now[x]=i;
		if(val[i]&&d[to[i]]==d[x]+1){
			f=dinic(to[i],min(val[i],flow-used));
			if(!f)d[to[i]]=0;
			else val[i]-=f,val[i^1]+=f,used+=f;
			if(used==flow)break;
		}
	}
	return used;
}
int main(){
	scanf("%d %d",&n,&m);
	s=0,t=n+m+1;
	for(int i=1,w;i<=n;i++){
		scanf("%d",&w);
		add(s,i,w),sum+=w;
		for(int x;scanf("%d",&x)&&x!=0;){
			add(i,n+x,inf);
		}
	}
	for(int i=1,w;i<=m;i++){
		scanf("%d",&w);
		add(n+i,t,w);
	}
	while(bfs())for(int flow;(flow=dinic(s,inf));)mincut+=flow;
	printf("%d\n",sum-mincut);
	return 0;
} 
```

引用：[浅谈网络流的各种建模方法 Part2.6 by strcmp](https://www.luogu.com.cn/article/k2hh2bok)。很好的文章，推荐看一看。

如有错误，请指出。
