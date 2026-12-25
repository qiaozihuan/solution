### 题意：
有 $n$ 个英雄，$m$ 只怪兽，每个英雄初始可以击杀一只怪兽。有 $k$ 瓶药水，一个英雄 **最多用一瓶药水**，使用后可以再击杀一只怪兽。求最多能击杀多少只怪兽。
### 题目分析：
你不难发现这个问题可以用最大流解决，再看到 $n,m\leq 500$ 就可以确信了。现在考虑如何建图，一开始你可能想到把起点到其虚点的初始流量设为 $n+k$，然后虚点到每个英雄的流量设为 $2$，然后你就会发现第四个点始终会挂。那么问题出在哪呢？你把英雄和药水一起计算，你就相当于把英雄当作了药水，但是当这个英雄无法击杀时，他不能作为药水，帮助其他英雄再击杀一个，所以这样建就会出错。

那么如何正确建图呢？就考虑把英雄和药水分开放，英雄和药水分别单独建一个虚点，很显然起点连向英雄虚点的流量为 $n$，起点连向药水虚点的流量为 $k$。由于一个英雄初始能击杀 $1$ 只怪物，最多服用 $1$ 瓶药水再击杀一只，那么虚点向每个英雄的连边流量均为 $1$，英雄向每只能被其击杀怪兽连边流量也为 $1$。由于每只怪兽只能被击杀一次，所以每只怪兽连向终点的流量只能为 $1$。建完图跑最大流即可。

注意边数可能有 $10^5$，数组开大一点。
### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10,M=5e2+10,INF=1e9;
int n,m,k,head[N],s,t,cnt=0,tot=1,people[M],monster[M];
struct node{
	int to,nxt,f;
}edge[N];
inline void add(int u,int v,int f){
	edge[++tot]={v,head[u],f};
	head[u]=tot;
	edge[++tot]={u,head[v],0};
	head[v]=tot;
}
int dep[N],cur[N];
bool vis[N];
inline bool bfs(){
	for(int i=0;i<=cnt;i++) dep[i]=vis[i]=0;
	queue<int> q;
	q.push(s);
	vis[s]=1;
	while(!q.empty()){
		int now=q.front();
		q.pop();
		cur[now]=head[now];
		for(int i=head[now];i;i=edge[i].nxt){
			int to=edge[i].to,f=edge[i].f;
			if(!vis[to] &&f){
				vis[to]=1;
				dep[to]=dep[now]+1;
				q.push(to);
			}
		}
	}
	return (vis[t]);
}
inline int dfs(int st,int limit){
	if(st==t || limit==0) return limit;
	int F=0;
	for(int i=cur[st];i;i=edge[i].nxt){
		cur[st]=i;
		int to=edge[i].to,f=edge[i].f;
		if(dep[to]==dep[st]+1 && f){
			int t=dfs(to,min(limit-F,f));
			if(t){
				edge[i].f-=t;
				edge[i^1].f+=t;
				F+=t;
			}else dep[to]=-1;
		}
	} 
	return F;
}
inline int dinic(){
	int f=0,r=0;
	while(bfs()){
		while(r=dfs(s,INF)) f+=r;
	}
	return f;
}
int main(){
    cin.tie(0);cout.tie(0);
    ios::sync_with_stdio(false);
    cin>>n>>m>>k;
    s=0,t=++cnt;
    int dot=++cnt;
    add(dot,t,n+k);
    for(int i=1;i<=m;i++){
    	monster[i]=++cnt;
    	add(monster[i],dot,1);
	} 
	dot=++cnt;
	add(s,dot,n);
	int dotm=++cnt;
	add(s,dotm,k);
    for(int i=1,num;i<=n;i++){
    	cin>>num;
		people[i]=++cnt;
    	add(dot,people[i],1);
    	add(dotm,people[i],1);
    	for(int j=1,kill;j<=num;j++){
    		cin>>kill;
    		add(people[i],monster[kill],1);
		}
	}
	cout<<dinic();
	return 0;
}

```
