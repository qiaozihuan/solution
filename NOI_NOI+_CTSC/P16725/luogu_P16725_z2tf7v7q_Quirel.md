[题目传送门](https://www.luogu.com.cn/problem/P16725)

# 题目大意：

- 定义可分配座位：如果当前的区间为 $L_i$ 和 $R_i$，那么可分配的区间就是 $R_i-L_i+1$ 再减去前面拿走的所有座位。  
- 有 $T$ 次询问，每次询问回答可分配座位数量的最小值的最大值。  
# 思路：

用瞪眼法可得：正向中**最后输入**的那个区间，它被分配的座位 $=$ 在所有区间里它自己独占的座位数。  
证明如下：我们要从所有可选座位中选出所有没被选走的座位，那么最后一个可以选择的座位就是前面选剩下的，也就是说他只可以选择只属于自己的座位，即可分配的座位数等于自己独占的座位数。  
由此我们可以从后往前操作即可，也就是我们只需要每次找到最大的独占的座位数，然后对它进行安排（只安排它独占的位置），这样的话我们就可以得到答案了。  
# 线段树维护过程：

**理由**：因为我们从后往前每次拿走只属于自己座位，那么别的人可以选的座位就增加了（因为如果这个座位只有两个人要，那么有一个人选完了，这个座位就一定会给另一个人），所以这是动态变动的，所以我们只用简单的方式去记录就会超时，因此我们要用线段树。  
**线段树操作过程：**

- 构建线段树，其中线段树表示为当前这个座位有多少人选择。  
- 每次找到最大独立的座位的人是谁，然后拿走属于他自己的独立座位，并且更新懒标记。  
- 在每一个座位计算完成后，记录拿的座位，然后取最小值。  
- 最后得到的最小值就是答案。  
# AC 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 1000005, M = 30005;
int n, q, L[M], R[M], cnt[M];
bool vis[M];
priority_queue<pair<int, int>> pq;
int mn[N * 4], lz[N * 4], lx[N * 4], ex[N * 4];
int c[N], x[N];
int dc[N], dx[N];
void build(int p, int l, int r) {
	lz[p] = lx[p] = 0;
	if (l == r) {
		mn[p] = c[l];
		ex[p] = x[l];
		return;
	}
	int m = (l + r) >> 1;
	build(p << 1, l, m);
	build(p << 1 | 1, m + 1, r);
	mn[p] = min(mn[p << 1], mn[p << 1 | 1]);
}
void apply(int p, int v, int id) {
	mn[p] += v;
	lz[p] += v;
	lx[p] ^= id;
}
void push(int p) {
	if (lz[p] || lx[p]) {
		apply(p << 1, lz[p], lx[p]);
		apply(p << 1 | 1, lz[p], lx[p]);
		lz[p] = lx[p] = 0;
	}
}
void upd(int p, int l, int r, int ql, int qr, int id) {
	if (ql <= l && r <= qr && mn[p] > 2) {
		apply(p, -1, id);
		return;
	}
	if (l == r) {
		int old = mn[p];
		int curx = ex[p] ^ lx[p];
		if (old == 2) {
			int j = curx ^ id;
			cnt[j]++;
			pq.push({cnt[j], j});
		}
		mn[p] = old - 1;
		ex[p] = curx ^ id;
		lz[p] = lx[p] = 0;
		return;
	}
	push(p);
	int m = (l + r) >> 1;
	if (ql <= m) upd(p << 1, l, m, ql, qr, id);
	if (qr > m) upd(p << 1 | 1, m + 1, r, ql, qr, id);
	mn[p] = min(mn[p << 1], mn[p << 1 | 1]);
}
void solve(int pos) {
	cin >> n >> q;
	for (int i = 0; i <= n + 1; i++) {
		dc[i] = dx[i] = 0;
	}
	for (int i = 1; i <= q; i++) {
		cin >> L[i] >> R[i];
		dc[L[i]]++;
		dc[R[i] + 1]--;
		dx[L[i]] ^= i;
		dx[R[i] + 1] ^= i;
	}
	int cc = 0, xx = 0;
	for (int p = 1; p <= n; p++) {
		cc += dc[p];
		xx ^= dx[p];
		c[p] = cc;
		x[p] = xx;
	}
	for (int i = 1; i <= q; i++) {
		cnt[i] = 0;
		vis[i] = false;
	}
	while (!pq.empty()) pq.pop();
	for (int p = 1; p <= n; p++) {
		if (c[p] == 1) cnt[x[p]]++;
	}
	build(1, 1, n);
	for (int i = 1; i <= q; i++) {
		pq.push({cnt[i], i});
	}
	int ans = n + 1;
	for (int step = 1; step <= q; step++) {
		while (!pq.empty()) {
			auto [v, id] = pq.top();
			if (vis[id] || v != cnt[id]) pq.pop();
			else break;
		}
		auto [v, id] = pq.top();
		pq.pop();
		ans = min(ans, v);
		vis[id] = true;
		upd(1, 1, n, L[id], R[id], id);
	}
	cout << "Case #" << pos << ": " << ans << '\n';
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int T;
	cin >> T;
	for (int i = 1; i <= T; i++) solve(i);
	return 0;
}
//本人码风不太好，尽情谅解
```
