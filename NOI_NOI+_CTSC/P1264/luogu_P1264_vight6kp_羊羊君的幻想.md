## 题意

[P1264 K-联赛](https://www.luogu.com.cn/problem/P1264)

题目说得很简洁了。

## 题解

发现 $n$ 很小，所以考虑枚举最终会获胜的队伍 $i$，然后跑一些算法去检验是否可以获胜。

首先贪心的想，$i$ 要获胜一定把能赢的比赛全部都赢下来。然后考虑判断其他队伍胜利数是否超过 $i$。

发现失败数对决出冠军没有影响，所以我们就相当于在剩下的和 $i$ 无关的比赛中选出胜利的即可。

所以就是相当于分配胜利的数目。

考虑网络流。

对于每场比赛：

- 对每个比赛 $(i,j)$ 建点；

- 源点向这个点连流量为 $a_{i,j}$ 的边；

- 这个点分别向 $i,j$ 连一条流量为 $+\infty$ 的边。

对于每个队伍：

- 不用考虑 $i$，因为默认全部获胜；

- 对于剩下的每个点，计算出其最多能获胜的场次 $w$，朝汇点连一条流量为 $w$ 的边，代表这个点最多能分配的胜利数。

容易发现只要跑满流，那么最终 $i$ 一定可以获胜。

## 代码
```
#include<bits/stdc++.h>
#define int long long
namespace IO{
	inline int read()
	{
		int x=0,f=1;char ch=getchar();
		while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
		while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
		return x*f;
	}
}
using namespace IO;
using namespace std;
const int N=1e3;
const int M=5e5;
const int INF=1e18;
int w[N],sum[N];
int a[N][N];
int n;
struct node{
	int v,nxt,w;
}e[M];
int p[N],eid=1;
int now[N];
void add(int u,int v,int w){
	e[++eid].v=v;
	e[eid].nxt=p[u];
	e[eid].w=w;
	p[u]=eid;
}
void ins(int u,int v,int w){
	add(u,v,w);
	add(v,u,0);
}
int s,t,cnt;
int dis[N];
queue<int> q;
bool bfs(){	
	while(!q.empty()) q.pop();
	for(int i=1;i<=cnt;i++){
		dis[i]=INF;
	}
	dis[s]=0;
	q.push(s);
	now[s]=p[s];
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=p[u];i;i=e[i].nxt){
			int v=e[i].v;
			if(dis[v]==INF&&e[i].w>0){
				q.push(v);
				now[v]=p[v];
				dis[v]=dis[u]+1;
				if(v==t) return 1;
			}
		}
	}
	return 0;
}
int dfs(int u,int sum){
	if(u==t) return sum;
	int minn,ret=0;
	for(int i=now[u];i&&sum;i=e[i].nxt){
		now[u]=i;
		int v=e[i].v;
		int w=e[i].w;
		if(w>0&&(dis[v]==dis[u]+1)){
			minn=dfs(v,min(sum,w));
			if(minn==0) dis[v]=INF;
			e[i].w-=minn;
			e[i^1].w+=minn;
			ret+=minn;
			sum-=minn;
		}
	}
	return ret;
}
int dinic(){
	int ret=0;
	while(bfs()){
		ret+=dfs(s,INF);
	}
	return ret;
}
signed main(){
	n=read();
	int tot=0;
	for(int i=1;i<=n;i++){
		w[i]=read();read();
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			a[i][j]=read();
			sum[i]+=a[i][j];
		}
		tot+=sum[i];
	}
	tot/=2;
	for(int i=1;i<=n;i++){
		memset(e,0,sizeof(e));
		memset(p,0,sizeof(p));
		memset(now,0,sizeof(now));
		eid=1;
		cnt=n;
		s=++cnt;t=++cnt;
		bool flag=1;
		for(int j=1;j<=n;j++){
			if(i==j) continue;
			if(sum[i]+w[i]-w[j]<0){
				flag=0;break;
			}
			ins(j,t,sum[i]+w[i]-w[j]);
		}
		if(!flag) continue;
		for(int j=1;j<=n;j++){
			if(j==i) continue;
			for(int k=j+1;k<=n;k++){
				if(k==i) continue;
				++cnt;
				ins(s,cnt,a[j][k]);
				ins(cnt,j,INF);
				ins(cnt,k,INF);
			}
		}
		if(dinic()==tot-sum[i]) cout<<i<<' ';
	}
return 0;
}

```
