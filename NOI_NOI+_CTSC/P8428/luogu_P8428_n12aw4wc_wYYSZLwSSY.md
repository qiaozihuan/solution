## 题意
给定 $n$ 个点的树，树上有 $k$ 个关键点，你可以选取若干个点（可以是关键点），每个点可以覆盖离自己最近的关键点（如有多个则都可以覆盖）。最小化选取的点数，使得每个关键点都可以覆盖到，输出方案。

$1\le k \le n \le 5 \times 10^5$。

## 题解

### 基本思路

好题，比较巧妙。

首先它是树上覆盖问题，有一个[经典的贪心策略](https://www.luogu.com.cn/problem/P3942)。每次选取没有覆盖深度最深的点，选取可以覆盖它的最远祖先。

简单想一下这为什么是对的。

对于还没有任何点被覆盖的时候，你一定要覆盖最深的点，所以思考怎样覆盖最深的点使得利益最大。

一种策略是找祖先，另外一种是找祖先的兄弟子树中的一个点选取（找子树肯定不优，这个就不谈了）。显然，前一种策略是不劣于后一种的（而且这种优秀是“包含”的）。设想，你选取一个点，可能覆盖的是最深的点，最深的点的祖先，最深的祖先的子树中的点。假设另一种更优，一定是它还可以覆盖兄弟子树中的某个点（而前一种不能），或者可以兼顾兄弟的兄弟和祖先（而前一种不能），这与你要覆盖的点是最深的点是矛盾的。

稍微画个图：

![](https://cdn.luogu.com.cn/upload/image_hosting/d7x80plv.png)

找祖先找最浅的也可以尽可能地覆盖更多的点，这不言而喻。

而对于有一些点被覆盖的情况，可以认为已被覆盖的点不存在，也可以用上面的贪心策略。这样，贪心策略就是正确的。

### $n \le 2000$ 的做法

根据上面的贪心策略，先计算出每个点到最近关键点的距离，称为 $dis_x$，这是多起点最短路，随便用说明方法都可以。然后将关键点根据深度从大到小排序，依次考虑。如果该点被覆盖过了，则跳过，否则选取最浅的可以覆盖它的祖先，并标记可以同时覆盖到的点。

时间复杂度 $O(nk)$，跳祖先是均摊的，瓶颈在于标记点。

### 正解

思考怎么优化这个过程。假设选取的祖先是 $x$，我们要标记的点是距离 $x$ 不超过 $dis_x$ 的点。这些点一部分是 $x$ 的子树，另一部分不是。对于前一种，暴力标记，中看到一个被标记的点就返回。这样不会遗漏，因为可能遗漏的一定是深度更深的点，而这不满足枚举覆盖的点是最深的点这一原则。

那么第二种能否这样做？然而并不能，例如：

![](https://cdn.luogu.com.cn/upload/image_hosting/ws2zaedq.png)

假设 $dis_x$ 为 $3$，$dis_y$ 为 $2$。我们首先选取了 $x$，将若干点标记后选取 $y$。当标记 $y$ 的祖先时，因为 $y$ 的父亲已经被标记，就不会再向上标记，这样就漏掉了 $y$ 的祖父节点。

正确的做法是，走第二类节点时，需要关注是否有 $dis_{to} \le last-1$ （这里等价于 $dis_{to} = last-1$，原因显然），其中 $last$ 表示走到某个节点 $dis_x$ 还剩下的（说的有点抽象，可以看代码）。如果没有，则不去 $to$。也就是说，当离 $to$ 最近的关键点不是 $x$ 所能覆盖的时候，就不去标点。这样一来，就避免了上述情况。其他部分处理和第一类节点一样。

这样时间复杂度为 $O(n+k\log k)$，可以通过本题。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int num;
int hd[500005];
int dis[500005];
int deep[500005];
int bl[500005];
int vis[500005];
int x,n,k,u,v;
bool bll[500005];
int fat[500005];
vector<int>ans,xl;
struct P{int nxt,to;}line[1000006];
void add(int x,int y){
	++num;
	line[num]={hd[x],y};
	hd[x]=num;
	return ;
}
using pi=pair<int,int>;
priority_queue<pi,vector<pi>,greater<pi> >dl;
void dij(){
	while(dl.size()){
		int tp=dl.top().second;
		dl.pop();
		if(vis[tp])continue;
		vis[tp]=1;
		for(int i=hd[tp];i;i=line[i].nxt){
			int to=line[i].to;
			if(dis[to]>dis[tp]+1){
				dis[to]=dis[tp]+1;
				dl.push({dis[to],to});
			}
		}
	}
	return ;
}
void dfs(int x,int fa){
	fat[x]=fa;
	deep[x]=deep[fa]+1;
	for(int i=hd[x];i;i=line[i].nxt){
		int to=line[i].to;
		if(to==fa)continue;
		dfs(to,x);
	}
	return ;
}
void dfs1(int x,int fa,int last){
	bl[x]=1;
	if(!last)return ;
	for(int i=hd[x];i;i=line[i].nxt){
		int to=line[i].to;
		if(bl[to] or dis[to]>last-1)continue;//这里是关键
		dfs1(to,x,last-1);
	}
	return;
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>k;
	for(int i=1;i<n;++i){
		cin>>u>>v;
		add(u,v);
		add(v,u);
	}
	memset(dis,0x3f,sizeof(dis));
	for(int i=1;i<=k;++i){
		cin>>x;
		dis[x]=0;
		dl.push({0,x});
		xl.push_back(x);
	}
	dij();//这里用了 dij 不过没有必要
	dfs(1,0);
	auto cmp=[&](int x,int y)->bool{return deep[x]>deep[y];};
	sort(xl.begin(),xl.end(),cmp);
	for(auto x:xl){
		if(bl[x] or bll[x])continue;
		int tp=x;
		while(fat[tp] and dis[fat[tp]]==deep[x]-deep[fat[tp]])tp=fat[tp];
		dfs1(tp,fat[tp],dis[tp]);
		ans.push_back(tp);
	}
	cout<<ans.size()<<'\n';
	for(auto x:ans)cout<<x<<' ';
	return 0;
}
```
