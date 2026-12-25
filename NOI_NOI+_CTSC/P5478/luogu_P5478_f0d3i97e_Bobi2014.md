这是一道~~香香软软的~~数据结构题。

### 前置知识

- [线段树](https://oi.wiki/ds/seg/)
- [树链剖分](https://oi.wiki/graph/hld/)
- [multiset](https://oi.wiki/lang/csl/associative-container/)

### 思路

因为 $k < 21$，所以我们可以用线段树维护每个区间内前 $20$ 名的武力值，可以用 `multiset` 维护，这样就变成了单点修改，区间查询，在使用树链剖分维护树上查询即可。

合并可以使用归并排序的方法。

```cpp
void pushup(int p){
	tri[p].s.clear();
	it i = tri[p << 1].s.begin(),j = tri[p << 1 | 1].s.begin();
	int cnt = 0;
	while(i != tri[p << 1].s.end() and j != tri[p << 1 | 1].s.end() and cnt < k){
		if(*i > *j){
			tri[p].s.insert(*i);
			i ++;
		}else{
			tri[p].s.insert(*j);
			j ++;
		}
		cnt ++;
	}
	while(i != tri[p << 1].s.end() and cnt < k){
		tri[p].s.insert(*i);
		i ++;
		cnt ++;
	}
	while(j != tri[p << 1 | 1].s.end() and cnt < k){
		tri[p].s.insert(*j);
		j ++;
		cnt ++;
	}
}
```

操作 $2$ 和操作 $3$ 都可以看作是删除并添加，也就是先清空 `multiset`，再加入。

```cpp
void add(int p,int x,int v){
	if(tri[p].l == tri[p].r){
		tri[p].s.insert(v);
		return;
	}
	int mid = (tri[p].l + tri[p].r) >> 1;
	if(x <= mid){
		add(p << 1,x,v);
	}else{
		add(p << 1 | 1,x,v);
	}
	pushup(p);
}
void del(int p,int x,int v){
	if(tri[p].l == tri[p].r){
		if(tri[p].s.find(v) != tri[p].s.end()){
			tri[p].s.erase(tri[p].s.find(v));
		}
		return;
	}
	int mid = (tri[p].l + tri[p].r) >> 1;
	if(x <= mid){
		del(p << 1,x,v);
	}else{
		del(p << 1 | 1,x,v);
	}
	pushup(p);
}
```

### Code

```cpp
#include<bits/stdc++.h>
#define it multiset<int,greater<int>>::iterator
#define N 40005
using namespace std;
int n,m,k,Q,f[N],p[N];
namespace SegmentTree{
	struct node{
		int l,r;
		multiset<int,greater<int>> s;
	} tri[N << 2];
	void pushup(int p){
		tri[p].s.clear();
		it i = tri[p << 1].s.begin(),j = tri[p << 1 | 1].s.begin();
		int cnt = 0;
		while(i != tri[p << 1].s.end() and j != tri[p << 1 | 1].s.end() and cnt < k){
			if(*i > *j){
				tri[p].s.insert(*i);
				i ++;
			}else{
				tri[p].s.insert(*j);
				j ++;
			}
			cnt ++;
		}
		while(i != tri[p << 1].s.end() and cnt < k){
			tri[p].s.insert(*i);
			i ++;
			cnt ++;
		}
		while(j != tri[p << 1 | 1].s.end() and cnt < k){
			tri[p].s.insert(*j);
			j ++;
			cnt ++;
		}
	}
	void build(int p,int l,int r){
		tri[p].l = l,tri[p].r = r;
		if(l == r){
			return;
		}
		int mid = (l + r) >> 1;
		build(p << 1,l,mid);
		build(p << 1 | 1,mid + 1,r);
	}
	void add(int p,int x,int v){
		if(tri[p].l == tri[p].r){
			tri[p].s.insert(v);
			return;
		}
		int mid = (tri[p].l + tri[p].r) >> 1;
		if(x <= mid){
			add(p << 1,x,v);
		}else{
			add(p << 1 | 1,x,v);
		}
		pushup(p);
	}
	void del(int p,int x,int v){
		if(tri[p].l == tri[p].r){
			if(tri[p].s.find(v) != tri[p].s.end()){
				tri[p].s.erase(tri[p].s.find(v));
			}
			return;
		}
		int mid = (tri[p].l + tri[p].r) >> 1;
		if(x <= mid){
			del(p << 1,x,v);
		}else{
			del(p << 1 | 1,x,v);
		}
		pushup(p);
	}
	multiset<int,greater<int>> query(int p,int l,int r){
		if(tri[p].l >= l and tri[p].r <= r){
			return tri[p].s;
		}
		int mid = (tri[p].l + tri[p].r) >> 1;
		if(l > mid){
			return query(p << 1 | 1,l,r);
		}else if(r <= mid){
			return query(p << 1,l,r);
		}else{
			multiset<int,greater<int>> a = query(p << 1,l,r),b = query(p << 1 | 1,l,r),c;
			it i = a.begin(),j = b.begin();
			int cnt = 0;
			while(i != a.end() and j != b.end() and cnt < k){
				if(*i > *j){
					c.insert(*i);
					i ++;
				}else{
					c.insert(*j);
					j ++;
				}
				cnt ++;
			}
			while(i != a.end() and cnt < k){
				c.insert(*i);
				i ++;
				cnt ++;
			}
			while(j != b.end() and cnt < k){
				c.insert(*j);
				j ++;
				cnt ++;
			}
			return c;
		}
	}
}
namespace HLD{
	int fa[N],dep[N],siz[N],son[N],top[N],dfn[N],tot;
	vector<int> g[N];
	void dfs1(int u,int f){
		dep[u] = dep[f] + 1,siz[u] = 1;
		fa[u] = f;
		for(int v : g[u]){
			if(v == f){
				continue;
			}
			dfs1(v,u);
			siz[u] += siz[v];
			if(siz[v] > siz[son[u]]){
				son[u] = v;
			}
		}
	}
	void dfs2(int u,int t){
		top[u] = t;
		dfn[u] = ++ tot;
		if(son[u] != 0){
			dfs2(son[u],t);
		}
		for(int v : g[u]){
			if(v == fa[u] or v == son[u]){
				continue;
			}
			dfs2(v,v);
		}
	}
	void build(){
		dfs1(1,0);
		dfs2(1,1);
		SegmentTree::build(1,1,n);
		for(int i = 1;i <= m;i ++){
			SegmentTree::add(1,dfn[p[i]],f[i]);
		}
	}
	void update_p(int x,int v){
		SegmentTree::del(1,dfn[p[x]],f[x]);
		p[x] = v;
		SegmentTree::add(1,dfn[p[x]],f[x]);
	}
	void update_f(int x,int v){
		SegmentTree::del(1,dfn[p[x]],f[x]);
		f[x] = v;
		SegmentTree::add(1,dfn[p[x]],f[x]);
	}
	void query(int u,int v){
		multiset<int,greater<int>> res;
		while(top[u] != top[v]){
			if(dep[top[u]] < dep[top[v]]){
				swap(u,v);
			}
			multiset<int,greater<int>> tmp = SegmentTree::query(1,dfn[top[u]],dfn[u]);
			it i = tmp.begin();
			while(i != tmp.end()){
				res.insert(*i);
				i ++;
				if(res.size() > k){
					res.erase(-- res.end());
				}
			}
			u = fa[top[u]];
		}
		if(dep[u] > dep[v]){
			swap(u,v);
		}
		multiset<int,greater<int>> tmp = SegmentTree::query(1,dfn[u],dfn[v]);
		it i = tmp.begin();
		while(i != tmp.end()){
			res.insert(*i);
			i ++;
			if(res.size() > k){
				res.erase(-- res.end());
			}
		}
		for(it op = res.begin();op != res.end();op ++){
			cout << *op << " ";
		}
		if(res.size() == 0){
			cout << -1;
		}
		cout << "\n";
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for(int i = 1;i < n;i ++){
		int u,v;
		cin >> u >> v;
		HLD::g[u].push_back(v);
		HLD::g[v].push_back(u);
	}
	cin >> m;
	for(int i = 1;i <= m;i ++){
		cin >> f[i] >> p[i];
	}
	cin >> Q >> k;
	HLD::build();
	while(Q --){
		int opt;
		cin >> opt;
		if(opt == 1){
			int u,v;
			cin >> u >> v;
			HLD::query(u,v);
		}else if(opt == 2){
			int x,v;
			cin >> x >> v;
			HLD::update_p(x,v);
		}else{
			int x,v;
			cin >> x >> v;
			HLD::update_f(x,v);
		}
	}
	return 0;
}
```
