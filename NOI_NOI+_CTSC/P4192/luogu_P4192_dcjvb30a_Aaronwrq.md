做法来源： [P4118 [Ynoi2018] 末日时在做什么？有没有空？可以来拯救吗？](https://www.luogu.com.cn/problem/P4118)

本题存在时间复杂度 $O(n\sqrt{n})$ 的解法。

下面假设 $n$ 与 $m$ 同阶。

思路和 $O(n\sqrt n\log n)$ 的做法相同：先分块，然后对每块维护凸包，询问时在凸包上二分。
发现对于 $k$ 单调递增的询问，其在凸包上的决策点单调不降。如果所有询问的 $k$ 单调递增，我们就可以用一个指针从左往右扫描凸包，去掉二分的 $\log$。

发现一个修改和询问可以拆到每一块上分别完成，于是可以先枚举块，然后一次性处理涉及到这个块的所有操作。

考虑所有可能的操作：

整块修改：对块维护整块 $k$ 与 $b$ 的偏移量，整块修改直接在偏移量上加。

散块查询：直接暴力扫描区间。

整块查询：用数组或 vector 存一下现在尚未处理的整块查询。每次查询时，把询问编号、询问时整块 $k$ 与 $b$ 的偏移量的信息记录进去。

计算存下来的整块查询的答案：把查询按照 $k$ 排序，然后用指针在凸包上扫，求出答案。

散块修改：先暴力修改区间，再重构块的凸包。

我们发现一个问题：散块查询时，凸包会直接重构，凸包重构前后的询问必须分开来处理。

于是在散块修改时，我们必须把存下来的询问处理掉，才能做修改和重构。

分析一下时间复杂度。如果没有散块修改，对 $O(\sqrt n)$ 个块维护 $O(n)$ 次整块查询的总复杂度是 $O(n\sqrt n)$ 。

散块修改的影响可以看成把指针推回起点，一个块凸包的大小是 $O(\sqrt n)$ 的，推一次最多需要  $O(\sqrt n)$ 的时间。由于散块修改只有 $O(n)$ 次，总复杂度是 $O(n\sqrt n)$ 。

还有一个问题。我们要对 $O(n\sqrt n)$ 个数排序。可以用基数排序做到线性。

关于排序的实现方式：

先预处理出顺序。把一个块的所有整块查询拉出来，做基数排序，然后按散块修改的位置分段，再塞回去。

然后正常做，就能直接知道排序后的询问了。

代码比较难写。常数很大，本题需要跑 4.49 秒，不如绝大多数 $O(n\sqrt n\log n)$ 的写法。

如果哪里挂了，请告诉我。

```cpp
#include <bits/stdc++.h>
#define MAXN 100010
#define MAXB 350
#define RADB 2048
using namespace std;

int n, m, B, Btot, Qtot;
long long a[MAXN], ans[MAXN];
int lpos[MAXB], rpos[MAXB], bid[MAXN];

int top;
int idt[MAXN];
long long kt[MAXN], bt[MAXN];
long long val[MAXN], tmp[MAXN];
long long nowb, nowk;
int spos[MAXN], whi[MAXN], Dtot, las;

int cnt[RADB];

struct Operation{bool op; int l, r; long long val;};
vector<Operation> inq;
struct Point{long long x, y;} h[MAXN];
int Ptot;

Point operator-(Point a, Point b) {a.x -= b.x, a.y -= b.y; return a;}

long long Cprod(Point a, Point b) {return a.x * b.y - a.y * b.x;}

void Construct(const int p) {
	Ptot = 0;
	for (int i = lpos[p]; i <= rpos[p]; ++i) {
		a[i] += nowk * i + nowb;
		while (Ptot > 1 && Cprod(h[Ptot] - h[Ptot - 1], Point{i, a[i]} - h[Ptot]) >= 0) --Ptot;
		h[++Ptot] = Point{i, a[i]};
	}
	nowk = nowb = 0;
	return;
}

void radix_sort() {
	int lim = (1 << 11) - 1;
	memset(cnt, 0, sizeof(cnt));
	for (int i = 1; i <= top; ++i) ++cnt[(val[i] & lim) + 1];
	for (int i = 1; i < 2048; ++i) cnt[i] += cnt[i - 1];
	for (int i = 1; i <= top; ++i) tmp[++cnt[val[i] & lim]] = val[i] >> 11;
	for (int i = 1; i <= top; ++i) val[i] = tmp[i];
	memset(cnt, 0, sizeof(cnt));
	for (int i = 1; i <= top; ++i) ++cnt[(val[i] & lim) + 1];
	for (int i = 1; i < 2048; ++i) cnt[i] += cnt[i - 1];
	for (int i = 1; i <= top; ++i) tmp[++cnt[val[i] & lim]] = val[i] >> 11;
	for (int i = 1; i <= top; ++i) val[i] = tmp[i];
	memset(cnt, 0, sizeof(cnt));
	for (int i = 1; i <= top; ++i) ++cnt[(val[i] & lim) + 1];
	for (int i = 1; i < 2048; ++i) cnt[i] += cnt[i - 1];
	for (int i = 1; i <= top; ++i) tmp[++cnt[val[i] & lim]] = val[i] >> 11;
	for (int i = 1; i <= top; ++i) val[i] = tmp[i];
	return;
}

long long Getval(int p, long long k) {return h[p].x * k + h[p].y;}

void Solve(const int l, const int r) {
	int nowp = 1;
	long long nowval, lasval;
	// if (l <= r) {
	// 	cout << Ptot << "\n";
	// 	for (int i = 1; i <= Ptot; ++i) cout << h[i].x << " " << h[i].y << "\n";
	// }
	for (int i = tmp[l], j = l; j <= r; ++j, i = tmp[j]) {
		lasval = Getval(nowp, kt[i]);
		while (nowp < Ptot) {
			nowval = Getval(nowp + 1, kt[i]);
			if (nowval <= lasval) break;
			++nowp, lasval = nowval;
		}
		ans[idt[i]] = max(ans[idt[i]], lasval + bt[i]);
	}
	// for (int i = l; i <= r; ++i) for (int j = 1; j <= Ptot; ++j) ans[idt[i]] = max(ans[idt[i]], Getval(j, kt[i]) + bt[i]);
	return;
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	B = 1.5 * sqrt(n);
	for (int l = 1, r = B; l <= n; l += B, r += B) ++Btot, lpos[Btot] = l, rpos[Btot] = r;
	rpos[Btot] = n;
	for (int i = 1; i <= Btot; ++i) for (int j = lpos[i]; j <= rpos[i]; ++j) bid[j] = i;
	for (int i = 1; i <= n; ++i) cin >> a[i], a[i] += a[i - 1];
	cin >> m;
	for (int i = 1; i <= m; ++i) {
		bool op; cin >> op;
		int l, r; cin >> l >> r;
		long long val = 0;
		if (op) inq.push_back(Operation{op, l, r, ++Qtot}), ans[Qtot] = -0x3f3f3f3f3f3f3f3fll;
		else cin >> val, inq.push_back(Operation{op, l, r, val});
	}
	for (int i = 1; i <= Btot; ++i) {
		nowk = nowb = 0;
		top = 0, Dtot = 0;
		spos[0] = 0;
		for (Operation oper : inq) {
			int l = oper.l, r = oper.r;
			int lb = bid[l], rb = bid[r];
			if (oper.op) {if (lb < i && rb > i) ++top, val[top] = nowk + (1ll << 32) + (1ll << 35) * top;}
			else {
				long long val = oper.val;
				if ((lb == i || rb == i) && spos[Dtot] < top) spos[++Dtot] = top;
				else if (lb < i && rb > i) nowk += val;
			}
		}
		radix_sort();
		if (spos[Dtot] < top) spos[++Dtot] = top;
		for (int i = 1; i <= Dtot; ++i) for (int j = spos[i - 1] + 1; j <= spos[i]; ++j) whi[j] = i;
		for (int i = 1; i <= top; ++i) {
			long long nowid = val[i] >> 2;
			tmp[++spos[whi[nowid] - 1]] = nowid;
		}
		top = 0, las = 0;
		nowk = nowb = 0;
		Construct(i);
		for (Operation oper : inq) {
			int l = oper.l, r = oper.r;
			int lb = bid[l], rb = bid[r];
			if (oper.op) {
				int id = oper.val;
				if (lb == i || rb == i) for (int j = max(l, lpos[i]); j <= min(r, rpos[i]); ++j) ans[id] = max(ans[id], a[j] + nowk * j + nowb);
				else if (lb < i && rb > i) ++top, idt[top] = id, kt[top] = nowk, bt[top] = nowb;
			}
			else {
				long long val = oper.val;
				if (lb == i || rb == i) {
					if (las < top) Solve(las + 1, top), las = top;
					for (int j = max(l, lpos[i]); j <= min(r, rpos[i]); ++j) a[j] += (j - l + 1) * val;
					for (int j = r + 1; j <= rpos[i]; ++j) a[j] += (r - l + 1) * val;
					Construct(i);
				}
				else if (lb < i && rb > i) nowk += val, nowb += (1 - l) * val;
				else if (rb < i) nowb += (r - l + 1) * val;
			}
		}
		if (las < top) Solve(las + 1, top);
	}
	for (int i = 1; i <= Qtot; ++i) cout << ans[i] << "\n";
	return 0;
}
```
