图论题，看出来图论就简单了。

由于作者觉得这玩意非常像堆积木，做这个题的时候也是参照着这个做的，所以以下一个 `#` 连通块称之为“积木”。

## 图论建模

### 想到图论

这是本题最难的部分。为什么它是图论呢？

~~这是图论专题课。~~

首先暴力直接 T。

那么我们考虑分析暴力是什么过程。

首先是 bfs 找积木，这一步是 $O(nm)$，不会 T，也没法优化。

::::success[bfs 部分代码]
```
vector<char>g[N],ans[N];
int n,m;
const int dx[5]={0,-1,1,0,0};
const int dy[5]={0,0,0,-1,1};
queue<pair<int,int> >q;
vector<int>id[N],vis[N];int tot;
bool in(int x,int y){
	return 1<=x&&x<=n+2&&1<=y&&y<=m;
}
void bfs(int x,int y){
	id[x][y]=++tot;
	q.push(make_pair(x,y));
	while(!q.empty()){
		pair<int,int> pr= q.front();q.pop();
		int x=pr.fi,y=pr.se;
		if(vis[x][y])continue;
		vis[x][y]=1;
		id[x][y]=tot;
		for(int i=1,nx,ny;i<=4;i++){
			nx=x+dx[i],ny=y+dy[i];
			if(!in(nx,ny)||g[nx][ny]=='.')continue;
			q.push(make_pair(nx,ny));
		}
	}
}
```
::::

然后是暴力模拟下落。这一块是瓶颈。

我们发现暴力慢的过程在于如何寻找一个积木下落了多少。这个数值和它下面的块有关系。

这个东西具有强依赖性，只有解决下面的部分才能解决上面的。在 OI 中，你能想到什么？

DAG！DAG 就是具有强依赖性的。在拓扑排序中，我们只有先解决入度为 $0$ 的点，才能解决其他的点。这不和这玩意非常相似吗？

那我们怎么把这个问题抽象成一个 DAG 问题呢？

### 点的建模意义

点显然就是一个积木。

### 边的建模意义

那什么是边呢？我们需要在这张图上寻找积木之间的联系。

首先，如果两个积木没有覆盖同一列，就像这种：

![](https://cdn.luogu.com.cn/upload/image_hosting/atw004k9.png)

那红蓝积木之间就不可能有边，因为无论怎么下落它们都不会碰撞。

![](https://cdn.luogu.com.cn/upload/image_hosting/ue8i9uwl.png)

像这种的，红蓝积木在下落时很显然会碰撞，这就意味着他们之间有依赖，因此需要建边。

那么怎么实现建边呢？我们枚举每一列，然后从上往下，相邻的两个不同积木之间建边就好啦。

::::success[建边部分代码]
```
    int lst=0;
	for(int j=1;j<=m;j++){
		lst=0;
		for(int i=1;i<=n+2;i++){//为什么是 n+2 后面说
			if(id[i][j]!=0){
				if(lst){
					if(id[i][j]==id[lst][j]);
					else {
						add(id[i][j],id[lst][j],i-lst-1);
					}
				}
				lst=i;
			}
		}
	}
```
::::

那这样会不会红蓝之间建了一堆边（像上一个图，这张图上红蓝有很多的列重合）？会的。但是因为我们最终求最短路（后面说为什么），所以重边并不影响。

那么边权赋值为多少呢？其实相当简单。我们赋值为两块积木在这一列中间间隔了多少白块就可以了。像上一个图的第七列，红蓝之间建边的边权就是 $3$。

### 答案求解

现在我们建好了一个图！其边权说是隔了多少白块，事实上就是如果两块积木落下来叠在一块，靠上的那一块下落的距离。

那么我们最终要求解的是最终位置，显然与最短（长）路有关。

#### Problem 1：最短路还是最长路？

我们看看答案是根据什么依赖的。

![](https://cdn.luogu.com.cn/upload/image_hosting/e0sakzl8.png)

那么这个红块落到哪，显然是顶着黄块，而不是蓝块。因为黄块下落距离小，$dis$ 小。

这启示我们，是最短路问题。

#### Problem 2：求出 $dis$ 如何求出最终矩阵？

那很简单：我们新定义一个答案矩阵 $ans$，那么对每个 `#` 节点 $(i,j)$，设对应的积木编号为 $k$，那么 $(i+dis_k,j)$ 在 $ans$ 中就是 `#` 啦。

## 实现细节

### dijkstra or SPFA？

显然 dijkstra 啊。虽然我感觉这个类型的图 SPFA 不会被卡，但是万一出题人像归程出题人一样呢？

### dijkstra 起点？

这是一个很好的问题。

由于最底下的块不一定只有一个，所以我们需要建一个超级源点。

那么于是我们给这个矩阵扩充两行，第一行空，第二行自己组成一块积木。这样无论如何最后都会落到最下面的积木上，就解决了源点问题。

## 是不是 DAG？

感谢 @xiaoyiming123 提出该问题。

虽然我们想的时候是往 DAG 方向去想的，但是很不幸，这张图并不一定是一个 DAG。

例如下面的例子：

```
7 6
..####
.....#
####.#
#....#
#.####
#.....
####.. 
```

这个东西建完图就是一个环了。好消息是，我们跑的是 dijkstra，所以这并不会对正确性造成影响。

## Code

::::success[Code]

这 Code 里面一堆细节，接下来我把细节给大家一一说明。

```cpp line-numbers
#include<bits/stdc++.h>
#define fi first
#define se second
#define ll long long
using namespace std;
const int N=1000005;
vector<char>g[N],ans[N];
int n,m;
const int dx[5]={0,-1,1,0,0};
const int dy[5]={0,0,0,-1,1};
queue<pair<int,int> >q;
vector<int>id[N],vis[N];int tot;
bool in(int x,int y){
	return 1<=x&&x<=n+2&&1<=y&&y<=m;
}
void bfs(int x,int y){
	id[x][y]=++tot;
	q.push(make_pair(x,y));
	while(!q.empty()){
		pair<int,int> pr= q.front();q.pop();
		int x=pr.fi,y=pr.se;
		if(vis[x][y])continue;
		vis[x][y]=1;
		id[x][y]=tot;
		for(int i=1,nx,ny;i<=4;i++){
			nx=x+dx[i],ny=y+dy[i];
			if(!in(nx,ny)||g[nx][ny]=='.')continue;
			q.push(make_pair(nx,ny));
		}
	}
}
struct Node{
	int u,v,w,nxt;
}e[N<<1];
int head[N],cnt;
ll dis[N];
struct node{
	int pos;ll dis;
	friend bool operator <(node _,node __){
		return _.dis>__.dis;
	}
};
void add(int u,int v,int w){
	e[++cnt].u=u;
	e[cnt].v=v;
	e[cnt].w=w;
	e[cnt].nxt=head[u];
	head[u]=cnt;
}
node make_node(int pos,ll dis){
	node nn;
	nn.pos=pos;nn.dis=dis;
	return nn;
}
priority_queue<node>Q;
int vis2[N];
void dj(int s){
	memset(dis,0x3f,sizeof dis);
	dis[s]=0;
	Q.push(make_node(s,0));
	while(!Q.empty()){
		node now=Q.top();Q.pop();
		int pos=now.pos;int u=pos;
		if(vis2[pos])continue;
		vis2[pos]=1;
		for(int i=head[u],v;i;i=e[i].nxt){
			v=e[i].v;
			if(dis[v]>dis[u]+e[i].w){
				dis[v]=dis[u]+e[i].w;
				if(!vis2[v])Q.push(make_node(v,dis[v]));
			}
		}
	}
} 
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n+2;i++){
		for(int j=1;j<=m+4;j++){
			g[i].push_back(' ');
			id[i].push_back(0);
			vis[i].push_back(0);
			ans[i].push_back(' ');
		}
		if(i<=n)for(int j=1;j<=m;j++)cin>>g[i][j];
	}
	for(int j=1;j<=m;j++)g[n+1][j]='.';
	for(int j=1;j<=m;j++)g[n+2][j]='#';
	for(int i=1;i<=n+2;i++){
		for(int j=1;j<=m;j++){
			if(g[i][j]=='#'&&!id[i][j]){
				bfs(i,j);
			}
		}
	}
	int lst=0;
	for(int j=1;j<=m;j++){
		lst=0;
		for(int i=1;i<=n+2;i++){
			if(id[i][j]!=0){
				if(lst){
					if(id[i][j]==id[lst][j]);
					else {
						add(id[i][j],id[lst][j],i-lst-1);
					}
				}
				lst=i;
			}
		}
	}
	int s=id[n+2][1];
	dj(s);
	for(int i=1;i<=n+2;i++){
		for(int j=1;j<=m;j++){
			if(id[i][j]){
				ans[i+dis[id[i][j]]-1][j]='#';
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(ans[i][j]=='#')cout<<ans[i][j];
			else cout<<'.';
		}
		cout<<'\n';
	}
	return 0;
}
```

:::info[第 $7$ 和 $12$ 行，为何使用 `vector` 维护二维数组？]

原题仅仅规定 $nm\le 10^6$，可以 $n=10^6,m=1$，也可以 $n=1,m=10^6$。所以开二维数组直接炸掉。
:::

:::info[第 $79-84$ 行的意义在何？]
如果我们不给 `vector` 进行填充，直接进行 $85$ 行之后的部分，就报 RE 了。
:::

:::info[第 $102$ 行的判断有什么用？]
防止连自环。
:::

:::info[第 $116$ 行 `i+dis[id[i][j]]-1` 中 $-1$ 意义在何？]
主要是为了让 $ans$ 数组的存储答案的范围在 $[1,n]$。否则我们所有的积木全都落到 $n+2$ 行的积木上，存储答案的范围应该是 $[2,n+1]$。
:::

::::
