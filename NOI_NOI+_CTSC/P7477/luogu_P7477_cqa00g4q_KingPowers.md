[题目链接](https://www.luogu.com.cn/problem/P7477)

大套路题。

首先考虑如果限制只有给定的 $m$ 组关系该怎么做，不难发现就是一个简单的 2-SAT 问题：相当于是给定 $n$ 个变量，每个变量取 $0/1$ 的含义为划分到 $a$ 或 $b$ 集合。对于每组限制给定的 $x$ 和 $y$，在 $x_0$ 和 $y_1$、$x_1$ 和 $y_0$ 之间连双向边即可。

现在加入 $k$ 的限制，不难发现 $k$ 变大肯定更劣，因此可以二分 $k$，问题转化为在 $k$ 确定时判定是否有解。同样考虑 2-SAT，对于每个 $i$，向每个满足第一个条件的 $j$ 连边 $i_0\to j_1$ 和 $j_0\to i_1$，向每个满足第二个条件的 $j$ 连边 $i_1\to j_0$ 和 $j_1\to i_0$，跑 2-SAT 判定即可，但不难发现边数的上限为 $O(n^2)$，无法通过。

尝试优化建图的过程，不难发现连边的限制是一个二维偏序的形式，与 ARC165F 类似，套路地想到分治或者主席树，~~因为主席树优化建图我不会写~~，因此这里使用的是分治。

第一维的限制是下标，不需要在外部进行任何排序，在分治过程中对 $v_i$ 进行归并排序，每次只考虑右区间跨过中点对左区间的连边即可。不难发现右区间每个点对左区间的连边一定是一段前缀或者后缀，那么每一层分治只需要再做一个经典的前后缀优化建图就可以了，也就是新建出来几排虚点，连成条链，具体实现方式参考代码容易理解。

不难发现这样的边数为 $T(n)=2T(n/2)+O(n)=O(n\log n)$，因此带上外层二分总时间复杂度就是 $O(n\log n\log V)$ 的，其中 $V$ 为值域。

```cpp
#include<bits/stdc++.h>
#define For(i, a, b) for(int i = (a); i <= (b); i++)
#define Rof(i, a, b) for(int i = (a); i >= (b); i--)
using namespace std;
const int N = 1e6 + 5, M = 5e6 + 5;
struct node{
	int w, id;
}a[N], tmp[N];
int n, m, v[N], pre[N][2], suf[N][2];
struct edge{
	int nxt, to;
}e[M], te[M];
int tot, cnt, tcnt, head[N], thead[N];
int tim, id, top, low[N], dfn[N], col[N], st[N];
void add_edge(int u, int v){e[++cnt] = {head[u], v}; head[u] = cnt;}
void Tarjan(int now){
	dfn[now] = low[now] = ++tim;
	st[++top] = now;
	for(int i = head[now]; i; i = e[i].nxt){
		int to = e[i].to;
		if(!dfn[to]) Tarjan(to), low[now] = min(low[now], low[to]);
		else if(!col[to]) low[now] = min(low[now], dfn[to]);
	}
	if(low[now] == dfn[now]){
		col[now] = ++id;
		int x = st[top--];
		while(x != now){
			col[x] = id;
			x = st[top--];
		}
	}
}
bool solve_2sat(){  //以上主要是 2-SAT 部分
	tim = id = top = 0;
	memset(low, 0, sizeof low);
	memset(dfn, 0, sizeof dfn);
	memset(col, 0, sizeof col);
	For(i, 1, tot) if(!dfn[i]) Tarjan(i);
	For(i, 1, n) if(col[i] == col[i + n]) return 0;
	return 1;
}
void solve(int l, int r, int k){
	if(l == r) return;
	int mid = (l + r) >> 1, siz = l - 1;
	solve(l, mid, k); solve(mid + 1, r, k);
	For(i, l, mid){
		pre[i][0] = ++tot; pre[i][1] = ++tot;  //pre[i][0]:[l,i]的所有点都划分到了b pre[i][1]:[l,i]中存在一个点划分到了a
		add_edge(pre[i][0], a[i].id + n); add_edge(a[i].id, pre[i][1]);
		suf[i][0] = ++tot; suf[i][1] = ++tot;  //suf[i][0]:[i,mid]的所有点都划分到了a suf[i][1]:[i,mid]的所有点都划分到了b
		add_edge(suf[i][0], a[i].id); add_edge(a[i].id + n, suf[i][1]);
	}
	For(i, l + 1, mid){
		add_edge(pre[i][0], pre[i - 1][0]);
		add_edge(pre[i - 1][1], pre[i][1]);
		add_edge(suf[i - 1][0], suf[i][0]);
		add_edge(suf[i][1], suf[i - 1][1]);
	}
	for(int i = mid + 1, j = l - 1; i <= r; i++){  //每个点用双指针找出要连边的前缀
		while(j + 1 <= mid && a[j + 1].w <= a[i].w - k) j++;
		if(j >= l) add_edge(a[i].id, pre[j][0]), add_edge(pre[j][1], a[i].id + n);
	}
	for(int i = r, j = mid + 1; i >= mid + 1; i--){  //同上，不过是后缀
		while(j - 1 >= l && a[j - 1].w >= a[i].w + k) j--;
		if(j <= mid) add_edge(a[i].id + n, suf[j][0]), add_edge(suf[j][1], a[i].id);
	}
	int posl = l, posr = mid + 1;
	while(posl <= mid && posr <= r){  //按照vi归并
		if(a[posl].w < a[posr].w) tmp[++siz] = a[posl], posl++;
		else tmp[++siz] = a[posr], posr++;
	}
	while(posl <= mid) tmp[++siz] = a[posl], posl++;
	while(posr <= r) tmp[++siz] = a[posr], posr++;
	For(i, l, r) a[i] = tmp[i];
}
bool check(int mid){
	tot = 2 * n; cnt = tcnt;
	memcpy(e, te, sizeof te);
	memcpy(head, thead, sizeof thead);
	For(i, 1, n) a[i].w = v[i], a[i].id = i;
	solve(1, n, mid);
	return solve_2sat();
}
void Solve(){
	cin >> n >> m;
	For(i, 1, n) cin >> a[i].w, a[i].id = i, v[i] = a[i].w;
	For(i, 1, m){
		int x, y; cin >> x >> y;
		add_edge(x, y + n); add_edge(y, x + n);
		add_edge(x + n, y); add_edge(y + n, x);
	}
	memcpy(te, e, sizeof e);
	memcpy(thead, head, sizeof head);
	tcnt = cnt;
	int l = 0, r = *max_element(v + 1, v + n + 1), ans = -1;
	while(l <= r){
		int mid = (l + r) >> 1;
		if(check(mid)) r = mid - 1, ans = mid;
		else l = mid + 1;
	}
	cout << ans << '\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T = 1; //cin >> T;
	while(T--) Solve();
	return 0;
}
```
