[原题传送门](https://www.luogu.com.cn/problem/P5227)

## 前置知识

- 线段树

- 可删除并查集

- [P5787 二分图 /【模板】线段树分治](https://www.luogu.com.cn/problem/P5787)

## 正文

对于每一个询问，都会删除一些边。那么我们可以把其它边存到一个并查集中，再判断这些被删除边的 $u$ 和 $v$ 能不能通达就行了。为什么呢？

题目中给了一个条件：给定的图一定连通。那么，删除一条边 $<u,v>$ 后，要么全图还是连通，要么图不连通，此时 $u,v$ 一定分属两个不同的连通块。

那么题目就变成像 $\text{P5787}$ 一样了：给定一些边，在某一段时间出现。在某一个点 $j$ 查询 $c_j$ 个点对，如果这 $c_j$ 个点对不连通，那么就 $\text{Disconnected}$；反之则 $\text{Connected}$。

这样我们就可以转化为线段树分治来做了。

但是，这题是删除，不是区间增加。那怎么把删除改为区间增加呢？

我们只需开一个桶，记录第 $i$ 条边上一个删除的位置 $\text{bowl}_i$。如果下一次在 $j$ 位置又删除了 $i$，那么说明 $(\text{bowl}_i,j)$ 这个区间是没被删除的，加入线段树即可。

由于这题 $c\le 4$，所以最多分出的区间数也是 $O(n)$ 的（带一点常数），不用担心 $\text{MLE}$。

时间复杂度：$O(kc\log k\log n)$，$2\text{s}$ 绰绰有余。

$\text{Code:}$

```cpp
#include<bits/stdc++.h>

using namespace std;

const int N = 2e5 + 5;

int n, m, k;

struct edge{
	int u, v;
} e[N];int cnt;

struct bcj{
	stack<int> st;
	int fa[N], siz[N];
	void csh(int n){
		for(int i = 1; i <= n; ++i) fa[i] = i, siz[i] = 1;
	}
	int find(int i){return fa[i] == i? i: find(fa[i]);}
	void add(int a, int b){
		a = find(a), b = find(b);
		if(siz[a] > siz[b]) swap(a, b);
		fa[a] = b;
		siz[b] += siz[a];
		st.push(a);
	}
	void erase(){
		int u = st.top();
		st.pop();
		int b = fa[u];
		siz[b] -= siz[u];
		fa[u] = u;
	}
} bc1;

struct tree{
	vector<int> E;
	vector<bool> P;
	int l, r;
};

int c[N][5];

struct lt{
	tree t[N << 2];
	void build(int x, int l, int r){
		t[x].l = l, t[x].r = r;
		if(l == r) return ;
		int mid = (l + r) >> 1;
		build(2 * x, l, mid), build(2 * x + 1, mid + 1, r);
		return ;
	}
	void add(int x, int l, int r, int y){
		if(l > t[x].r || r < t[x].l) return ;
		if(l <= t[x].l && r >= t[x].r){
			t[x].E.push_back(y);
			return ;
		}
		add(2 * x, l, r, y), add(2 * x + 1, l, r, y);
		return ;
	}
	void work(int x){
		int L = t[x].E.size();
		for(int i = 0; i < L; ++i){
			int j = t[x].E[i];
			int u = e[j].u, v = e[j].v;
			if(bc1.find(u) == bc1.find(v)){
				t[x].P.push_back(0);
			} 
			else{
				bc1.add(u, v);
				t[x].P.push_back(1);
			}
		}
		if(t[x].l == t[x].r){
			bool can = 1;
			for(int i = 1; i <= c[t[x].l][0]; ++i){
				int u = e[c[t[x].l][i]].u, v = e[c[t[x].l][i]].v;
				if(bc1.find(u) != bc1.find(v)){
					can = 0; break;
				}
			}
			if(can) puts("Connected");
			else puts("Disconnected");
		}
		else work(2 * x), work(2 * x + 1);
		for(int i = 0; i < L; ++i){
			if(t[x].P[i]) bc1.erase();
		}
		return ;
	}
} t1;

int bowl[N];

inline int read(){
	int x = 0, f = 1;
	char ch = getchar();
	while((ch < '0' || ch > '9') && ch != EOF){
		if(ch == '-') f = -1;
		ch = getchar();
	}
	while(ch >= '0' && ch <= '9'){
		x = x * 10 + ch - 48;
		ch = getchar();
	}
	return x * f;
}

int main(){
	n = read(), m = read();
	bc1.csh(n + 2);
	for(int i = 1; i <= m; ++i){
		int u, v;
		u = read(), v = read();
		e[++cnt].u = u, e[cnt].v = v;
	}
	k = read();
	t1.build(1, 1, k);
	for(int i = 1; i <= k; ++i){
		c[i][0] = read();
		for(int j = 1; j <= c[i][0]; ++j){
			c[i][j] = read();
			if(bowl[c[i][j]] != i - 1){
				t1.add(1, bowl[c[i][j]] + 1, i - 1, c[i][j]);
			}
			bowl[c[i][j]] = i;
		}
	}
	for(int i = 1; i <= m; ++i){
		if(bowl[i] < k){
			t1.add(1, bowl[i] + 1, k, i);
		}
	}
	t1.work(1);
	return 0;
}
```
