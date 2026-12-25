[![](https://img.shields.io/badge/Luogu-P3877-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P3877)

居然不会写，典型 trick 加训！/咦

## Solution

寻找一下无解的情况。首先，环形经过一个点要有进有出。所以跟它相邻的空地要有至少两个。其次，我们可以将空地黑白染色，如果黑色格子数量不等于白色格子数量，也会死。因为一个环是黑白黑白这样走的。

然后结束了吗？还有一些无解的没那么简单，考虑用网络流判。正常情况下一个格子跑完以后有两个邻居。也就是说考虑二分图最大匹配，黑点连白点，边权为 $1$，黑点连源点，白点连汇点，这两个边权都为 $2$，因为有两个邻居。

跑完以后判一下最大流是不是黑点两倍就可以了。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
struct node{int u,v,w;};
int T,n,m,s,t=901,flag[905],d[905];
int fx[5]={0,1,0,-1,0};
int fy[5]={0,0,1,0,-1};
char ch[35][35];
bool vis[905];
vector<node> edges;
vector<int> e[905];
queue<int> q;
int f(int i,int j){return (i-1)*m+j;}
bool check(int i,int j){
	if(!i||!j||i>n||j>m||ch[i][j]=='#') return 0;
	return 1;
}
void add(int u,int v,int w){
	edges.push_back({u,v,w});
	edges.push_back({v,u,0});
	e[u].push_back(edges.size()-2);
	e[v].push_back(edges.size()-1);
}
bool bfs(){
	memset(d,0,sizeof d);
	while(!q.empty()) q.pop();
	q.push(s),d[s]=1;
	while(!q.empty()){
		int u=q.front();q.pop();
		for(auto to:e[u]){
			int v=edges[to].v;
			if(!d[v]&&edges[to].w){
				d[v]=d[u]+1;
				q.push(v);
				if(v==t) return 1;
			}
		}
	}
	return 0;
}
int dfs(int u,int flow){
	if(u==t) return flow;
	int sum=0;
	for(int i = flag[u];i<e[u].size();i++){
		flag[u]=i;
		int v=edges[e[u][i]].v;
		if(edges[e[u][i]].w&&d[v]==d[u]+1){
			int tmp=dfs(v,min(flow,edges[e[u][i]].w));
			sum+=tmp,flow-=tmp,edges[e[u][i]].w-=tmp,edges[e[u][i]^1].w+=tmp;
			if(!flow) break;
		}
	}
	if(!sum) d[u]=-1;
	return sum;
}
int dinic(){
	int ans=0;
	while(bfs()){
		memset(flag,0,sizeof flag);
		ans+=dfs(s,1e9);
	}
	return ans;
}
string solve(){
	cin>>n>>m;
	for(int i = 1;i<=n;i++)
		for(int j = 1;j<=m;j++)
			cin>>ch[i][j];
	edges.clear();
	for(int i = s;i<=t;i++) e[i].clear();
	for(int i = 1;i<=n;i++){
		for(int j = 1;j<=m;j++){
			if(ch[i][j]=='#') continue;
			int sum=0;
			for(int k = 1;k<=4;k++) sum+=check(i+fx[k],j+fy[k]);
			if(sum<=1) return "NO";
		}
	}
	int sum1=0,sum2=0;
	for(int i = 1;i<=n;i++)
		for(int j = 1;j<=m;j++)
			if((i+j)%2&&ch[i][j]=='.')
				add(s,f(i,j),2),sum1++;
			else if(ch[i][j]=='.')
				add(f(i,j),t,2),sum2++;
	if(sum1!=sum2) return "NO";
	for(int i = 1;i<=n;i++)
		for(int j = 1;j<=m;j++)
			if(ch[i][j]=='.'&&(i+j)%2)
				for(int k = 1;k<=4;k++)
					if(check(i+fx[k],j+fy[k]))
						add(f(i,j),f(i+fx[k],j+fy[k]),1);
	if(dinic()==sum1*2) return "YES";
	return "NO";
}
int main(){
	cin>>T;
	while(T--) cout<<solve()<<'\n';
	return 0;
}
