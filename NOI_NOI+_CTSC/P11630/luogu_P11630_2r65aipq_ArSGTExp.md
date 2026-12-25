本题解非常意识流，题解作者非常没有水平，仅供参考。

有 $n$ 个士兵站成一排。初始时，编号为 $i$ 的士兵血量为 $a_i$。

你可以进行若干次（也可以不进行）进攻。每次进攻时，你可以选择一段区间 $[l, r](1 \le l \le r \le n)$，将编号在这一段区间内的士兵的血量减少 $1$。每次进攻需要付出 $m$ 的代价。

在所有的进攻结束后，若第 $i$ 个士兵的血量不超过 $0$，那么你会获得 $b_i$ 的收益。由于士兵中敌友混杂，$b_i$ 有可能是负数。注意每个士兵的收益只会获得一次。

你需要找到一个进攻方案，来最大化收益总和减去代价总和。形式化地，设在你的方案进攻了 $k$ 次，最终第 $i$ 个士兵的血量为 $c_i$，令 $p_i$ 在 $c_i \le 0$ 时为 $1$ 否则为 $0$，则你需要最大化 $\left(\sum_{i=1}^n p_i \times b_i\right) -m\times k$。最终，你需要给出收益总和减去代价总和的最大值即可。

- $1\le n,\sum n\le 5\times 10^5$，$1\le m\le 10^9$；
- 对于任意的 $1 \le i \le n$，有 $1\le a_i\le 10^9$，$-10^9\le b_i\le 10^9$。

有人说比天天爱打卡难，但我没看出来难在哪。

做法是，考虑较好的方案长相。由于你每次操作的 $l, r$ 任选，所以我声称每个点的攻击次数一定是 $\in \{0, a_i - 1, a_i\}$，否则显然可以调整。这里包含 $a_i - 1$ 的原因是，我们想要减少段数，如果不杀 $i$ 士兵而左右的士兵都被打了，我们希望它能“过渡”尽可能多的攻击，使得更多的攻击连续进行。对所有可能的打击次数离散化。

直接 DP。设 $dp_{i, j}$ 表示 $i$ 兵打 $j$ 次，那么转移分在该点不新增打击和在该点新增打击。

不打击：给所有 $j$ 大于等于 $a_i$ 的位置加上 $b_i$。

打击：对于 $dp_{i, j}$ 收益为打击次数消耗，那么求的就是 $\min(dp_{i - 1, k} - m \max(0, j - k))$。第一种降低打击次数无消耗，求的就是 $dp$ 的前缀 max，第二种升高打击次数，这个是 $\min(dp_{i - 1, k} + mk) - mj$。

不难发现刚才的操作都可以上线段树。线段树维护 dp 最大值和 $dp + mk$ 状物最大值即可。

```cpp
struct SGT {
	struct P { int mx, mxx, tag; } tr[4000010];
	int fl(int p) { return p << 1; }
	int fr(int p) { return (p << 1) | 1; }
	void Apply(int p, int nm) { tr[p].mx += nm, tr[p].mxx += nm, tr[p].tag += nm; }
	void Push(int p) { tr[p].mx = max(tr[fl(p)].mx, tr[fr(p)].mx); tr[p].mxx = max(tr[fl(p)].mxx, tr[fr(p)].mxx); }
	void DownTag(int p) { Apply(fl(p), tr[p].tag), Apply(fr(p), tr[p].tag), tr[p].tag = 0; }
	void ModifyR(int p, int l, int r, int ql, int qr, int nm) {
		if(ql <= l && r <= qr) { Apply(p, nm); return; }
		DownTag(p); int mid = (l + r) >> 1;
		if(ql <= mid) ModifyR(fl(p), l, mid, ql, qr, nm);
		if(mid < qr) ModifyR(fr(p), mid + 1, r, ql, qr, nm);
		Push(p);
	}
	void ModifyP(int p, int l, int r, int qp, int dp, int wdp) {
		if(l == r) { tr[p].mx = max(tr[p].mx, dp), tr[p].mxx = max(tr[p].mxx, wdp); return; }
		DownTag(p); int mid = (l + r) >> 1;
		if(qp <= mid) ModifyP(fl(p), l, mid, qp, dp, wdp);
		else ModifyP(fr(p), mid + 1, r, qp, dp, wdp);
		Push(p);
	}
	void clear(int n) {
		for(int i = 1; i <= (n << 2); i++) tr[i].mx = tr[i].mxx = -INF, tr[i].tag = 0;
		ModifyP(1, 1, n, 1, 0, 0);
	}
	int AskDP(int p, int l, int r, int ql, int qr) {
		if(ql <= l && r <= qr) return tr[p].mx;
		DownTag(p); int mid = (l + r) >> 1, res = -INF;
		if(ql <= mid) res = max(res, AskDP(fl(p), l, mid, ql, qr));
		if(mid < qr) res = max(res, AskDP(fr(p), mid + 1, r, ql, qr));
		return res;
	}
	int AskWDP(int p, int l, int r, int ql, int qr) {
		if(ql <= l && r <= qr) return tr[p].mxx;
		DownTag(p); int mid = (l + r) >> 1, res = -INF;
		if(ql <= mid) res = max(res, AskWDP(fl(p), l, mid, ql, qr));
		if(mid < qr) res = max(res, AskWDP(fr(p), mid + 1, r, ql, qr));
		return res;
	}
} sgt;
struct Mdf { int p, ht, nm; } Mdfs[3];
int n, m, cur;
int S[1000010], a[500010], b[500010];
gp_hash_table<int, int> dy;
int ps[3];
signed main() {
	int T; cin >> T;
	while(T--) {
		cin >> n >> m; cur = 0;
		for(int i = 1; i <= n; i++) {
			cin >> a[i] >> b[i];
			S[++cur] = a[i]; (a[i] > 0 ? S[++cur] = a[i] - 1 : cur = cur);
		} S[++cur] = 0;
		sort(S + 1, S + cur + 1); cur = unique(S + 1, S + cur + 1) - (S + 1); dy.clear();
		for(int i = 1; i <= cur; i++) dy[S[i]] = i;
		sgt.clear(cur);
		for(int i = 1; i <= n; i++) {
			ps[0] = 0, ps[1] = a[i]; int cntp = 1;
			if(a[i] > 1) ps[++cntp] = a[i] - 1;
			for(int j = 0; j <= cntp; j++) {
				Mdfs[j] = {dy[ps[j]], ps[j], max(sgt.AskDP(1, 1, cur, dy[ps[j]], cur), (dy[ps[j]] > 1) ? sgt.AskWDP(1, 1, cur, 1, dy[ps[j]] - 1) - m * ps[j] : -INF) + (ps[j] >= a[i] ? b[i] : 0)};
			}
			sgt.ModifyR(1, 1, cur, dy[a[i]], cur, b[i]);
			for(int j = 0; j <= cntp; j++) sgt.ModifyP(1, 1, cur, Mdfs[j].p, Mdfs[j].nm, Mdfs[j].nm + m * Mdfs[j].ht);
		}
		cout << sgt.tr[1].mx << '\n';
	}
	return 0;
}
```

代码里的 wdp 就是带 mk 权的 dp。
