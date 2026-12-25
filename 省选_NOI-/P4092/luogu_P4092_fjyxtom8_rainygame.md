遇到这种题，我们第一个想到的应该就是树剖。

先树剖一下，然后考虑如何查询。

我们可以发现，树剖完之后，如果在这条链上有最近祖先，那么答案就是这个最近祖先，否则再往上跳即可。

问题就是如何快速求出最近祖先。

如果 $u$ 在这条链上有最近祖先 $v$，那么在这条链上 $u$ 的 dfs 序一定大于等于 $v$ 的 dfs 序（注意这个 dfs 序指的是处理重链的那个 dfs 的 dfs 序，不是普通的 dfs 序），而且 $v$ 还是满足条件的所有祖先中 dfs 序最大的那个。

有的读者可能反应过来：**这不就是查询前驱吗？**

没错，所以我们可以使用平衡树来解。但是这个题用平衡树有些大费周章了。我们可以考虑使用 `set` 来代替平衡树。

但是 `set` 的 `lower_bound` 只能查询后继，所以插入之前需要把 dfs 序取一下相反数，到时候取出来之后再取一次即可。取出来的数是 dfs 序，还需要映射成实际的节点编号。

时间复杂度 $O(n \log^2 n)$。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define MAXN 100001

int n, q, u, v, cnt;
int id[MAXN], id2[MAXN];
int dep[MAXN], top[MAXN], son[MAXN], siz[MAXN], fa[MAXN];
vector<int> e[MAXN];
set<int> st[MAXN];
char opt;

void dfs1(int x, int f){
	fa[x] = f;
	dep[x] = dep[f] + 1;
	siz[x] = 1;
	for (auto i: e[x]){
		if (i != f){
			dfs1(i, x);
			siz[x] += siz[i];
			if (siz[son[x]] < siz[i]) son[x] = i;
		}
	}
}

void dfs2(int x, int tp){
	top[x] = tp;
	id[x] = ++cnt;
	id2[cnt] = x;
	if (!son[x]) return;
	dfs2(son[x], tp);
	for (auto i: e[x]){
		if (i != fa[x] && i != son[x]) dfs2(i, i);
	}
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    
    cin >> n >> q;
    for (int i(1); i<n; ++i){
    	cin >> u >> v;
    	e[u].push_back(v);
    	e[v].push_back(u);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	st[1].insert(-1);
	
	while (q--){
		cin >> opt >> u;
		if (opt == 'C') st[top[u]].insert(-id[u]);
		else{
			while (st[top[u]].lower_bound(-id[u]) == st[top[u]].end()) u = fa[top[u]];
			cout << id2[-*st[top[u]].lower_bound(-id[u])] << '\n';
		}
	}

    return 0;
}

```
