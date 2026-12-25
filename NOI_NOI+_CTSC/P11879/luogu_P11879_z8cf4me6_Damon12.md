## P11879 [威海市赛2024] 速成之道题解

对于我这种蒟蒻来说，有些时候建模太难了。于是我点开了题解，看了大佬们讲的，还是不知道为何那样建模，于是用了一上午想这题，想通了 QwQ。

~~于是好心的我来发篇题解帮助后人。~~

---
由于题目给的信息相当于是点权，但是点权不好处理，于是就要拆点。为了叙述方便，令 $x$ 拆点后为 $x_{in}$ 与 $x_{out}$。

然后我们倒推，由于最后的流要流到 $X_{out}$，于是有两种方案可选。
1. 直接学习 $X$，花费时间为 $b_X$。
2. 学习 $X$ 的前置知识，假设要花费 $c_X$ 的时间，再加上 $a_X$。

于是结果为 $\min(c_X+a_X,b_X)$，刚好符合网络流里“串联”的性质。继续倒推 $c_X$ 的值，就是所有连向 $X$ 的点的边权和。设 $p$ 为连向 $X$ 的任意一点，$U$ 为直接连向 $X$ 的所有边的集合，拆点后可将 $X_{in}$ 与 $p_{out}$ 视作同一点，于是：
$$c_X=\sum_{u\in U}^{} c_u$$
刚好符合网络流的“并联”性质。每个点同理推下去，很容易发现 $x_{in}$ 与 $x_{out}$ 之间边权应该为 $b_x$，由于 $X_{in}$ 与 $p_{out}$ 视作了同一点，所以 $X_{in}$ 与 $p_{out}$ 之间的边权应为 $\infty$。

这时候我们画个局部图![局部图](https://cdn.luogu.com.cn/upload/image_hosting/1gni0251.png)我们发现应该还要加一个 $a_x$ ，那这个点应该由谁来承担呢，可以建个超级源点 $S$ ，$S$ 把每个点全部连上，边权为 $a_x$。

这样，我们所有的点就都连完了，我们连最小割的知识点都没用上，网络流用 $dinic$。

### 理一下思路
1. 读入 $n,m$。
2. 对于每个 $x,y$，把 $x_{out}$ 连向 $y_{in}$，边权 $\infty$。
3. 让 $S$ 连上每个 $i$，边权 $a_i$。
4. 对于每个 $i$，让 $i_{in}$ 连上 $i_{out}$，边权 $b_i$。

#### AC code
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pb push_back
#define inf 1e18
using namespace std;
const int N=205;
struct node{
	int v,r;
	ll w;
};
int n,m,s,t;
vector<vector<node> >adj(N);
vector<int> ptr(N),level(N);
void add(int u,int v,int w){
	adj[u].pb((node){v,adj[v].size(),w});
	adj[v].pb((node){u,adj[u].size()-1,0});
	return ;
}
bool bfs(int s,int t){
    fill(level.begin(),level.end(),-1);
	level[s]=0;
	queue<int>q;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(node v:adj[u]){
			if(level[v.v]==-1 && v.w>0){
				level[v.v]=level[u]+1;
				if(v.v==t)return 1;
				q.push(v.v);
			}
		}
	}
	return 0;
}
ll dfs(int u,int t,ll flow){
	if(u==t)return flow;
	for(int &i=ptr[u];i<adj[u].size();i++){
		node &e=adj[u][i];
		if(level[e.v]==level[u]+1 && e.w>0){
			ll nflow=dfs(e.v,t,min(flow,e.w));
			if(nflow>0){
				e.w-=nflow;
				adj[e.v][e.r].w+=nflow;
				return nflow;
			}
		}
	}
	return 0;
}
ll din(int s,int t,int n){
	ll maxflow=0;
	adj.resize(n);ptr.resize(n);level.resize(n);
	while(bfs(s,t)){
		fill(ptr.begin(),ptr.end(),0);
		while(ll flow=dfs(s,t,inf)){
			maxflow+=flow;
		}
	}
	return maxflow;
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		add(x+n,y,inf);
	}
	for(int i=1;i<=n;i++){
		int a;
		cin>>a;
		add(0,i,a);//超级源点 S 的编号为 0
	}
	for(int i=1;i<=n;i++){
		int b;
		cin>>b;
		add(i,i+n,b);//拆点会吧，(i+n)就是 i 的“out”节点
	}
	int X;
	cin>>X;
	cout<<din(0,X+n,n*2+1)<<"\n";//n*2 是总节点数，(X+n)是 X 的“out”节点
	return 0;
}
```

记得数组开两倍 QwQ。
