看见仙人掌图，我觉得有很大概率是用圆方树做。

### 1. 构建圆方树

圆方树的构建：我们把一个图的所有点双连通分量缩成方点，圆点就是原来的点，圆点向其在原图中所在的点双连通分量对应的方点连边，就构成了圆方树。

圆方树的性质：
1. 是一棵树。
2. 圆点只和方点相邻，方点只和圆点相邻。
3. 点的个数至多为原图中点个数的两倍减一。

具体怎么写呢？我们在求点双连通分量的时候，就可以顺便求出圆方树。在找到点双连通分量的时候，新建节点，让点双上所有点都与它连边即可。

```cpp
void tar(int x){
	low[x]=dfn[x]=++c;s[++t]=x;
	for(auto y:v[x])
		if(!dfn[y]){
			tar(y);low[x]=min(low[x],low[y]);
			if(low[y]==dfn[x]){
				k++;
				do{e[s[t]].Z(k);e[k].Z(s[t]);}while(s[t--]!=y);
				e[x].Z(k);e[k].Z(x);
			}
		}else low[x]=min(low[x],dfn[y]);
}
```

### 2. 本题做法

注意到我们是要求最短路，所以大致思路就是把图改成圆方树，赋上特定的边权，然后研究树上两点距离。我们考虑如何给圆方树赋值。我们可以处理出以 $1$ 为根时每个方点 $x$ 的父亲圆点 $f_x$，然后所有在这个点双里的点到 $1$ 号节点的路径都必须经过 $f_x$，这是因为两个点双最多只有一个公共点。

所以我们将这个点双里的圆点和 $x$ 之间的边权设置为该圆点到 $f_x$ 的最短路，然后仙人掌上两点的最短路可以转化为一些这种最短路的和。这个最短路怎么求呢？注意到仙人掌“一条边最多只在一个简单回路上”的性质，每一个点双都必定是一个环。那么我们把每个环分别遍历，对于每个点 $y$，预处理出它与 $f_x$ 一个方向的距离以及环的长度，然后 $y$ 距离 $f_x$ 的最短路就是两个方向距离的最小值。这里具体实现，我是用了 `map`，$a_{\{i,x\}}$ 记录一个点 $i$ 在不在点双 $x$ 上，记录好后就用这个遍历，$p_{\{i,x\}}$ 记录一个方向上 $i$ 距离 $f_x$ 的距离。特别地，$p_{\{f_x,x\}}$ 记录的是 $x$ 所对应的环的长度。遍历的时候，记得特判大小为 $2$ 的点双。因为每个点双都是环，所以我们知道所有点双的大小之和为 $m$，从而两个 `map` 中都只会有 $m$ 个元素，这一部分时间复杂度 $O(m\log m)$。

然后就是查询 $u,v$ 之间最短路了。我们分类讨论圆方树上 $u,v$ 的最近公共祖先是圆点还是方点。如果是圆点，那么答案就是沿途的所有边权之和。如果是方点，那么我们在进行倍增求最近公共祖先 $lc$ 时可以分别求出 $lc$ 在 $u,v$ 方向的儿子节点 $U,V$，那么答案就是 $u$ 到 $U$ 的边权和加上 $v$ 到 $V$ 的边权和再加上 $U$ 到 $V$ 在环上的两段距离中较小的一段。

### 3. 代码

```cpp
#include<bits/stdc++.h>
#define Z push_back
#define F first
#define S second
using namespace std;
const int _=2e4+5;
int l[_],d[_],s[_],f[15][_],dep[_],dis[_],z[_],c,t,n,m,q,k;
vector<pair<int,int> >e[_],v[_];
map<pair<int,int>,int>a,p;
void tar(int x){
	l[x]=d[x]=++c;s[++t]=x;
	for(auto i:v[x])
		if(!d[i.F]){
			tar(i.F);l[x]=min(l[x],l[i.F]);
			if(l[i.F]==d[x]){
				k++;
				do{e[s[t]].Z({k,0});e[k].Z({s[t],0});}while(s[t--]!=i.F);
				e[x].Z({k,0});e[k].Z({x,0});
			}
		}else l[x]=min(l[x],d[i.F]);
}
void dfs0(int x,int fa){
	f[0][x]=fa;
	for(int i=1;i<=14;i++)f[i][x]=f[i-1][f[i-1][x]];
	for(auto i:e[x])
		if(i.F!=fa)dfs0(i.F,x);
}
void dfs1(int x,int fa,int op,int ds){
	p[{x,op}]=p[{fa,op}]+ds;
	if(x==f[0][op])return;
	for(auto i:v[x])
		if((i.F!=fa||z[op]==2)&&a[{i.F,op}])dfs1(i.F,x,op,i.S);
}
void dfs2(int x,int ds){
	dep[x]=dep[f[0][x]]+1;dis[x]=dis[f[0][x]]+ds;
	for(auto i:e[x])
		if(i.F!=f[0][x])dfs2(i.F,i.S);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;k=n;
	for(int i=1,x,y,z;i<=m;i++)cin>>x>>y>>z,v[x].Z({y,z}),v[y].Z({x,z});
	tar(1);dfs0(1,0);
	for(int i=n+1;i<=k;i++)
		for(auto j:e[i])a[{j.F,i}]=1,z[i]++;
	for(int i=n+1;i<=k;i++)
		for(auto j:v[f[0][i]])
			if(a[{j.F,i}]){
				dfs1(j.F,f[0][i],i,j.S);
				break;
			}
	for(int i=1;i<=k;i++)
		for(auto &j:e[i])
			if(i<=n)j.S=min(p[{i,j.F}],p[{f[0][j.F],j.F}]-p[{i,j.F}]);
			else j.S=min(p[{j.F,i}],p[{f[0][i],i}]-p[{j.F,i}]);
	dfs2(1,0);
	for(int x,y,X,Y,o,C;q;q--){
		cin>>x>>y;X=x;Y=y;
		if(dep[x]>dep[y])swap(x,y);
		for(int i=14;~i;i--)
			if(dep[f[i][y]]>=dep[x])y=f[i][y];
		if(x==y)cout<<abs(dis[X]-dis[Y])<<'\n';
		else{
			for(int i=14;~i;i--)
				if(f[i][x]!=f[i][y])x=f[i][x],y=f[i][y];
			C=f[0][x];
			if(C<=n)cout<<dis[X]+dis[Y]-2*dis[C]<<'\n';
			else o=abs(p[{x,C}]-p[{y,C}]),cout<<dis[X]-dis[x]+dis[Y]-dis[y]+min(o,p[{f[0][C],C}]-o)<<'\n';
		}
	}
	return 0;
}
```

总时间复杂度 $O((n+q)\log n+m\log m)$，空间复杂度 $O(n\log n+m)$。
