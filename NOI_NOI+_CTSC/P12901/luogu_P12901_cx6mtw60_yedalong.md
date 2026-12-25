下文的一轮代表在按若干个按钮后清空。

如果一个密码 $x$ 可以在密码 $y$ 之后继续操作得到（不清空），那么 $x$ 包含 $y$。

所以我们根据包含关系建图。然后把图分成几条不重合的链，一条链代表一轮。那么这条链上除了链尾的其他点都不会占用操作次数。我们大胆猜测：最优情况下一定是这张图的最小路径覆盖。这里简单证明一下：如果不是最小路径覆盖，那么一定可以通过增广消掉某条链，并且其他链尾也不可能增加。因此最小路径覆盖是最优的。

然后这时候我没带脑子，直接使用了网络流，最后 WA 了。为什么呢？因为这个其实是有优先关系的。$1$ 的个数越多的点，应当更优先的去扔到链里面。因此我们考虑费用流。$x\rightarrow y$ 的费用就是 $x$ 的 $1$ 的个数，然后跑最大费用最大流即可。
:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
struct node{int u,v,w,c;};
int n,d,s,t=2050,a[1025],dis[2051],flag[2051];
char ch;
bool vis[2051];
vector<node> edges;
vector<int> e[2051],ans;
queue<int> q;
void add(int u,int v,int w,int c){
	edges.push_back({u,v,w,c});
	edges.push_back({v,u,0,-c});
	e[u].push_back(edges.size()-2);
	e[v].push_back(edges.size()-1);
}
bool SPFA(){
	memset(dis,0x3f,sizeof dis);
	q.push(s),dis[s]=0;
	while(!q.empty()){
		int u=q.front();q.pop();
		vis[u]=0;
		for(auto to:e[u]){
			int v=edges[to].v;
			if(edges[to].w&&dis[v]>dis[u]+edges[to].c){
				dis[v]=dis[u]+edges[to].c;
				if(!vis[v]) vis[v]=1,q.push(v);
			}
		}
	}
	return dis[t]<1e9;
}
int dfs(int u,int flow){
	if(u==t) return flow;
	int sum=0;
	vis[u]=1;
	for(int i = flag[u];i<e[u].size();i++){
		int v=edges[e[u][i]].v;
		flag[u]=i;
		if(!vis[v]&&dis[v]==dis[u]+edges[e[u][i]].c&&edges[e[u][i]].w){
			int tmp=dfs(v,min(flow,edges[e[u][i]].w));
			edges[e[u][i]].w-=tmp,edges[e[u][i]^1].w+=tmp,flow-=tmp,sum+=tmp;
			if(!flow) break;
		}
	}
	vis[u]=0;
	if(!sum) dis[u]=-1;
	return sum;
}
void dinic(){
	while(SPFA()){
		memset(flag,0,sizeof flag);
		dfs(s,1e9);
	}
}
void work(int now,int last){
	for(int i = 1;i<=d;i++)
		if(((a[now]>>d-i)&1)^((last>>d-i&1)))
			ans.push_back(i);
	for(auto to:e[now])
		if(edges[to].v>n&&!edges[to].w)
			work(edges[to].v-n,a[now]);
}
int main(){
	cin>>d>>n;
	for(int i = 1;i<=n;i++)
		for(int j = 1;j<=d;j++)
			cin>>ch,a[i]=(a[i]<<1)+(ch^48);
	for(int i = 1;i<=n;i++) add(s,i,1,0),add(i+n,t,1,0);
	for(int i = 1;i<=n;i++)
		for(int j = 1;j<=n;j++)
			if(i!=j&&(a[i]&a[j])==a[j])
				add(j,i+n,1,-__builtin_popcount(a[j]));
	dinic();
	for(int i = 1;i<=n;i++)
		if(edges[e[i+n][0]].w)
			work(i,0),ans.push_back(-1);
	cout<<ans.size()-1<<'\n';
	for(int i = 0;i<ans.size()-1;i++)
		if(ans[i]==-1) cout<<"R ";
		else cout<<ans[i]-1<<' ';
	return 0;
}
