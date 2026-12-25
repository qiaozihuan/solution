看眼数据范围加直觉，很明显是网络最大流。

记每个英雄的编号 $a_i$，每只怪物的编号为 $b_i$，起点为 $s$，终点为 $t$。

- 每只怪物只能被杀一次：$b \xrightarrow{1} t$。
- 每个英雄向他的集合中的怪物只能杀一次 $a \xrightarrow{1} b$。
- 每个英雄只能杀一只怪物 $s \xrightarrow{1} a$。
- 有 $k$ 瓶药水，每一瓶可以让每个英雄多杀一只怪物，那么就新建一个结点 $s_1$，让 $s \xrightarrow{k} s_1$，再跟 $s$ 一样建 $s_1 \xrightarrow{1} a$。

剩下的就交给网络流模板了。

:::success[cpp]
```
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N=1e5+10,inf=2e9;
struct node{int to,nxt,w;}e[N];
int cnt=1,h[N],cur[N],dep[N];
int n,m,k,s,s1,t;
void add(int u,int v,int w){
	e[++cnt]={v,h[u],w},h[u]=cnt;
	e[++cnt]={u,h[v],0},h[v]=cnt;
}
bool bfs(){
	for(int i=1;i<=t;i++) dep[i]=inf;
	queue<int> q;
	dep[s]=0;
	cur[s]=h[s];
	q.push(s);
	while(!q.empty()){
		int u=q.front();q.pop();
		for(int i=cur[u];~i;i=e[i].nxt){
			int v=e[i].to;
			if(e[i].w&&dep[v]==inf){
				dep[v]=dep[u]+1;
				cur[v]=h[v];
				q.push(v);
				if(v==t) return true;
			}
		}
	}
	return false;
}
int dinic(int u,int mf){
	if(u==t) return mf;
	int flow=0;
	for(int i=cur[u];~i&&mf>0;i=e[i].nxt){
		cur[u]=i;
		int v=e[i].to;
		if(e[i].w>0&&(dep[v]==dep[u]+1)){
			int k=dinic(v,min(mf,e[i].w));
			if(k==0) dep[v]=inf;
			e[i].w-=k;
			e[i^1].w+=k;
			flow+=k;
			mf-=k;
		}
	}
	return flow;
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	memset(h,-1,sizeof(h));
	cin>>n>>m>>k;
	s=n+m+1,s1=n+m+2,t=n+m+3;
	add(s,s1,k);
	for(int i=1;i<=n;i++){
		int t;cin>>t;
		add(s,i,1);
		add(s1,i,1);
		for(int j=1;j<=t;j++){
			int x;cin>>x;
			add(i,x+n,1);
		}
	}
	for(int i=1;i<=m;i++) add(i+n,t,1);
	int flow=0;
	while(bfs()) flow+=dinic(s,2e9);
	cout<<flow<<"\n";
	return 0;
}
```
:::
