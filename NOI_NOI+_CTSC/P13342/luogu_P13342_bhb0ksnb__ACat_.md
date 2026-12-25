# 前置知识点
[Kruskal 重构树](https://oi-wiki.org/graph/mst/#kruskal-重构树)  
[dsu on tree（树上启发式合并）](https://oi-wiki.org/graph/dsu-on-tree/)  
[树状数组](https://oi-wiki.org/ds/fenwick/)

# 题目大意
有 $n$ 个风力发电机，$m$ 条可选连接（保证全部选择会形成一个连通图），有 $q$ 次询问，每次给出两个数 $l$ 和 $r$，表示附近的城市同意承担将一段连续编号区间 $[l, r]$ 内的发电机直接接入岸边的费用。对于每个询问，求让所有风力发电机的电都接入岸边的最小费用。

# 解题思路
我们容易发现答案其实是建出重构树后，删掉某些边点后，其他边点的权值之和。设整棵树的边点权值之和为 $ANS$，删掉的边点权值之和为 $ans$，那么答案就为 $ANS - ans$。

我们可以先从 $r_i = l_i + 1$ 这个特殊情况入手，其实就是在重构树上找到 $l_i$ 和 $r_i$ 的 LCA，找到 LCA 后，将其权值加入 $ans$ 即可。

我们分析一下，什么情况下一个边点 $u$ 会被删掉（即加入贡献）。

其实就是存在左子树有一个叶子节点 $x$，右子树有一个叶子节点 $y$，当询问的区间 $[l, r]$ 满足 $l \leq x \leq y \leq r$ 或 $l \leq y \leq x \leq r$ 时，这个边点就可以对答案做出贡献。我们可以把这个点对 $(x, y)$ 看作一段区间 $[x, y]$，当某个询问覆盖这个区间时，$u$ 就会被加入贡献。下面称这样的 $[x, y]$ 为 $u$ 的**贡献区间**。

![](https://cdn.luogu.com.cn/upload/image_hosting/c48710cn.png?x-oss-process=image/resize,m_lfit,h_1000,w_1000)

举个例子，对于上图这棵重构树上的边点 $u$，可以让它产生答案的**贡献区间** $(x, y)$ 有：$(1, 2), (1, 3), (1, 4), (1, 6), (2, 5), (3, 5), (4, 5), (5, 6)$。  
只要某一个询问覆盖了其中一个区间，那么点 $u$ 就会被加入贡献。

---

你可能会说：有好多好多的区间啊，最坏有 $O(n^2)$ 对这样的区间，求它们难道不会超时吗？

肯定会的。但我们发现有一些区间会相互覆盖，只要去掉些没用的区间就可以了。

具体来说：我们先把其中一棵子树的叶子都放到一个集合里，再在枚举另一棵子树的叶子节点 $x$ 时，在集合里找到小于 $x$ 的最大值 $y_0$，和大于 $x$ 的最小值 $y_1$，把 $(y_0,x)$ 和 $(x,y_1)$ 放入 $u$ 的**贡献区间**集合中。

维护这个东西可以用 dsu on tree（启发式合并）和 set 来维护。

---
说了这么多，到底怎么求答案呢？

我们先把问题离线，按 $l_i$ 从小到大排序。
考虑到一个边点可能有多个**贡献区间**，但它只能被贡献一次。那么将这些**贡献区间**按右端点排序，把左端点小于 $l_i$ 的区间删掉后（肯定是边做边删），将目前右端点最小的地方加上贡献，用树状数组维护即可。这个地方用 set 直接做需要 $O(n \log_2^2 n)$，分析一下这些**贡献区间**的性质就可以做到 $O(n \log_2 n)$（我的代码中，这部分的实现就是 $O(n \log_2 n)$ 的，具体怎么做交给可爱的读者去思考）。

---
dsu on tree 和 set 维护贡献区间需要 $O(n \log_2^2 n)$ 的时间复杂度。

故最终时间复杂度为 $O(n \log_2^2 n)$。
# 代码
```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
using namespace std;
typedef long long ll;
using pi=pair<int,int>;
const int N=2e5+100;
ll n,m,q,root,tot,ANS;
struct edge{
	ll u,v,w;
};
struct Len{
	ll r,nx,w;
};
edge e[N];
ll f[N],w[N],b[N],ans[N];
vector<int> a[N];  // 重构树的邻接表
int son[N],sz[N];  // 重儿子和子树大小
set<int> cnt;      // 用于dsu on tree的集合
vector<pi> Q[N];   // 离线查询，Q[l] = {(r, id)}
vector<pi> len[N]; // 每个边点的贡献区间
vector<Len> Vlen[N]; // 用于树状数组更新的区间信息
bool cmp(edge x,edge y){
	return x.w<y.w;
}
bool pi_cmp(pi x,pi y){
	if(x.se==y.se) return x.fi<y.fi;
	return x.se<y.se;
}
int find(int x){
	if(f[x]==x) return x;
	return f[x]=find(f[x]);
}
// Kruskal重构树建树
void Kruskal(){
	sort(e+1,e+1+m,cmp);
	tot=n;  // 初始有n个叶子节点
	for(int i=1;i<=2*n;i++) f[i]=i;
	for(int i=1;i<=m;i++){
		int x=find(e[i].u),y=find(e[i].v);
		if(x^y){
			++tot;
			a[tot].push_back(x);
			a[tot].push_back(y);
			w[tot]=e[i].w;  // 边点权值为原边权
			ANS+=e[i].w;    // 记录总权值
			f[x]=f[y]=tot;
		}
	}
}
// 第一次DFS求重儿子
void dfs(int u){
	sz[u]++;
	for(int v:a[u]){
		dfs(v);
		if(!son[u]||sz[v]>sz[son[u]])
			son[u]=v;
		sz[u]+=sz[v];
	}
}
// 向集合中添加叶子节点
void add_cnt(int u){
	cnt.insert(u);
}
// 为当前节点u生成贡献区间
void add_len(int u,const int &top){
	auto suf=cnt.lower_bound(u);
	auto pre=prev(suf);
	if(suf!=cnt.end()) len[top].push_back({u,*suf});  // 与后继生成区间
	if(suf!=cnt.begin()) len[top].push_back({*pre,u}); // 与前驱生成区间
}
// 计算子树中所有叶子节点与当前集合的贡献区间
void calc(int u,const int &top){
	if(!a[u].size()){  // 叶子节点
		add_len(u,top);
	}else for(int v:a[u])
		calc(v,top);
}
// 将子树中所有叶子节点加入集合
void cadd(int u){
	if(!a[u].size()) add_cnt(u);
	else for(int v:a[u])
		cadd(v);
}
// dsu on tree主过程
void cdfs(int u,bool keep){
	if(!a[u].size()){  // 叶子节点
		if(keep) add_cnt(u);
		return ;
	}
	// 先递归轻儿子
	for(int v:a[u])
		if(v!=son[u]) cdfs(v,0);
	// 递归重儿子
	cdfs(son[u],1);
	// 计算轻儿子与当前集合的贡献区间
	for(int v:a[u])
		if(v!=son[u]) calc(v,u);
	// 将轻儿子的叶子节点加入集合
	if(keep){
		for(int v:a[u])
			if(v!=son[u]) cadd(v);
	}else cnt.clear();  // 清空集合
}
// 树状数组单点加
void add(int x,ll s){
	while(x<=n){
		b[x]+=s;
		x+=x&(-x);
	}
}
// 树状数组前缀和查询
ll ask(ll x){
	ll res=0;
	while(x){
		res+=b[x];
		x-=x&(-x);
	}
	return res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++){
		cin>>e[i].u>>e[i].v>>e[i].w;
		e[i].u++,e[i].v++;  // 节点编号从1开始
	}
	Kruskal();
	root=find(1);
	dfs(root);
	cdfs(root,0);  // dsu on tree获取所有贡献区间
	
	// 处理贡献区间，准备树状数组更新
	for(int i=n+1;i<=tot;i++){  // 遍历所有边点
		sort(len[i].begin(),len[i].end(),pi_cmp);  // 按右端点排序
		if(!len[i].empty()){
			add(len[i][0].se,w[i]);  // 初始加入第一个区间
			for(int j=0;j<len[i].size();j++){
				pi v=len[i][j];
				int nx=n+1;  // 默认下一个右端点为n+1
				if(j<len[i].size()-1) nx=len[i][j+1].se;
				// 记录在左端点v.fi处需要进行的更新
				Vlen[v.fi].push_back({v.se,nx,w[i]});
			}
		}
	}
	
	// 离线处理查询
	for(int i=1;i<=q;i++){
		int x,y; cin>>x>>y;
		x++,y++;  // 调整编号
		Q[x].push_back({y,i});
	}
	
	// 从左到右扫描处理查询
	for(int i=1;i<=n;i++){
		// 回答以i为左端点的查询
		for(auto qv:Q[i])
			ans[qv.se]=ask(qv.fi);
		// 更新树状数组：移除当前左端点的旧区间，加入新区间
		for(auto v:Vlen[i])
			add(v.r,-v.w),add(v.nx,v.w);
	}
	
	// 输出答案：总权值 - 删除的边点权值
	for(int i=1;i<=q;i++)
		cout<<ANS-ans[i]<<"\n";
	return 0;
} 
```
代码经 AI 注释，但其他都是我写的~有点懒，不想写注释~。
