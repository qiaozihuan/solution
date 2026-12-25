小蒟蒻刚学最大权闭合子图，写一篇题解加深一下理解。

# P3749 题解

**题意简述**

有 $n$ 个物品，每个物品的类型是 $a_i$。现在要选择一些物品。

如果 $[i,j]$ 内的物品都被选择，可以获得 $d_{i,j}$ 的收益。

如果类型 $t$ 的物品被选择了 $x$ 种，就会获得 $-(mt^2+xt)$ 的收益。

其中 $m$ 是题目给定的常数，$m\in \{0,1\}$。

**思路引导**

最大权闭合子图模型，可以解决形如下的问题：

有若干的物品，每个物品拥有价值 $v_i$（$v_i$ 可以为负），选取若干个物品，使得总价值最大。

一些物品的选择存在先决条件，也就是先选择其他物品才能选择该物品。


对于这类问题使用最小割进行处理。具体建立的流网络模型是：

对于每一个物品建立一个节点，开始时与源汇点相连，表示不确定是否选取。割掉与源点相连的边表示不选，割掉与汇点相连的边表示选。

初始时，对于一个物品节点：
- $v_i>0$ 时，与源点相连的边边权为 $v_i$，与汇点相连的边边权为 $0$。
- $v_i<0$ 时，与汇点相连的边边权为 $0$，与汇点相连的边边权为 $-v_i$。

对于制约条件，如果选 $A$ 是选 $B$ 的先决条件，那么连一条从 $B$ 到 $A$ 的边权为 $\infty$ 的边。

最后的最大总价值就是 $\sum_{v_i>0}v_i$ 减去图的最小割。

---

接下来考虑将本题转换为最大权闭合子图的模型。

考虑选取 $[i,j]$ 内的全部寿司视为一个物品，而选取其子区间 $[i+1,j]$ 和 $[i,j-1]$ 就是先决条件。

对于选取某一类型的代价（负收益），我们拆成类型所带来的负收益 $-mx^2$ 和单个寿司所带来的负收益 $-x$。

对于 $[i,i]$ 这个区间所对应的物品，其 $v_i$ 还需要减去 $a_i$。

对于一个类型，我们将一个类型视为一个物品，则该类型下的寿司就是其先决条件。其 $v_i=-mx^2$。

**代码**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=20001;
int n,m,d[2001][2001],id[2001][2002],id2[N],a[N];
int to[N<<2],e[N<<2],nxt[N<<2],hd[N<<2],t=1;
int now[N],dis[N],vis[N];
int S=0,T=1,cnt=1;
int ans;
queue<int> q;
void add(int x,int y,int z){
	to[++t]=y,e[t]=z,nxt[t]=hd[x],hd[x]=t;
	to[++t]=x,e[t]=0,nxt[t]=hd[y],hd[y]=t;
}
bool bfs(){
	memset(dis,0,sizeof(dis));
	while(!q.empty())q.pop();
	q.push(S);
	dis[S]=1,now[S]=hd[S];
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=hd[x];i;i=nxt[i]){
			if(e[i]&&!dis[to[i]]){
				q.push(to[i]);
				now[to[i]]=hd[to[i]];
				dis[to[i]]=dis[x]+1;
				if(to[i]==T)return 1;	
			}
		}
	}
	return 0;
}
int dinic(int x,int flow){
	if(x==T)return flow;
	int cur=flow,k;
	for(int i=now[x];i&&cur;i=nxt[i]){
		now[x]=i;
		if(e[i]&&dis[to[i]]==dis[x]+1){
			k=dinic(to[i],min(cur,e[i]));
			if(!k)dis[to[i]]=0;
			e[i]-=k,e[i^1]+=k,cur-=k;
		}
	}
	return flow-cur;
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;++i)scanf("%d",a+i),id2[a[i]]=++cnt;//id2存储类型对应的节点编号 
	for(int i=1;i<=n;++i)
		for(int j=i;j<=n;++j){
			scanf("%d",&d[i][j]);
			id[i][j]=++cnt;//id存储区间对应的节点编号 
		} 
	for(int i=1;i<=n;++i){
		for(int j=i;j<=n;++j){
			int tmp=d[i][j];
			if(i==j){
				if(m)add(id[i][j],id2[a[i]],1e9); //建边 
				tmp-=a[i];//价值修正 
			}
			else{
				add(id[i][j],id[i+1][j],1e9);
				add(id[i][j],id[i][j-1],1e9);
			}
			if(tmp>0)add(S,id[i][j],tmp),ans+=tmp;
			else if(tmp<0)add(id[i][j],T,-tmp);
		}
	}
	for(int i=1;i<=n;++i)
		if(!vis[a[i]])
			vis[a[i]]=1,add(id2[a[i]],T,a[i]*a[i]);
	int maxflow=0,flow;
	while(bfs())
		while(flow=dinic(S,1e9))maxflow+=flow;//最小割=最大流 
	cout<<ans-maxflow;
}
```
