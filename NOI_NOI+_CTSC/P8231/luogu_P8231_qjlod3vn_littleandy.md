作为整体二分的初学者，我来发篇题解。

我们考虑对于每个农场，在**修改**上二分，并且用二维树状数组统计每个格子小麦减少的数量，就很容易得到 $\mathcal O(QT\log T\log^2N)$ 的做法，但是很显然不优。

那么，考虑使用整体二分，将所有农场的询问打包起来一起二分，这样就能直接去掉一层复杂度，变为 $\mathcal O(Q\log T\log^2N)$（$Q$ 和 $T$ 同阶），细节见代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll; // 有一点卡空间吧，没有全开
const int N = 505;
const int Q = 50005;
struct query {int id, l1, r1, l2, r2; ll b;};
struct update {int x, y; ll c;};
vector <update> u[Q];
ll tr[N][N], s[N][N]; // s 是原 a 前缀和
inline void add(int x, int y, ll c) { // 二维树状数组
	for (int i = x; i < N; i += i & -i)
		for (int j = y; j < N; j += j & -j)
			tr[i][j] += c;
}
inline ll sum(int x, int y, ll res = 0) {
	for (int i = x; i; i -= i & -i)
		for (int j = y; j; j -= j & -j)
			res += tr[i][j];
	return res;
}
inline ll sum(int l1, int r1, int l2, int r2) {
	int A = sum(l2, r2);
	int B = sum(l1 - 1, r2);
	int C = sum(l2, r1 - 1);
	int D = sum(l1 - 1, r1 - 1);
	return A - B - C + D;
}
int ans[Q]; // ans 记录的是 第一次不盈利的时刻，所以最后要减去 1
// 整体二分，可能是比较好写的做法，但是常数有点大
void solve(int l, int r, vector <query> qrs) {
	if (qrs.empty()) return; // 没有询问
	if (l == r) { // 二分结束，得到答案。
		for (auto q : qrs)
			ans[q.id] = l;
		return;
	}
	int mid = l + r >> 1;
	for (int i = l; i <= mid; i++)
		for (auto U : u[i])
			add(U.x, U.y, U.c);
	vector <query> lq, rq;
	for (auto q : qrs) {
		ll t = sum(q.l1, q.r1, q.l2, q.r2);
		if (t > q.b) lq.push_back(q); // 不是 >=
		else {
			query tmp = q;
			tmp.b -= t;
			rq.push_back(tmp);
		}
	}
	for (int i = l; i <= mid; i++)
		for (auto U : u[i])
			add(U.x, U.y, -U.c); // 记得回溯
	solve(l, mid, lq), solve(mid + 1, r, rq);
}
int main() {
	int n, m, t, q;
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++)
			scanf("%lld", &s[i][j]), // 不用保留原数组，直接求前缀和
			s[i][j] += s[i - 1][j] + s[i][j - 1] - s[i - 1][j - 1];
	scanf("%d", &t);
	int l1, r1, l2, r2; ll b;
	vector <query> tmp;
	for (int i = 1; i <= t; i++) {
		scanf("%d%d%d%d%lld", &l1, &r1, &l2, &r2, &b);
		ll sum = s[l2][r2] - s[l1 - 1][r2] - s[l2][r1 - 1] + s[l1 - 1][r1 - 1];
		tmp.push_back((query) {i, l1, r1, l2, r2, sum - b}); // 表示再亏 sum - b 之后就不会盈利，有可能为负，但是无关紧要
	}
	scanf("%d", &q);
	for (int i = 1; i <= q; i++) {
		int _, x, y; ll c;
		scanf("%d", &_);
		while (_--)
			scanf("%d%d%lld", &x, &y, &c),
			u[i].push_back((update) {x, y, c});
	}
	solve(1, q + 1, tmp); // 留个心眼
	for (int i = 1; i <= t; i++)
		printf("%d ", ans[i] > q ? -1 : ans[i] - 1); // 注意特判一下
	return 0;
}
```
