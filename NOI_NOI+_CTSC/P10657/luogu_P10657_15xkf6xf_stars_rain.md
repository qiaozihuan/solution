### 题目大意
动态加边，求边双连通分量。

### 思路

如果不输出数字，那么就是并查集维护连通块。由于路径压缩，大概率无法处理环上的问题。因此考虑**启发式合并**。

并查集维护三个变量。

$d[x]$ 表示 $x$ 到根节点的深度。

$cnt[x]$ 表示以 $x$ 为根的环，环上节点个数。

$fa[x]$ 表示 $x$ 的父亲或者$x$所在环，环的根节点 。

辅助数组。

$vis[x]$ 表示 $x$ 是否在一个环上。

分为三个部分：**①不属于同一棵树的合并 ②属于同一棵树的查询 ③并查集维护**。

#### 1.不属于同一棵树的合并
我们按照深度合并，将深度浅的接到深度深y上。假如深度浅节点是 $x$ ，深度深的是 $y$ ，我们将 $x$ 所在的树修改为**以$x$为根**的树。保证一定是 **$x$ 连接到 $y$**。

:::::info[代码]{close}

```cpp
void fa_x(int x){ // 修改根节点为x
	if(fa[x] == x) return;
	fa_x(fa[x]);
	fa[fa[x]] = x; 
}

void merge(int x,int y){
	int tx = find(x), ty = find(y);
	if(tx != ty){
		if(d[x] < d[y]){
			swap(x,y);
			swap(tx,ty);
		}
		fa_x(x); // 修改父亲
		fa[x] = y; // 连上与y的边
	}else ...
}
```
:::::	
#### 2.属于同一棵树的查询
想法就简单了。设两个节点为 $x$ 和 $y$ ，将$x$ 到 $lca(x,y)$ 和 $y$ 到 $lca(x,y)$ 路径上所有节点的父亲，设置为 $lca(x,y)$ 并打上标记。

打标记的原因，是**将环上的节点全部移除**。统计答案时不会重复。

路径上节点的儿子，全部移动到 $lca(x,y)$ 下方（找父亲时可处理）。

由于查询操作和属于同一棵树的合并操作一样，都是去维护边双，所以只写查询即可。

:::::info[代码]{close}

```cpp
void add(int x,int y){ // 路径节点打标记
	if(x == y) return ;
	if(d[x] < d[y]){
		add(fa[y],x);
		vis[y] = 1;
	}
	if(d[x] > d[y]){
		add(fa[x],y);
		vis[x] = 1;
	}
	if(d[x] == d[y]){
		add(fa[x],fa[y]);
		vis[x] = vis[y] = 1;
	}
}
int query(int x,int y){ // 查询 环上节点数量
	if(x == y) return cnt[x];
	if(d[x] < d[y]) return query(fa[y],x)+cnt[y];
	if(d[x] > d[y]) return query(fa[x],y)+cnt[x];
	if(d[x] == d[y]) return query(fa[x],fa[y])+cnt[x]+cnt[y];
	return 0;
}
int at(int x){ // 路径压缩
	if(vis[x] == 0) return x; // 打过标记，直接将父亲变为 lca
	return fa[x] = at(fa[x]);
}
int ask(int x,int y){
	at(x),at(y);//更新父亲节点
	find(x),find(y); // 主要目的是更新 d 和 cnt
	int ans = 0;
	ans = query(x,y); // 查询
	add(x,y); // 路径标记
	find(x),find(y); // 同样更新 d 和 cnt
	return ans;
}
void merge(int x,int y){
	int tx = find(x), ty = find(y);
	if(tx == ty){
		ask(x,y); // 因为跟查询操作差不多，所以就调用了
	}else{
		if(d[x] < d[y]){
			swap(x,y);
			swap(tx,ty);
		}
		fa_x(x); // 修改父亲
		fa[x] = y; // 连上与y的边
	}
}
```
:::::	
#### 3.并查集维护

若 $x$ 被标记过，那么它上方的节点一定有一是 $x$ 所在环的根，我们将值传上去，并将当前的清空。

同时，如果 $x$ 的父节点是被标记过，那么 $x$ 父节点更新为 $x$ 父节点的父节点。因为 $x$ 的父节点一定是经过修缮的。 

:::::info[代码]{close}
```cpp
int find(int x){
	if(vis[x]){
		cnt[fa[x]] += cnt[x];
		cnt[x] = 0;
	}
	if(fa[x] == x) return x;
	int prt = find(fa[x]);
	if(vis[fa[x]]){
		fa[x] = fa[fa[x]];
	}
	d[x] = d[fa[x]] + 1;
	return prt;
}
```
:::::	

现在可以通过样例，但存在了一个致命的错误。

**在合并时，$x$ 连接一条边到 $y$ ，但 $x$ 可能是已经被移除节点，此时应该更新 $x$ 为它的父亲。**

~~题外话，考场被此硬控了半个小时，最后10分钟极限调出。~~
:::::info[代码]{close}
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5+5;
long long n,m,p,cnt[N],d[N],fa[N],vis[N];
int find(int x){
	if(vis[x]){//更新 cnt，放在前面，是因为环中保留在树上的节点一定在 x 上方
		cnt[fa[x]] += cnt[x];
		cnt[x] = 0;
	}
	if(fa[x] == x) return x;
	int prt = find(fa[x]);
	if(vis[fa[x]]){ // 若 fa[x] 是环上的节点，则 x 应该连接到它的父亲上，放在下方，保证 fa[fa[x]] 更新正确
		fa[x] = fa[fa[x]];
	}
	d[x] = d[fa[x]] + 1;
	return prt;
}
void add(int x,int y){ // 标记 x 和 y 到 lca 路径上的节点
	if(x == y) return ;
	if(d[x] < d[y]){
		add(fa[y],x);
		vis[y] = 1;
	}
	if(d[x] > d[y]){
		add(fa[x],y);
		vis[x] = 1;
	}
	if(d[x] == d[y]){
		add(fa[x],fa[y]);
		vis[x] = vis[y] = 1;
	}
}
int query(int x,int y){//查询 x 和 y 到 lca 的节点个数
	if(x == y) return cnt[x];
	if(d[x] < d[y]) return query(fa[y],x)+cnt[y];
	if(d[x] > d[y]) return query(fa[x],y)+cnt[x];
	if(d[x] == d[y]) return query(fa[x],fa[y])+cnt[x]+cnt[y];
	return 0;
}
int at(int x){
	if(vis[x] == 0) return x;
	return fa[x] = at(fa[x]);
}
int ask(int x,int y){
	find(x),find(y); // 更新 x 和 y 的 cnt
	int ans = 0;
	at(x),at(y);//保证向上的边是正确的
	ans = query(x,y);
	add(x,y);
	find(x),find(y);//更新 x 和 y 的 cnt
	return ans;
}
void fa_x(int x){ //转换为以 x 为根
	if(fa[x] == x) return;
	fa_x(fa[x]);
	fa[fa[x]] = x;
}
void merge(int x,int y){
	at(x);// 更新 x 的父亲
	if(vis[x]) x = fa[x]; // 若 x 是边双连通分量，应该连接到，边双连通分量留在树上的一个点上
	at(y);//同理
	if(vis[y]) y = fa[y];
	int tx = find(x), ty = find(y);
	if(tx == ty) ask(x,y); //由于同一个连通块操作和查询操作一样，于是可以合并
	else{
		if(d[x] < d[y]){ // 保证 x 深度更深
			swap(x,y);
			swap(tx,ty);
		}
		fa_x(x); // 修改父亲
		fa[x] = y; // 连上与y的边
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>p;
	for(int i=1;i<=n;i++){
		fa[i] = i;
		d[i] = 1;
		cnt[i] = 1;
	}
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		merge(x,y);
	}
	for(int i=1;i<=p;i++){
		int x,y;
		cin>>x>>y;
		if(find(x) == find(y)) cout<<ask(x,y)<<'\n';
		else{
			merge(x,y);
			cout<<"No\n";
		}
	}
	return 0;
}
```

:::::
