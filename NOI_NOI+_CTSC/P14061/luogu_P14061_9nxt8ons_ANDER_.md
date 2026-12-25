### Hint1

$\Theta(n) - \Theta(1)$ 判断一个子串是否是回文串。

### Hint2

对于一组询问，选出哪些长度的回文串就能覆盖答案？考虑贪心。

### Hint3

分别解决 $k$ 较小和较大两种情况，考虑根号分治。

### Hint4

使用[弹飞绵羊](https://www.luogu.com.cn/problem/P3203)的经典 trick，平衡复杂度。

### 对应 Hint1、2

可以使用 Manacher 预处理 $R$ 数组，解决 $\Theta(n) - \Theta(1)$ 判断回文子串问题。

容易发现，对于一组询问 $(l,r,k)$，选择长度太大的回文串是不优的，因为可能会占用其余串的位置。更具体地，因为回文串长度的奇偶分别，只选择长度为 $k,k + 1$ 的串就能覆盖所有答案了。

考虑一个左端点 $l$，我们贪心地能选则选：

- 若 $s_{l\sim l + k - 1}$ 回文，则该区间至多覆盖后面一个串的位置。我们将其提前一定不劣。
- 若 $s_{l\sim l + k}$ 回文，假定不选，下一次再选择的右端点至少为 $l + k$，即对应 $s_{l + 1\sim l + k}$。我们的选法未覆盖更多位置，不劣。

所以贪心是成立的。

通过 $\Theta(n^2)$ 枚举每个位置直接贪心，就能通过子任务 $1\sim 3$。

### 对应 Hint3

设一个阈值 $B$，考虑根号分治：

- $k \le B$ 时，$k$ 至多 $B$ 种。对于一种 $k$，可以维护每个点后，第一个合法的回文串位置。套用倍增可以做到 $\Theta(Bn\log n) - \Theta(n\log n)$。这个算法可以直接通过 $B = 1$ 的子任务 $4$。

- $k > B$ 时，答案至多为 $\frac{n}{B}$。对 $R$ 建立 ST 表维护区间最大值，每次寻找下一个最近合法串，直接二分判定最大值是否 $\ge k$ 即可。时间复杂度做到 $\Theta(n\log n) - \Theta(\frac{n^2\log n}{B})$。

直接取 $B = \sqrt n$ 即可做到 $\Theta(n\sqrt n\log n)$，可以通过子任务 $5$。

### 对应 Hint4

发现上述两个分治中，预处理和查询的时间复杂度都相差了 $\sqrt n$ 倍，提示平衡复杂度。

先考虑 $k \le \sqrt n$ 的情况。

回顾弹飞绵羊的经典做法，考虑序列分块。设阈值 $B_1$，将序列分成长度为 $B_1$ 的块。对位置 $i$，维护：

- 不考虑重叠，向后第一个 $R \ge k$ 的回文中心位置 $suf_i$。
- 向后的下一个合法回文中心的位置 $nxt_i$。
- 向后第一次跳出该块后的位置 $out_i$，对应跳了多少次 $cnt_i$。

对于每个 $k$ 都暴力重构一次，时间复杂度 $\Theta(n\sqrt n)$。对于询问，优先考虑在块间跳，不行了再在块内跳，时间复杂度 $\Theta(\frac{n^2}{B_1} + nB_1)$。取 $B_1 = \sqrt n$ 做到 $\Theta(n\sqrt n)$。

考虑 $k > \sqrt n$ 的情况。

只需尝试维护暴力跳即可，考虑把回文中心按照半径升序排序，询问按照 $k$ 升序排序。初始情况所有回文中心均合法，考虑序列分块维护删点：

- 对于每个位置 $i$，维护该位置再块内对应的第一个合法位置 $nxt_i$。

- 对于每个块 $i$，维护从块开头跳到的第一个合法位置 $out_i$。

删除时暴力重构需要的块，并把 $out_i$ 重构，时间复杂度 $\Theta(nB_2)$。询问时先尝试跳块内，不行了再跳块外。时间复杂度 $\Theta(\frac{n^2}{B_2})$。取 $B_2 = \sqrt n$ 做到 $\Theta(n\sqrt n)$。

这两个部分的优化，都不写 $\Theta(n\sqrt n \log n)$，写一个令阈值为 $\sqrt{n\log n}$ 做到 $\Theta(n\sqrt{n\log n})$，写两个就是 $\Theta(n\sqrt n)$ 了。

### Code

略微调参即可通过，最慢点 $1.11$ 秒。

``` cpp
#include<bits/stdc++.h>
#define int unsigned int
#define endl '\n'
//#define MSOD

using namespace std;
using ll = long long;

const int N = 2e5 + 5;

int n, m, q, C, K;
int ans[N], R[N * 2];
char s[N * 2];

struct info {
	int l, r, k, id;
	info() {}
	info(int l_, int r_, int k_, int id_) : l(l_), r(r_), k(k_), id(id_) {}
};

int I(int p, int k) {return p + k + ((p ^ k) & 1);}


void mana() {
	string ss;
	cin>>ss;
	s[++ m] = '?';
	for(int i = 0 ; i < n ; i ++) s[++ m] = '#', s[++ m] = ss[i];
	s[++ m] = '#';
	n = m;
	for(int i = 1, c = 0, r = 0 ; i <= n ; i ++) {
		if(i <= r) R[i] = min(r - i + 1, R[2 * c - i]); 	
		else R[i] = 1;
		while(s[i - R[i]] == s[i + R[i]]) R[i] ++;
		if(i + R[i] - 1 >= r) r = i + R[i] - 1, c = i;
	}
	for(int i = 1 ; i <= n ; i ++) R[i] --;
	return;
}

namespace P1 {
	int t;
	int B[N * 2], br[N * 2], cnt[N * 2], suf[N * 2], nxt[N * 2], out[N * 2];
	info Q[N];
	void add(int l, int r, int k, int id) {return Q[++ t] = info(l, r, k, id), void();}
	void init() {
		for(int i = 1 ; i <= n ; i ++) B[i] = (i + K - 1) / K;
		for(int i = 1 ; i <= B[n] ; i ++) br[i] = min(n, i * K);
		return;
	}
	void bld(int k) {
		nxt[n + 1] = out[n + 1] = n + 1;
		for(int i = n, lst = n + 1 ; i >= 1 ; i --) {
			bool ok = R[i] >= k;
			if(ok) lst = i;
			suf[i] = lst;
			if(ok) {
				int q = I(i, k) + k;
				int v = (q <= n) ? suf[q] : n + 1;
				nxt[i] = out[i] = v;
				int bi = B[i];
				if(v <= br[bi]) {
					cnt[i] = 1 + cnt[v];
					out[i] = out[v];
				} else {
					cnt[i] = 1;
				}
			}
		}
		return;
	}
	void calc() {
		init();
		sort(Q + 1, Q + t + 1, [](const info& x, const info& y) -> bool{return x.k < y.k;});
		for(int i = 1 ; i <= t ; i ++) {
			int l = Q[i].l, r = Q[i].r, k = Q[i].k, id = Q[i].id;
			if(k != Q[i - 1].k) bld(k);
			if(l + k > r) continue;
			int pos = suf[l + k];
			int res = 0;
			while(I(out[pos], k) <= r) res += cnt[pos], pos = out[pos];
			while(I(nxt[pos], k) <= r) res ++, pos = nxt[pos];
			if(I(pos, k) <= r) res ++;
			ans[id] = res;
		}
		return;
	}
};

namespace P2 {
	int t;
	bool del[N * 2];
	int a[N * 2], B[N * 2], bl[N * 2], br[N * 2], nxt[N * 2], out[N * 2];
	info Q[N];
	void add(int l, int r, int k, int id) {return Q[++ t] = info(l, r, k, id), void();}
	void init() {
		for(int i = 1 ; i <= n ; i ++) B[i] = (i + K - 1) / K, nxt[i] = i;
		for(int i = 1 ; i <= B[n] ; i ++) bl[i] = (i - 1) * K + 1, br[i] = min(n, i * K), out[i] = bl[i];
		return;
	}
	int D(int x) {
		if(x > n) return n + 1;
		int nx = nxt[x];
		if(nx != n + 1) return nx;
		int bn = B[n];
		int bx = B[x];
		if(bx == bn) return n + 1;
		return out[bx + 1];
	}
	void calc() {
		init();
		sort(Q + 1, Q + t + 1, [](const info& x, const info& y) -> bool{return x.k < y.k;});
		iota(a + 1, a + n + 1, 1);
		sort(a + 1, a + n + 1, [](int x, int y) -> bool{return R[x] < R[y];});
		int idx = 0;
		int bn = B[n];
		for(int i = 1 ; i <= t ; i ++) {
			int l = Q[i].l, r = Q[i].r, k = Q[i].k, id = Q[i].id;
			int old_idx = idx;
			while(idx < n && R[a[idx + 1]] < k) idx ++, del[B[a[idx]]] = true;
			if(idx != old_idx) {
				for(int j = 1 ; j <= bn ; j ++) {
					if(del[j]) {
						int bj = br[j], lj = bl[j];
						for(int c = bj ; c >= lj ; c --) {
							if(R[c] >= k) nxt[c] = c;
							else nxt[c] = (c == bj ? n + 1 : nxt[c + 1]);
						}
						del[j] = false;
					}
				}
				out[bn + 1] = n + 1;
				for(int c = bn ; c >= 1 ; c --) {
					int blc = bl[c];
					if(nxt[blc] != n + 1) out[c] = nxt[blc];
					else out[c] = out[c + 1];
				}
			}
			int pos = D(l + k);
			int res = 0;
			while(I(pos, k) <= r) res ++, pos = D(I(pos, k) + k);
			ans[id] = res;
		}
		return;
	}
};

void TEST() {
	cin>>n>>q;
	mana();
	C = max(0u, (int)sqrtl(n) - 350), K = sqrtl(n);
	for(int i = 1 ; i <= q ; i ++) {
		int l, r, k;
		cin>>l>>r>>k;
		if(k <= C) P1::add(l * 2, r * 2 + 2, k, i);
		else P2::add(l * 2, r * 2 + 2, k, i);
	}
	P1::calc();
	P2::calc();
	for(int i = 1 ; i <= q ; i ++) cout<<ans[i]<<endl;
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
