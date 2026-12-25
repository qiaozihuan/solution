# 乌拉尔高速公路题解

这道题需要对于 $n$ 个区间维护权值大小关系，并输出一种满足条件的顺序即可。按照经验，不难发现，可以建一条边 $a \to b$ 表示深度 $a$ $>$ $b$。
那么做法就清晰了，对于 $k$ 个区间，建若干条边 $p_{i+1} \to p_i$，对于这些区间以外的其他区间，我们需要将他们全部指向这 $k$ 个区间中最深的那一个。
问题出现了，如果暴力建图的话就会超时，需要优化。

这时我们可以尝试使用线段树优化建边，我们可以新建一个节点用于中转，让它连向矿井中最深的岩层，每次在矿井遇到一个岩层时，如果前面的一些矿井没有碰到这个岩层，那就让这个岩层连向这些矿井之下的中转节点。

考虑如何维护：以矿井为下标建线段树，树中建边，父节点指向子节点，叶子节点指向各个矿井中的中转节点。对于每个岩层 $i$，记录上一次遇到他的矿井 $l$，每次遇到他的时候，假设当前矿井为 $r$，就可以建边 $i \to [l+1, r-1]$。这部分是易于实现的。显然为了图的完整性，在首次进入某个岩层时，要让 $l$ 为上一个遇到的矿井；离开某个岩层是，若 $r$ 为上遍历到一个矿井，要建边 $i$ $\to$ $[l+1, r]$。

总复杂度 $O(\sum k \cdotp \log (n) )$。

```cpp
#include <bits/stdc++.h>
#define ls (p << 1)
#define rs ((p << 1) | 1)
using namespace std;
constexpr int N = 100005;
int n, m, in[N<<3], las[N];
vector<int> to[N<<3], p[N];
void add(const int u, const int v){ to[u].push_back(v), ++ in[v]; }

void build(const int l, const int r, const int p){
	if(l == r){
		add(n+m+p, n+l);
		return;
	}
	const int mid = ((l + r) >> 1);
	build(l, mid, ls);
	build(mid+1, r, rs);
	add(n+m+p, n+m+ls);
	add(n+m+p, n+m+rs);
}

void upd(const int L, const int R, const int u, const int l, const int r, const int p){
	if(r < L or R < l)
		return;
	if(L <= l and r <= R){
		add(u, n+m+p);
		return;
	}
	const int mid = ((l + r) >> 1);
	upd(L, R, u, l, mid, ls);
	upd(L, R, u, mid+1, r, rs);
}

struct OPERATOR{
	int x, typ, id;
	bool operator < (const OPERATOR &rhs) const{ 
		return ((x == rhs.x)? (typ < rhs.typ): (x < rhs.x));
	} 
}op[3*N];
int cntop;

signed main(){
	int l, r, k, x, p0;
	ios::sync_with_stdio(false);
	cin >> n;
	for(int i = 1; i <= n; i ++){
		cin >> l >> r;
		op[++cntop] = {l, -1, i};
		op[++cntop] = {r, 1, i};
	}
	cin >> m;
	for(int i = 1; i <= m; i ++){
		cin >> x >> k;
		op[++cntop] = {x, 0, i};
		while(k--){
			cin >> p0;
			p[i].push_back(p0);
		}
	}
	sort(op+1, op+cntop+1);
	build(1, m, 1);
	int lasx = 0;
	for(int i = 1; i <= cntop; i ++){
		const int typ = op[i].typ, idx = op[i].id;
		if(typ == -1){
			las[idx] = lasx;
		}else if(typ == 0){
			int lasp = 0;
			for(auto p0: p[idx]){
				add(p0, lasp);
				const int x = las[p0] + 1, y = idx - 1;
				if(x <= y)
					upd(x, y, p0, 1, m, 1);
				las[p0] = idx;
				lasp = p0;
			}
			add(n+idx, lasp);
			lasx = idx;
		}else{
			const int x = las[idx] + 1, y = lasx;
			if(x <= y)
				upd(x, y, idx, 1, m, 1);
		}
	}
	stack<int> ans;
	queue<int> q;
	for(int i = 0; i < (N << 3); i ++)
		if(not in[i])
			q.push(i); 
	while(not q.empty()){
		const int u = q.front(); q.pop();
		if(0 < u and u <= n)
			ans.push(u);
		for(auto v: to[u])
			if(not --in[v])
				q.push(v);
	}
	while(not ans.empty()){
		cout << ans.top() << ' ';
		ans.pop();
	}
	cout << endl;
	return 0;
} 
```
