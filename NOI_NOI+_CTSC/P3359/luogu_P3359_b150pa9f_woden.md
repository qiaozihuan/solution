## 题意
给定一棵树，依次删边，求出初始时和删去每一条边后满足两点间路径上所有边权异或和为 $0$ 的点对数量。
## 思路
### 1
我们考虑正难则反，将初始的图看作一堆孤点，依次加边。
### 2
由于我们只关心是否连通以及连通块内的整体信息，所以我们考虑使用并查集，并使用启发式合并以减小复杂度。
### 3
在合并两个连通块时计算分别位于两个连通块内的点对数量，这样合并后就相当于把这个大连通块的答案求出来了。

考虑如何计算：
![](https://cdn.luogu.com.cn/upload/image_hosting/2eii1szq.png)
如图，红绿分别表示两个连通块，颜色深的点为根。

我们对于一个连通块中的每个点 $u$ 考虑另一个联通块中的点 $v$ 是否满足条件，假设我们选择点 $6$ 和 $2$。

设 $2$ 和 $4$ 间新连的边权值为 $w$，$dis_u$ 表示节点 $u$ 到它对应的根的距离，则有 $w\oplus dis_4\oplus dis_6=0$，由异或的性质得 $dis_4\oplus w=dis_6$。

因此，我们只需遍历一遍即可找出满足 $dis_4\oplus dis_u\oplus w=0$ 的点的个数。

考虑除 $2$ 以外的点怎么办。

这时我们发现，我们可以在遍历绿色连通块的同时维护边权异或和（记为 $w_0=dis_2\oplus w\oplus dis_4\oplus\cdots$），则在遍历到点 $u$ 时，符合条件的点 $v$ 满足 $dis_v\oplus w_0=0$ 即 $dis_v=w_0$。

因此我们只需提前将每个连通块中的 $dis$ 预处理出来，就可以在遍历一遍的时候完成计算。
### 4 过程
倒序加边，对于每一条边先计算答案，再重新处理 $dis$ 等信息即可。
## code
码字不易，真的不易，点个赞再走吧！
:::success[this]
```cpp
const int N=1e5+99;
int n;
struct Edge{
	int u,v,w;
}E[N];
int que[N];
int fa[N];
int siz[N];
unordered_map<int,int>Dis[N];
int dis[N];
int ans[N];
struct edge{
	int v,w;
};
vector<edge>e[N];
int find(int x){
	return x==fa[x]?x:fa[x]=find(fa[x]);
}
void dfs1(int u,int fat,int w,int idx){
	int fu=find(fat);
	ans[idx]+=Dis[fu][w];
	dis[u]=w;
	fa[u]=fa[fu];
	Dis[u].clear();
	for(auto i:e[u]){
		int v=i.v;
		if(v==fat){
			continue;
		}
		dfs1(v,u,w^i.w,idx);
	}
}
void dfs2(int u,int fa){
	int fu=find(u);
	Dis[fu][dis[u]]++;
	siz[fu]++;
	for(auto i:e[u]){
		int v=i.v;
		if(v==fa){
			continue;
		}
		dfs2(v,u);
	}
}
void merge(int x,int y,int idx){
	int u=find(x),v=find(y);
	if(siz[u]<siz[v]){
		dfs1(x,y,dis[y]^(E[que[idx]].w),idx);
		dfs2(x,y);
	}else{
		dfs1(y,x,dis[x]^(E[que[idx]].w),idx);
		dfs2(y,x);
	}	
}
signed main(){
	fst;
	cin>>n;
	for(int i=1;i<n;i++){
		cin>>E[i].u>>E[i].v>>E[i].w;
	}
	for(int i=1;i<n;i++){
		cin>>que[i]; 
	}
	for(int i=1;i<=n;i++){
		fa[i]=i;
		dis[i]=0;
		Dis[i][0]=1;
		siz[i]=1;
	}
	for(int i=n-1;i;i--){
		int u=E[que[i]].u,v=E[que[i]].v,w=E[que[i]].w;
		ans[i]=ans[i+1];
		e[u].push_back({v,w});
		e[v].push_back({u,w});
		merge(u,v,i);
	}
	for(int i=1;i<=n;i++){
		cout<<ans[i]<<endl;
	}
	return 0;
}
```
:::
