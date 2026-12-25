这题是真恶心啊。。。卡常卡了一个周，最后~~对着题解抄~~借鉴了一下题解写法才过/jk

题意：有 $n$ 个点，每个点上有一个颜色 $a_i$。初始所有颜色都是未激活（$w_i=0$）。三类操作分别是：修改一个颜色的状态（即翻转 $w_i$），查询 $a_{l \dots r}$ 中有多少本质不同的未激活的颜色，修改 $a_i$。

考虑操作序列分块。对于一个操作块 $[L,R]$，我们将在这个块内被修改过的颜色拿出来，显然只有 $\mathcal O(\sqrt n)$ 个，称它们为小颜色。剩下的是大颜色。注意，小颜色包括操作 1 中被修改的颜色和操作 3 中旧颜色和新颜色。

对于小颜色，直接枚举它（设它是 $c$）。然后枚举所有包含它的操作块 $[L,R]$，这一步是 $\mathcal O(n)$ 的。然后计算它给这个块内 2 询问的贡献。它的激活状态是容易维护的。现在需要维护，单点修改，查询区间中是否有 $c$。带 $\log$ 的不要想了，我们考虑根号平衡。初始，找到所有 $a_i=c$ 的位置，把 $i$ 权值加一，操作 3 会将某些位置加一或减一，查询需要求区间和。修改总次数 $\mathcal O(n)$，查询总次数 $\mathcal O(n \sqrt n)$，分块即可。

对于大颜色，在这个块内，它们的激活状态是始终不变的。直接拿出来始终激活的大颜色，询问时需要做区间数颜色。离线扫描线，在上一个出现位置 $-1$，当前位置 $+1$，然后求区间和。修改总次数 $\mathcal O(n \sqrt n)$，查询总次数 $\mathcal O(n)$，换一个写法的分块即可。

注意：

- 第一部分中，不要先枚举操作块、再枚举小颜色。因为初始 $a_i=c$ 的位置数量和是 $\mathcal O(n)$ 的，修改总次数会升至 $\mathcal O(n \sqrt n)$。先枚举小颜色再枚举操作块就不需要每次都重新预处理了。
- 为了卡常，第一部分中枚举完小颜色和操作块后，跳过块中不涉及这个小颜色的操作 1 和操作 3。这样复杂度不会变但是会快很多。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 3e5 + 10, B = 444, D = 444;

int n, q, a[N], lst[N], nums[N * 2], cnt, L[N], R[N], b[N], LL[N], RR[N];
int buc[N * 2], res[N], id[N], di[N], z[2 * N];
int w[N * 2];
bool st[N * 2];
vector<int> pos[N * 2];
int mp[N * 2];
vector<int> op[N * 2];
int ERA[N];

struct Query {
	int op, x, t;
}que[N];

// 忽略这两个变异的分块 qwq
struct Tree {
	int a[N], sum[N / D + 10];
	inline void clear() { memset(a, 0, sizeof a), memset(sum, 0, sizeof sum); }
	inline void modify(const int x, const int d) { a[x] += d, sum[di[x]] += d; }
	inline int query(int l, int r) {
		int res = 0, i;
		if (di[l] == di[r]) {
			int j = di[l];
			if (r - l < (RR[j] - LL[j]) / 2) {
				for (i = l; i + 3 <= r; i += 4) {
					res += a[i];res += a[i+1];res += a[i+2];res += a[i+3];
				}
				for (; i <= r; ++ i ) res += a[i];
			} else {
				res += sum[j];
				for (i = LL[j]; i + 3 < l; i += 4) {
					res -= a[i];res -= a[i+1];res -= a[i+2];res -= a[i+3];
				}
				for (; i < l; ++ i ) res -= a[i];
				for (i = r + 1; i + 3 <= RR[j]; i += 4) {
					res -= a[i];res -= a[i+1];res -= a[i+2];res -= a[i+3];
				}
				for (; i <= RR[j]; ++ i ) res -= a[i];
			}
		} else {
			int R = RR[di[l]];
			if (R - l < (R - LL[di[l]]) / 2) {
				for (i = l; i + 3 <= R; i += 4) {
					res += a[i];res += a[i+1];res += a[i+2];res += a[i+3];
				}
				for (; i <= R; ++ i ) res += a[i];
			} else {
				res += sum[di[l]];
				for (i = LL[di[l]]; i + 3 < l; i += 4) {
					res -= a[i];res -= a[i+1];res -= a[i+2];res -= a[i+3];
				}
				for (; i < l; ++ i ) res -= a[i];
			}
			
			R = di[r];
			for (i = di[l] + 1; i + 3 < R; i += 4) {
				res += sum[i];res += sum[i+1];res += sum[i+2];res += sum[i+3];
			}
			for (; i < R; ++ i ) res += sum[i];
			
			int L = LL[di[r]];
			if (r - L < (RR[di[r]] - L) / 2) {
				for (i = LL[di[r]]; i + 3 <= r; i += 4) {
					res += a[i];res += a[i+1];res += a[i+2];res += a[i+3];
				}
				for (; i <= r; ++ i ) res += a[i];
			} else {
				res += sum[di[r]];
				for (i = r + 1; i + 3 <= RR[di[r]]; i += 4) {
					res -= a[i];res -= a[i+1];res -= a[i+2];res -= a[i+3];
				}
				for (; i <= RR[di[r]]; ++ i ) res -= a[i];
			}
		}
		return res;
	}
}T;

struct DS {
	int tag[N / D + 10], a[N];
	inline void modify(const int x, const int d) {
		int i, R = RR[di[x]];
		if (R - x < (R - LL[di[x]]) / 2) {
			for (i = x; i + 3 <= R; i += 4) {
				a[i] += d;a[i+1] += d;a[i+2] += d;a[i+3] += d;
			}
			for (; i <= R; ++ i ) a[i] += d;
		} else {
			tag[di[x]] += d;
			for (i = LL[di[x]]; i + 3 < x; i += 4) {
				a[i] -= d;a[i+1] -= d;a[i+2] -= d;a[i+3] -= d;
			}
			for (; i < x; ++ i ) a[i] -= d;
		}
		
		R = di[n];
		for (i = di[x] + 1; i + 3 <= R; i += 4) {
			tag[i] += d;tag[i+1] += d;tag[i+2] += d;tag[i+3] += d;
		}
		for (; i <= R; ++ i ) tag[i] += d;
	}
	inline void clear(const int x) {
		const int L = LL[di[x]];
		memset(a + L, 0, (sizeof(int)) * (RR[di[x]] - L + 1));
	}
	inline void clear() { memset(tag, 0, sizeof tag); }
	inline int query(const int l, const int r) { return a[r] + tag[di[r]] > a[l - 1] + tag[di[l - 1]]; }
}ds;

vector<int> qy[N];
vector<int> name[N * 2];
int it[N * 2];

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= n; ++ i ) {
		cin >> a[i];
		nums[ ++ cnt] = a[i];
	}
	
	for (int i = 1; i <= q; ++ i ) {
		cin >> que[i].op;
		if (que[i].op == 1) {
			cin >> que[i].x;
			nums[ ++ cnt] = que[i].x;
		} else if (que[i].op == 2) {
			cin >> que[i].x >> que[i].t;
		} else {
			cin >> que[i].x >> que[i].t;
			nums[ ++ cnt] = que[i].t;
		}
	}
	sort(nums + 1, nums + cnt + 1);
	cnt = unique(nums + 1, nums + cnt + 1) - nums - 1;
	for (int i = 1; i <= n; ++ i ) a[i] = lower_bound(nums + 1, nums + cnt + 1, a[i]) - nums;
	for (int i = 1; i <= q; ++ i )
		if (que[i].op == 1) que[i].x = lower_bound(nums + 1, nums + cnt + 1, que[i].x) - nums;
		else if (que[i].op == 3) que[i].t = lower_bound(nums + 1, nums + cnt + 1, que[i].t) - nums;
	
	memcpy(b, a, sizeof a);
	
	for (int i = 1; i <= q; ++ i ) {
		id[i] = (i + B - 1) / B;
		R[id[i]] = i;
		if (!L[id[i]]) L[id[i]] = i;
	}
	for (int i = 1; i <= n + 1; ++ i ) {
		di[i] = (i + D - 1) / D;
		RR[di[i]] = i;
		if (!LL[di[i]]) LL[di[i]] = i;
	}

	for (int i = 1; i <= id[q]; ++ i ) {
		memset(st, 0, sizeof st);
		vector<tuple<int, int, int>> vec;
		for (int j = L[i]; j <= R[i]; ++ j ) {
			auto [op, x, t] = que[j];
			if (op == 1) st[x] = 1, w[x] ^= 1;
			else if (op == 3) st[t] = st[a[x]] = 1, a[x] = t;
			else vec.emplace_back(t, x, j);
		}
		memset(mp, 0, sizeof mp);
		sort(vec.begin(), vec.end());
		int j = 1;
		T.clear();
		for (auto [x, y, id] : vec) {
			while (j <= x) {
				if (!st[a[j]] && w[a[j]] == 0) {
					if (mp[a[j]]) T.modify(mp[a[j]], -1);
					T.modify(mp[a[j]] = j, 1);
				}
				j ++ ;
			}
			res[id] += T.query(y, x);
		}
	}
	
	memcpy(a, b, sizeof a);
	for (int i = 1; i <= q; ++ i ) {
		auto [o, x, t] = que[i];
		if (o == 1) {
			if (z[x] < id[i]) {
				op[x].push_back(id[i]);
				z[x] = id[i];
			}	
			name[x].push_back(i);
		} else if (o == 3) {
			name[a[x]].push_back(i);
			if (z[a[x]] < id[i]) {
				op[a[x]].push_back(id[i]);
				z[a[x]] = id[i];
			}
			a[x] = t;
			name[t].push_back(i);
			if (z[t] < id[i]) {
				op[t].push_back(id[i]);
				z[t] = id[i];
			}
		} else {
			qy[id[i]].push_back(i);
		}
	}
	memset(w, 0, sizeof w);
	memcpy(a, b, sizeof a);
	for (int i = 1; i <= n; ++ i ) pos[a[i]].push_back(i);
	for (int i = 1; i <= cnt; ++ i ) if (op[i].size()) {
		for (int j : pos[i]) ds.modify(j, 1);
		int cnt = 0;
		
		int lst = -1;
		for (int j : op[i]) {
			for (int k : qy[j]) {
				while (it[i] < name[i].size() && name[i][it[i]] <= k) {
					auto [op, x, t] = que[name[i][it[i]]];
					if (op == 1) w[i] ^= 1;
					else {
						if (a[x] == i) ds.modify(x, -1);
						a[x] = t;
						ERA[ ++ cnt] = x;
						if (t == i) ds.modify(x, 1);
					}
					it[i] ++ ;
				}
				if (!w[i]) res[k] += ds.query(que[k].x, que[k].t);
			}
		}
		
		for (int j : pos[i]) if (a[j] == i) ds.clear(j);
		for (int k = 1; k <= cnt; ++ k ) {
			int j = ERA[k];
			if (a[j] == i) ds.clear(j);
			a[j] = b[j];
		}
		ds.clear();
	}
	
	for (int i = 1; i <= q; ++ i )
		if (que[i].op == 2) cout << res[i] << '\n';
	
	return 0;
}
```
