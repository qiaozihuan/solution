看着最小割标签就来写这道题了...
## 思路
其实就是最小割。

答案即为所以 $E_{i,j}$ 之和减最小割。
## 建图
第一眼：这道题怎么用最小割？源点是啥，汇点又是啥？\
第二眼：哎你等等...

想到可以把源点看做雇佣，汇点看做不雇佣。

那如何建边？

首先考虑经理之间的连边，这很简单，直接连即可，边权就为 $2\times E_{i,j}$。

为啥？首先，同时雇佣 $i$ 和 $j$，会增加 $E_{i,j}$ 的收益，相反，如果不同时雇佣，就不会有这 $E_{i,j}$ 的收益。其次，如果只雇佣 $i$，不雇佣 $j$，$j$ 会对 $i$ 产生影响（题目中说了），导致再损失 $E_{i,j}$ 的收益，这就是为啥边权为 $2\times E_{i,j}$。

然后是源点与经理 $i$ 进行连边，边权为多少呢？想一想，如果不雇佣 $i$，那是不是所有经理 $i$ 对经理 $j$ 做出贡献，使得所赚得的利润增加 $E_{i,j}$ 的情况都不会出现？

相信你已经知道了，源点与经理 $i$ 的边的边权就为 $\sum_{j=1}^{n}E_{i,j}$。

那经理 $i$ 与汇点的边呢？边权当然就为 $A_i$ 啦，因为如果你不雇佣经理 $i$，就不会造成 $A_i$ 的花费。

建图毕。
## 最小割
依旧最大流最小割定理，依旧最小割等于最大流。

依旧将 [P3376](https://www.luogu.com.cn/problem/P3376) 的代码薅过来。

$N\le 1000$，EK 能过我直接吃，于是选择 Dinic。

此题时限有 $2$ 秒，加不加当前弧优化都能过。
## 代码
```cpp
#include<bits/stdc++.h>
#define endl '\n'
using namespace std;
const int maxn=2e6+10;
int n,s,t;
struct node{
	int to,next,w;
}e[2*maxn];
int head[maxn],tot=1,su;
void add(int u,int v,int w){
	e[++tot].to=v;
	e[tot].w=w;
	e[tot].next=head[u];
	head[u]=tot;
}
int dep[maxn],cur[maxn];
bool bfs(){
	queue<int> q;
	memset(dep,-1,sizeof(dep));
	dep[s]=0; q.push(s);
	while(!q.empty()){
		int u=q.front(); q.pop();
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to;
			if(dep[v]==-1&&e[i].w){
				dep[v]=dep[u]+1;
				q.push(v);
			}
		}
	}
	if(dep[t]==-1) return 0;
	return 1;
}
int dfs(int u,int flow){
	if(u==t) return flow;
	int used=flow;
	for(int i=cur[u];i;i=e[i].next){
		cur[u]=i;
		int v=e[i].to;
		if(dep[v]==dep[u]+1&&e[i].w){
			int rlow=dfs(v,min(used,e[i].w));
			e[i].w-=rlow; e[i^1].w+=rlow;
			used-=rlow;
			if(used==0) break;
		}
	}
	return flow-used;
}
int dinic(){
	int ans=0;
	while(bfs()){
		memcpy(cur,head,sizeof(head));
		ans+=dfs(s,INT_MAX);
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n; s=0,t=n+1;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		add(i,t,x); add(t,i,0);
	}
	for(int i=1;i<=n;i++){
		int sum=0;
		for(int j=1;j<=n;j++){
			int x;
			cin>>x; sum+=x;
			if(i!=j) add(i,j,2*x),add(j,i,0);
		}
		add(s,i,sum); add(i,s,0);
		su+=sum;
	}
	cout<<su-dinic();
	return 0;
}
```
