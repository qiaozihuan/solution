算是十分暴力的写法了。

对于第一个询问，显然看出 $G1$ 和 $G2$ 如果是割边就不行，先特判掉。然后考虑缩边双，然后暴力树剖，看 $A$ 到 $B$ 的路径上 $G1$ 和 $G2$ 是否都出现。

```cpp
void tarjan2(int u, int f) {
	low[u] = dfn[u] = ++ tot;
	stk.push(u); ins[u] = true;
	for(int v : vec[u]) {
		if(v == f) continue;
		if(!dfn[v]) {
			tarjan2(v, u);
			low[u] = min(low[u], low[v]);
		} else if(ins[v]) low[u] = min(low[u], dfn[v]);
	}
	if(low[u] == dfn[u]) {
		cnt ++;
		int y;
		do {
			y = stk.top();
			stk.pop();
			pos[y] = cnt;
			ins[y] = false;
		} while(y != u);
	}
} 

void upchain1(int x, int y, int c, int d, bool &f1, bool &f2) {
	while(top1[x] != top1[y]) {
		if(dep1[top1[x]] < dep1[top1[y]]) swap(x, y);
		if(id1[c] >= id1[top1[x]] && id1[c] <= id1[x]) f1 = true;
		if(id1[d] >= id1[top1[x]] && id1[d] <= id1[x]) f2 = true;
		x = fa1[top1[x]];
	}
	if(dep1[x] > dep1[y]) swap(x, y);
	if(id1[c] >= id1[x] && id1[c] <= id1[y]) f1 = true;
	if(id1[d] >= id1[x] && id1[d] <= id1[y]) f2 = true;
	return ;
}

主函数：
if(op == 1) {
	int a, b, c, d;
	cin >> a >> b >> c >> d;
	a = pos[a], b = pos[b], c = pos[c], d = pos[d];
	if(a == b) puts("yes");
	else if(c == d) puts("yes");
	else {
		bool f1, f2;
		f1 = f2 = 0;
		upchain1(a, b, c, d, f1, f2);
		if(f1 && f2) puts("no");
		else puts("yes");
	}
}
```

对于第二个询问，也能得到如果 $C$ 是割点就不行的结论。考虑缩点双缩成圆方树，然后树剖。$A$ 到 $B$ 上的割点即为 $A$ 到 $B$ 上的圆点(不包括自己)，判断 $C$ 是否出现即可。
```cpp
void tarjan(int u) {
	low[u] = dfn[u] = ++ tot;
	stk.push(u);
	for(int v : vec[u]) {
		if(!dfn[v]) {
			tarjan(v);
			low[u] = min(low[u], low[v]);
			if(low[v] >= dfn[u]) {
				cnt ++;
				add2(cnt, u);
				add2(u, cnt);
				int y;
				do {
					y = stk.top();
					stk.pop();
					add2(y, cnt);
					add2(cnt, y);
				} while(y != v);
			}
		} else low[u] = min(low[u], dfn[v]);
	}
} 

void upchain(int x, int y, int c, int d, bool &f1, bool &f2) {
	while(top[x] != top[y]) {
		if(dep[top[x]] < dep[top[y]]) swap(x, y);
		if(id[c] >= id[top[x]] && id[c] <= id[x]) f1 = true;
		if(id[d] >= id[top[x]] && id[d] <= id[x]) f2 = true;
		x = fa[top[x]];
	}
	if(dep[x] > dep[y]) swap(x, y);
	if(id[c] >= id[x] && id[c] <= id[y]) f1 = true;
	if(id[d] >= id[x] && id[d] <= id[y]) f2 = true;
	return ;
}
```

完整代码：
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e5 + 10;

int n, e;

vector<int> vec[N], g[N], g2[N];

void add(int a, int b) {
	vec[a].push_back(b);
} 

void add2(int a, int b) {
	g[a].push_back(b);
}

void add3(int a, int b) {
	g2[a].push_back(b);
}

int low[N], dfn[N], tot;
stack<int> stk;
int pos[N], cnt;

void tarjan(int u) {
	low[u] = dfn[u] = ++ tot;
	stk.push(u);
	for(int v : vec[u]) {
		if(!dfn[v]) {
			tarjan(v);
			low[u] = min(low[u], low[v]);
			if(low[v] >= dfn[u]) {
				cnt ++;
				add2(cnt, u);
				add2(u, cnt);
				int y;
				do {
					y = stk.top();
					stk.pop();
					add2(y, cnt);
					add2(cnt, y);
				} while(y != v);
			}
		} else low[u] = min(low[u], dfn[v]);
	}
} 

bool ins[N];
void tarjan2(int u, int f) {
	low[u] = dfn[u] = ++ tot;
	stk.push(u); ins[u] = true;
	for(int v : vec[u]) {
		if(v == f) continue;
		if(!dfn[v]) {
			tarjan2(v, u);
			low[u] = min(low[u], low[v]);
		} else if(ins[v]) low[u] = min(low[u], dfn[v]);
	}
	if(low[u] == dfn[u]) {
		cnt ++;
		int y;
		do {
			y = stk.top();
			stk.pop();
			pos[y] = cnt;
			ins[y] = false;
		} while(y != u);
	}
} 

int sz[N], dep[N], son[N], fa[N];

void dfs1(int u, int f) {
	sz[u] = 1;
	for(int v : g[u]) {
		if(v == f) continue;
		fa[v] = u;
		dep[v] = dep[u] + 1;
		dfs1(v, u);
		sz[u] += sz[v];
		if(sz[v] > sz[son[u]]) son[u] = v;
 	} 
}

int id[N], top[N];
void dfs2(int u, int topf) {
	id[u] = ++ tot;
	top[u] = topf;
	if(!son[u]) return ;
	dfs2(son[u], topf);
	for(int v : g[u]) {
		if(v == fa[u] || v == son[u]) continue;
		dfs2(v, v);
	}
}

int sz1[N], dep1[N], son1[N], fa1[N];
void dfs3(int u, int f) {
	sz1[u] = 1;
	for(int v : g2[u]) {
		if(v == f) continue;
		fa1[v] = u;
		dep1[v] = dep1[u] + 1;
		dfs3(v, u);
		sz1[u] += sz1[v];
		if(sz1[v] > sz1[son1[u]]) son1[u] = v;
 	} 
}

int id1[N], top1[N];
void dfs4(int u, int topf) {
	id1[u] = ++ tot;
	top1[u] = topf;
	if(!son1[u]) return ;
	dfs4(son1[u], topf);
	for(int v : g2[u]) {
		if(v == fa1[u] || v == son1[u]) continue;
		dfs4(v, v);
	}
}

void upchain(int x, int y, int c, int d, bool &f1, bool &f2) {
	while(top[x] != top[y]) {
		if(dep[top[x]] < dep[top[y]]) swap(x, y);
		if(id[c] >= id[top[x]] && id[c] <= id[x]) f1 = true;
		if(id[d] >= id[top[x]] && id[d] <= id[x]) f2 = true;
		x = fa[top[x]];
	}
	if(dep[x] > dep[y]) swap(x, y);
	if(id[c] >= id[x] && id[c] <= id[y]) f1 = true;
	if(id[d] >= id[x] && id[d] <= id[y]) f2 = true;
	return ;
}

void upchain1(int x, int y, int c, int d, bool &f1, bool &f2) {
	while(top1[x] != top1[y]) {
		if(dep1[top1[x]] < dep1[top1[y]]) swap(x, y);
		if(id1[c] >= id1[top1[x]] && id1[c] <= id1[x]) f1 = true;
		if(id1[d] >= id1[top1[x]] && id1[d] <= id1[x]) f2 = true;
		x = fa1[top1[x]];
	}
	if(dep1[x] > dep1[y]) swap(x, y);
	if(id1[c] >= id1[x] && id1[c] <= id1[y]) f1 = true;
	if(id1[d] >= id1[x] && id1[d] <= id1[y]) f2 = true;
	return ;
}

int main() {
	cin >> n >> e;
	cnt = n;
	for(int i = 1; i <= e; i ++) {
		int u, v;
		cin >> u >> v;
		add(u, v);
		add(v, u);
	}
	tarjan(1);
	memset(low, 0, sizeof low);
	memset(dfn, 0, sizeof dfn);
	tot = 0;
	while(stk.size()) stk.pop();
	cnt = 0;
	tarjan2(1, 1);
	for(int i = 1; i <= n; i ++) {
		for(int j : vec[i]) {
			if(pos[i] != pos[j]) add3(pos[i], pos[j]); 
		}
	}
	
	tot = 0;
	dep[1] = dep1[1] = 1;
	dfs1(1, -1);
	dfs2(1, 1);
	dfs3(1, -1);
	dfs4(1, 1);
	
	int q;
	cin >> q;
	while(q --) {
		int op;
		cin >> op;
		if(op == 1) {
			int a, b, c, d;
			cin >> a >> b >> c >> d;
			a = pos[a], b = pos[b], c = pos[c], d = pos[d];
			if(a == b) puts("yes");
			else if(c == d) puts("yes");
			else {
				bool f1, f2;
				f1 = f2 = 0;
				upchain1(a, b, c, d, f1, f2);
				if(f1 && f2) puts("no");
				else puts("yes");
			}
		} else {
			int a, b, c;
			cin >> a >> b >> c;
			bool f1, f2;
			f1 = 0;
			upchain(a, b, c, c, f1, f2);
			if(f1) puts("no");
			else puts("yes");
		}
	}
	return 0;
}
```
思路还是挺好想的，就是难写了点。
