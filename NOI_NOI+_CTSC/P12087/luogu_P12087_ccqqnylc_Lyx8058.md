### 思路

看到单点修改区间查询肯定想到了线段树，然后矩阵没想到咋做，于是选择维护信息合并。

那么思考一下需要维护什么。首先数位 dp 一般要维护一个是否达到上限的 `lim` 的。然后转移的时候我们需要知道一个区间开头和结尾的数是什么。

所以定义 $W_{p, l, r, 0/1}$ 表示节点 $p$ 这个区间左端点数字为 $l$，右端点数字为 $r$，是否达到上界即可。

转移直接如果左边没有上界右边直接预处理一个 $f_{len, l, r}$ 表示长度为 $len$ 的数字可以随便填的方案，否则看右侧是否上界然后转移就可以了。

这一次转移是 $10 ^ 4$ 的，但是注意到我们只需要判断 `13` 连续串所以只需要有 $3$ 个有用值，就是 $1$，$3$，和其他数。所以次数降低为 $3 ^ 4$，然后就过了。

然后就做完了。我们优化取模然后算 dp 的时候剪一下枝差不多了，卡卡常就过了。

（其实我没卡常，洛谷机子还是太快了）

### 代码

:::success[Code]
```cpp
#include <bits/stdc++.h>

#define ll long long
using namespace std;
const int mod = 1e9 + 7;
void add(ll &x) {while (x >= mod) x -= mod; while (x < 0) x += mod; }
const int N = 1e5 + 5;
int n, q;
int d[N];
ll f[N][3][3];
// 0 : (others) 1 : (1) 2 : (3)
// int u[3][2], v[3][2];
int R(int x) {
	if (x == 1) return 1;
	if (x == 3) return 2;
	return 0;
}
struct node {
	ll w[3][3][2];
	int len;
	node() {
		memset(w, 0, sizeof(w));
		len = 0;
	}
	node operator + (const node &R) const {
		node C;
		for (int a = 0; a < 3; a++) {
			for (int b = 0; b < 3; b++) {
				for (int c = 0; c < 3; c++) {
					for (int d = 0; d < 3; d++) {
						if (b == 1 && c == 2) continue;
						// lim = 1
						add(C.w[a][d][1] += w[a][b][1] * f[R.len][c][d] % mod);
						// lim = 0
						 // lim2 = 1
						add(C.w[a][d][1] += w[a][b][0] * R.w[c][d][1] % mod);
						 // lim2 = 0;
						add(C.w[a][d][0] += w[a][b][0] * R.w[c][d][0] % mod);
					}
				}
			}
		}
		C.len = len + R.len;
		return C;
	}
};
struct Tree {
	node tr[N << 2];
	void up(int p) {
		tr[p] = tr[p << 1] + tr[p << 1 | 1];
		return ;
	}
	void build(int s, int t, int p) {
		if (s == t) {
			for (int j = 0; j < 3; j++) tr[p].w[j][j][0] = tr[p].w[j][j][1] = 0;
			for (int j = 0; j <= d[s]; j++) tr[p].w[R(j)][R(j)][(j != d[s])]++;
			tr[p].len = 1;
			return ;
		}
		int mid = (s + t) >> 1;
		build(s, mid, p << 1);
		build(mid + 1, t, p << 1 | 1);
		up(p);
		return ;
	}
	void upd(int s, int t, int p, int x) {
		if (s == t) {
			for (int j = 0; j < 3; j++) tr[p].w[j][j][0] = tr[p].w[j][j][1] = 0;
			for (int j = 0; j <= d[s]; j++) tr[p].w[R(j)][R(j)][(j != d[s])]++;
			return ;
		}
		int mid = (s + t) >> 1;
		if (x <= mid) upd(s, mid, p << 1, x);
		else upd(mid + 1, t, p << 1 | 1, x);
		up(p);
		return ;
	}
	node qry(int s, int t, int p, int l, int r) {
		if (l <= s && t <= r) return tr[p];
		int mid = (s + t) >> 1;
		if (r <= mid) return qry(s, mid, p << 1, l, r);
		if (l > mid) return qry(mid + 1, t, p << 1 | 1, l, r);
		return qry(s, mid, p << 1, l, r) + qry(mid + 1, t, p << 1 | 1, l, r);
	}
	void upd(int x) {
		upd(1, n, 1, x);
	}
	node qry(int l, int r) {
		return qry(1, n, 1, l, r);
	}
}seg;
signed main() {

	ios :: sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		char x;
		cin >> x;
		d[i] = x - '0';
	}
	f[1][0][0] = 8;
	f[1][1][1] = 1;
	f[1][2][2] = 1;
	for (int a = 0; a < 3; a++) {
		for (int i = 2; i <= n; i++) {
			for (int j = 0; j < 3; j++) {
				if (!f[i - 1][a][j]) continue;
				for (int nxt = 0; nxt < 3; nxt++) {
					if (nxt == 2 && j == 1) continue;
					int w = (nxt == 0 ? 8 : 1);
					add(f[i][a][nxt] += f[i - 1][a][j] * w % mod);
				}
			}
		}
	}
	seg.build(1, n, 1);
	ll ans = 0;
	node A = seg.qry(1, n);
	for (int a = 0; a < 3; a++) {
		for (int b = 0; b < 3; b++) {
			add(ans += A.w[a][b][0]);
			add(ans += A.w[a][b][1]);
		}
	}
	cout << ans << '\n';
	while (q--) {
		int op;
		cin >> op;
		if (op == 2) {
			int p, x;
			cin >> p >> x;
			d[p] = x; // 单点修改
			seg.upd(p);
		}
		else {
			int l, r;
			cin >> l >> r;
			node A = seg.qry(l, r);
			ll ans = 0;
			for (int a = 0; a < 3; a++) {
				for (int b = 0; b < 3; b++) {
					add(ans += A.w[a][b][0]);
					add(ans += A.w[a][b][1]);
				}
			}
			cout << ans << '\n';
		}
	}
	return 0;
}
```
:::
