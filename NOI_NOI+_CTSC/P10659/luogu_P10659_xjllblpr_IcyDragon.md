## 思路

没有断边和加边，树链剖分也能做！

树剖里得套 FHQ_Treap 或其它可以处理区间加法、区间查询、区间翻转的平衡树。

1、2、3、4 操作都很好写，操作 5 这样写：

1. 找出所有要翻转的节点；
2. 从树中把它们分裂出来；
3. 翻转它们；
4. 放回树上。

注意，不能像普通的操作一样分区间翻转，不然会爆掉。

展示翻转的代码：

:::info[Code]
```cpp
void reverse(int u,int v){
	//找出出要翻转的区间
	int n = 0;
	while(top[u] != top[v]){
		if(d[top[u]] < d[top[v]]){
			swap(u,v);
		}
		a[++n] = {dfn[top[u]],dfn[u]};
		u = f[top[u]];
	}
	if(d[u] > d[v]){
		swap(u,v);
	}
	a[++n] = {dfn[u],dfn[v]};
	//从树中分裂出要翻转的区间
	int x,y,z,_=0,now=0,l,r;
	for(int i = n; i >= 1; i--){
		l = a[i].first,r = a[i].second;
		t.split(t.root,r-_,x,z);
		t.split(x,l-_-1,x,y);
		_ += t.t[y].sz;
		now = t.merge(now,y);
		t.root = t.merge(x,z);
	}
	//翻转
	if(now){
		t.t[now].rev ^= 1;
	}
	//放回树中
	for(int i = n; i >= 1; i--){
		l = a[i].first,r = a[i].second;
		t.split(now,r-l+1,y,now);
		t.split(t.root,l-1,x,z);
		t.root = t.merge(t.merge(x,y),z);
	}
}
```
:::

## 代码

:::success[Code]
```cpp
#include<iostream>
#include<utility>
#include<random>
#include<ctime>
#include<string>
#include<vector>
using namespace std;

typedef long long lld;
const lld INF = 4e18;

mt19937 rd(time(NULL));
struct FHQ_Treap{
	struct Node{
		int lc,rc,pri,sz,rev;
		lld v,s,mn,mx,add;
	}t[100100];
	int _c,root;
	FHQ_Treap(){
		root = _c = t[0].lc = t[0].rc = t[0].sz = t[0].v = t[0].s = t[0].add = t[0].rev = 0;
		t[0].mn = INF;
		t[0].mx = -INF;
	}
	int rand(){
		return rd();
	}
	int new_node(lld x){
		t[++_c] = {0,0,rand(),1,0,x,x,x,x,0};
		return _c;
	}
	void pushup(int u){
		t[u].sz = t[t[u].lc].sz+t[t[u].rc].sz+1;
		t[u].s = t[t[u].lc].s+t[t[u].rc].s+t[u].v;
		t[u].mn = min(min(t[t[u].lc].mn,t[t[u].rc].mn),t[u].v);
		t[u].mx = max(max(t[t[u].lc].mx,t[t[u].rc].mx),t[u].v);
	}
	void apply_add(int u,lld k){
		t[u].v += k;
		t[u].s += t[u].sz*k;
		t[u].mn += k;
		t[u].mx += k;
		t[u].add += k;
	}
	void pushdown(int u){
		if(t[u].rev){
			swap(t[u].lc,t[u].rc);
			if(t[u].lc){
				t[t[u].lc].rev ^= 1;
			}
			if(t[u].rc){
				t[t[u].rc].rev ^= 1;
			}
			t[u].rev = 0;
		}
		if(t[u].add){
			if(t[u].lc){
				apply_add(t[u].lc,t[u].add);
			}
			if(t[u].rc){
				apply_add(t[u].rc,t[u].add);
			}
			t[u].add = 0;
		}
	}
	void split(int u,int x,int& l,int& r){
		if(u == 0){
			l = r = 0;
			return;
		}
		pushdown(u);
		if(t[t[u].lc].sz >= x){
			r = u;
			split(t[u].lc,x,l,t[u].lc);
		}else{
			l = u;
			split(t[u].rc,x-t[t[u].lc].sz-1,t[l].rc,r);
		}
		pushup(u);
	}
	int merge(int l,int r){
		if(l==0 || r==0){
			return l+r;
		}
		pushdown(l);pushdown(r);
		if(t[l].pri > t[r].pri){
			t[l].rc = merge(t[l].rc,r);
			pushup(l);
			return l;
		}else{
			t[r].lc = merge(l,t[r].lc);
			pushup(r);
			return r;
		}
	}
	void build(int n){
		int _;
		for(int i = 1; i <= n; i++){
			_ = new_node(0);
			root = merge(root,_);
		}
	}
	void add(int l,int r,lld k){
		int a,b,c,d;
		split(root,r,a,b);
		split(a,l-1,c,d);
		apply_add(d,k);
		root = merge(merge(c,d),b);
	}
	lld query_sum(int l,int r){
		int a,b,c,d;
		split(root,r,a,b);
		split(a,l-1,c,d);
		lld ans = t[d].s;
		root = merge(merge(c,d),b);
		return ans;
	}
	lld query_max(int l,int r){
		int a,b,c,d;
		split(root,r,a,b);
		split(a,l-1,c,d);
		lld ans = t[d].mx;
		root = merge(merge(c,d),b);
		return ans;
	}
	lld query_min(int l,int r){
		int a,b,c,d;
		split(root,r,a,b);
		split(a,l-1,c,d);
		lld ans = t[d].mn;
		root = merge(merge(c,d),b);
		return ans;
	}
};
struct HLD{
	FHQ_Treap t;
	vector<int> E[100100];
	int f[100100],d[100100],s[100100],son[100100],top[100100],dfn[100100],id[100100],k;
	pair<int,int> a[100100];
	void add_edge(int u,int v){
		E[u].push_back(v);
	}
	void dfs1(int u,int _f){
		f[u] = _f;
		d[u] = d[_f]+1;
		s[u] = 1;
		for(int v : E[u]){
			if(v == _f){
				continue;
			}
			dfs1(v,u);
			s[u] += s[v];
			if(s[son[u]] < s[v]){
				son[u] = v;
			}
		}
	}
	void dfs2(int u,int t){
		top[u] = t;
		dfn[u] = ++k;
		id[k] = u;
		if(son[u]){
			dfs2(son[u],t);
		}
		for(int v : E[u]){
			if(v!=f[u] && v!=son[u]){
				dfs2(v,v);
			}
		}
	}
	void init(int r,int n){
		dfs1(r,0);
		dfs2(r,r);
		t.build(n);
	}
	void add(int u,int v,lld k){
		while(top[u] != top[v]){
			if(d[top[u]] < d[top[v]]){
				swap(u,v);
			}
			t.add(dfn[top[u]],dfn[u],k);
			u = f[top[u]];
		}
		if(d[u] < d[v]){
			swap(u,v);
		}
		t.add(dfn[v],dfn[u],k);
	}
	void reverse(int u,int v){
		int n = 0;
		while(top[u] != top[v]){
			if(d[top[u]] < d[top[v]]){
				swap(u,v);
			}
			a[++n] = {dfn[top[u]],dfn[u]};
			u = f[top[u]];
		}
		if(d[u] > d[v]){
			swap(u,v);
		}
		a[++n] = {dfn[u],dfn[v]};
		int x,y,z,_=0,now=0,l,r;
		for(int i = n; i >= 1; i--){
			l = a[i].first,r = a[i].second;
			t.split(t.root,r-_,x,z);
			t.split(x,l-_-1,x,y);
			_ += t.t[y].sz;
			now = t.merge(now,y);
			t.root = t.merge(x,z);
		}
		if(now){
			t.t[now].rev ^= 1;
		}
		for(int i = n; i >= 1; i--){
			l = a[i].first,r = a[i].second;
			t.split(now,r-l+1,y,now);
			t.split(t.root,l-1,x,z);
			t.root = t.merge(t.merge(x,y),z);
		}
	}
	lld query_sum(int u,int v){
		lld ans = 0;
		while(top[u] != top[v]){
			if(d[top[u]] < d[top[v]]){
				swap(u,v);
			}
			ans += t.query_sum(dfn[top[u]],dfn[u]);
			u = f[top[u]];
		}
		if(d[u] < d[v]){
			swap(u,v);
		}
		ans += t.query_sum(dfn[v],dfn[u]);
		return ans;
	}
	lld query_max(int u,int v){
		lld ans = -INF;
		while(top[u] != top[v]){
			if(d[top[u]] < d[top[v]]){
				swap(u,v);
			}
			ans = max(ans,t.query_max(dfn[top[u]],dfn[u]));
			u = f[top[u]];
		}
		if(d[u] < d[v]){
			swap(u,v);
		}
		ans = max(ans,t.query_max(dfn[v],dfn[u]));
		return ans;
	}
	lld query_min(int u,int v){
		lld ans = INF;
		while(top[u] != top[v]){
			if(d[top[u]] < d[top[v]]){
				swap(u,v);
			}
			ans = min(ans,t.query_min(dfn[top[u]],dfn[u]));
			u = f[top[u]];
		}
		if(d[u] < d[v]){
			swap(u,v);
		}
		ans = min(ans,t.query_min(dfn[v],dfn[u]));
		return ans;
	}
}t;

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int n,m,r,u,v;
	lld w;
	string o;
	cin>>n>>m>>r;
	for(int i = 1; i < n; i++){
		cin>>u>>v;
		t.add_edge(u,v);
		t.add_edge(v,u);
	}
	t.init(r,n);
	while(m--){
		cin>>o>>u>>v;
		if(o == "Increase"){
			cin>>w;
			t.add(u,v,w);
		}
		else if(o == "Sum"){
			cout<<t.query_sum(u,v)<<'\n';
		}
		else if(o == "Major"){
			cout<<t.query_max(u,v)<<'\n';
		}
		else if(o == "Minor"){
			cout<<t.query_min(u,v)<<'\n';
		}
		else{
			t.reverse(u,v);
		}
	}
	return 0;
}
```
:::
