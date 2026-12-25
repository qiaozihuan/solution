## Problem

对于一棵树，执行以下操作：

+ 路径加
+ 查询路径和
+ 查询路径最大值
+ 查询路径最小值
+ 路径翻转

其中，路径加与路径翻转的路径一定是从祖先到后代（或从后代到祖先）。

## Solution

首先考虑树链剖分。

对于路径加与查询操作，应该都很简单，主要讲路径翻转。

因为题目的特殊性，所以我们只需要考虑一边的翻转。首先先找出这条链上的所有区间，把这些区间按照顺序合并起来，翻转后，再填回去。这里用 fhq-treap 维护。

举个例子：

```
     1
    / \
   2   3
  / \   \
 4  5   6
 / \
 7 8
/   \
9   10
```

重链有 $\{1,2,4,7,9\},\{3,6\},\{5\},\{8,10\}$，那么平衡树中维护的 dfn 序为 $[1,2,4,7,9,8,10,5,3,6]$。

假设要翻转 $1,2,4,8,10$ 这条路径，我们把链上的重链子链拆出来，对于这条路径，应该为 $1,2,4$ 与 $8,10$，拆出来后，平衡树变成了 $[7,9,5,3,6]$。把区间合并再翻转，得到了 $10,8,4,2,1$ 这个新的链，在依次把它放进原来的位置。变成 $[10,8,4,7,9,2,1,5,3,6]$，发现正确了。

如果还不理解，可以看 ```reverse_list``` 函数与注释。

## code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e5+10,INF = 0x3f3f3f3f3f3f3f3f;
int n,m,r,deep[N],fa[N],son[N],first[N],dfn[N],rnk[N],tot,siz[N];
vector<int>g[N];
struct FHQ{ // 自己写一棵 fhq
	int siz[N],ch[N][2],fa[N],sum[N],val[N],Max[N],Min[N],tag[N],poi[N],tot,rt;
	bool rev[N];
	inline void pushup(int u){
		sum[u] = Max[u] = Min[u] = val[u];siz[u] = 1;
		if(ch[u][0]) sum[u] += sum[ch[u][0]],Max[u] = max(Max[u],Max[ch[u][0]]),Min[u] = min(Min[u],Min[ch[u][0]]),siz[u] += siz[ch[u][0]];
		if(ch[u][1]) sum[u] += sum[ch[u][1]],Max[u] = max(Max[u],Max[ch[u][1]]),Min[u] = min(Min[u],Min[ch[u][1]]),siz[u] += siz[ch[u][1]];
	}inline void pushdown(int u){
		if(rev[u]){
			if(ch[u][0]) swap(ch[ch[u][0]][0],ch[ch[u][0]][1]),rev[ch[u][0]] ^= 1;
			if(ch[u][1]) swap(ch[ch[u][1]][0],ch[ch[u][1]][1]),rev[ch[u][1]] ^= 1;
			rev[u] = 0;
		}if(ch[u][0]) sum[ch[u][0]] += tag[u]*siz[ch[u][0]],Max[ch[u][0]] += tag[u],Min[ch[u][0]] += tag[u],val[ch[u][0]] += tag[u],tag[ch[u][0]] += tag[u];
		if(ch[u][1]) sum[ch[u][1]] += tag[u]*siz[ch[u][1]],Max[ch[u][1]] += tag[u],Min[ch[u][1]] += tag[u],val[ch[u][1]] += tag[u],tag[ch[u][1]] += tag[u];
		tag[u] = 0;
	}inline int newnode(int num){
		siz[++tot] = 1;
		poi[tot] = (rand()<<15)|rand();
		fa[tot] = ch[tot][0] = ch[tot][1] = tag[tot] = 0;
		sum[tot] = Max[tot] = Min[tot] = num;
		return tot;
	}inline void reserve(int u){
		rev[u] ^= 1;
		swap(ch[u][0],ch[u][1]);
	}inline void add(int u,int num){
		val[u] += num;sum[u] += num*siz[u];Max[u] += num;Min[u] += num;tag[u] += num;
	}inline int merge(int u,int v){ // 合并
		if(!u || !v) return u|v;
		if(poi[u] > poi[v]){
			pushdown(u);
			ch[u][1] = merge(ch[u][1],v);
			pushup(u);
			return u;
		}pushdown(v);
		ch[v][0] = merge(u,ch[v][0]);
		pushup(v);
		return v;
	}inline void split(int u,int k,int &L,int &R){ // 分裂
		if(!u){
			L = R = 0;
			return;
		}pushdown(u);
		if(siz[ch[u][0]]+1 <= k){
			L = u;
			split(ch[u][1],k-siz[ch[u][0]]-1,ch[u][1],R);
		}else{
			R = u;
			split(ch[u][0],k,L,ch[u][0]);
		}pushup(u);
	}inline void modify(int l,int r,int num){ // 区间修改
		int A,B,C;split(rt,r,A,C);split(A,l-1,A,B);
		add(B,num);
		rt = merge(merge(A,B),C);
	}inline int query_sum(int l,int r){ // 查询区间和
		int A,B,C;split(rt,r,A,C);split(A,l-1,A,B);
		int ans = sum[B];
		rt = merge(merge(A,B),C);
		return ans;
	}inline int query_max(int l,int r){ // 查询区间最大值
		int A,B,C;split(rt,r,A,C);split(A,l-1,A,B);
		int ans = Max[B];
		rt = merge(merge(A,B),C);
		return ans;
	}inline int query_min(int l,int r){ // 查询区间最小值
		int A,B,C;split(rt,r,A,C);split(A,l-1,A,B);
		int ans = Min[B];
		rt = merge(merge(A,B),C);
		return ans;
	}inline void build(){
		for(int i = 1;i <= n;++i){
			rt = merge(rt,newnode(0));
		}
	}
}Furina;
inline void dfs1(int u = r,int f = 0){
	deep[u] = deep[f]+1;
	fa[u] = f;
	siz[u] = 1;
	for(int v : g[u]){
		if(v == f) continue;
		dfs1(v,u);
		siz[u] += siz[v];
		if(!son[u] || siz[son[u]] < siz[v]){
			son[u] = v;
		}
	}
}inline void dfs2(int u = r,int f = 0){
	rnk[++tot] = u;dfn[u] = tot;
	if(son[u]){
		first[son[u]] = first[u];
		dfs2(son[u],u);
	}for(int v : g[u]){
		if(v == f || v == son[u]) continue;
		first[v] = v;
		dfs2(v,u);
	}
}inline void modify_list(int u,int v,int val){
	if(deep[u] < deep[v]) swap(u,v);
	for(;first[u] != first[v];){
		Furina.modify(dfn[first[u]],dfn[u],val);
		u = fa[first[u]];
	}Furina.modify(dfn[v],dfn[u],val);
}inline void reverse_list(int u,int v){ // 最重要的部分，以下注释会细讲
	if(deep[u] < deep[v]) swap(u,v); // 保证跳 u
	int tmp = 0;vector<pair<int,int>>id; // tmp 代表新区间合并后的平衡树，id 代表所有区间的位置
	for(;first[u] != first[v];){
		id.emplace_back(make_pair(dfn[first[u]],dfn[u])); // 存储位置，现在先不能把区间取出来，否则查询的位置就不对了
		u = fa[first[u]];
	}id.emplace_back(make_pair(dfn[v],dfn[u])); // 别忘了这里还有一段
	int siz = id.size(),del = 0;
	for(int i = siz-1;i >= 0;--i){ // 从前往后枚举区间，这里因为是从底下跳，所以要倒序
		int l = id[i].first,r = id[i].second;
		int A,B,C;Furina.split(Furina.rt,r-del,A,C);Furina.split(A,l-1-del,A,B);// 把区间按顺序拆成 A,B,C 三份，这里要注意处理之间的删除，导致的下标往前
		del += Furina.siz[B];
		tmp = Furina.merge(tmp,B); // 把 B 加入到新的平衡树
		Furina.rt = Furina.merge(A,C); // 重新把 A,C 两段合并
	}Furina.reserve(tmp); // 把新的平衡树翻转
	for(int i = siz-1;i >= 0;--i){
		int l = id[i].first,r = id[i].second;
		int A,B,C;Furina.split(Furina.rt,l-1,A,C);
		Furina.split(tmp,r-l+1,B,tmp); // 把区间拆成 A,B,C 三段，只不过 B 段是新的平衡树拆出来的
		Furina.rt = Furina.merge(Furina.merge(A,B),C); // 按照 A,B,C 的顺序合并
	}
}inline int query_sum(int u,int v){
	if(deep[u] < deep[v]) swap(u,v);
	int ans = 0;
	for(;first[u] != first[v];){
		if(deep[first[u]] < deep[first[v]]) swap(u,v);
		ans += Furina.query_sum(dfn[first[u]],dfn[u]);
		u = fa[first[u]];
	}if(dfn[u] > dfn[v]) swap(u,v);
	ans += Furina.query_sum(dfn[u],dfn[v]);
	return ans;
}inline int query_max(int u,int v){
	if(deep[u] < deep[v]) swap(u,v);
	int ans = -INF;
	for(;first[u] != first[v];){
		if(deep[first[u]] < deep[first[v]]) swap(u,v);
		ans = max(ans,Furina.query_max(dfn[first[u]],dfn[u]));
		u = fa[first[u]];
	}if(dfn[u] > dfn[v]) swap(u,v);
	ans = max(ans,Furina.query_max(dfn[u],dfn[v]));
	return ans;
}inline int query_min(int u,int v){
	if(deep[u] < deep[v]) swap(u,v);
	int ans = INF;
	for(;first[u] != first[v];){
		if(deep[first[u]] < deep[first[v]]) swap(u,v);
		ans = min(ans,Furina.query_min(dfn[first[u]],dfn[u]));
		u = fa[first[u]];
	}if(dfn[u] > dfn[v]) swap(u,v);
	ans = min(ans,Furina.query_min(dfn[u],dfn[v]));
	return ans;
}signed main(){
	ios_base::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin >> n >> m >> r;
	for(int i = 1,u,v;i < n;++i){
		cin >> u >> v;
		g[u].emplace_back(v);
		g[v].emplace_back(u);
	}dfs1();first[r] = r;dfs2();
	Furina.build();
	for(int i = 1,x,y,w;i <= m;++i){
		char op[11];cin >> op >> x >> y;
		if(strcmp(op,"Increase") == 0){
			cin >> w;
			modify_list(x,y,w);
		}else if(strcmp(op,"Sum") == 0){
			cout << query_sum(x,y) << "\n";
		}else if(strcmp(op,"Major") == 0){
			cout << query_max(x,y) << "\n";
		}else if(strcmp(op,"Minor") == 0){
			cout << query_min(x,y) << "\n";
		}else if(strcmp(op,"Invert") == 0){
			reverse_list(x,y);
		}
	}
	return 0;
}
```
