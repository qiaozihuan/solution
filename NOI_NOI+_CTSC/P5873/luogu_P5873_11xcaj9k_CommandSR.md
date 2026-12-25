## 基本思路

给定一个矩形，求有多少个在之前的点包含在矩形内是 CDQ 典题，以时间戳作为第一维，横坐标作为第二维，纵坐标作为第三维跑三维偏序即可。

对于一个矩形的四个端点 $(x1-1, y1-1)$，$(x1-1, y2)$，$(x2, y1-1)$，$(x2, y2)$ 贡献分别记为 $1$，$-1$，$-1$，$1$ 即可。

给定一个点，求有多少矩形把它包含解法差不多，仍然以时间戳作为第一维，横坐标作为第二维，纵坐标作为第三维跑三维偏序。

一个矩形的四个端点 $(x1, y1)$，$(x1, y2+1)$，$(x2+1, y1)$，$(x2+1, y2+1)$ 在第三维查询用的**树状数组**上增加的值分别记为 $1$，$-1$，$-1$，$1$ 即可。

跑两遍 CDQ。

## AC Code

```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for (int i = a; i <= b; ++i)
#define _F(i, a, b) for (int i = a; i >= b; --i)
#define ll long long
using namespace std;
inline ll rd() {
	ll p = 0, f = 1; char ch = getchar();
	while (ch>'9' || ch<'0') {
		if (ch == '-') f = -1;
		ch = getchar();
	}
	while (ch>='0' && ch<='9') p = p*10+ch-'0', ch = getchar();
	return p * f;
}
const int N = 4e5 + 5;
ll q, ec, MAXV, disc[N], ans[N];
struct E {
	int x, y, t, op, add;
} e[N], tmp[N], pe[N];
ll c[N];
void Upd(int p, int x) {for (int i = p; i <= MAXV; i += (i & -i)) c[i] += x;}
ll Qry(int p) {ll res = 0; for (int i = p; i; i -= (i & -i)) res += c[i]; return res;}
void CDQ1(int l, int r) {
	if (l == r) return;
	int mid = (l + r) >> 1;
	CDQ1(l, mid), CDQ1(mid + 1, r);
	int i = l, j = mid + 1, ct = 0;
	for (; j <= r; ++j) {
		for (; i <= mid && e[i].x <= e[j].x; ++i) if (e[i].op == 1) Upd(e[i].y, e[i].add);
		if (e[j].op == 2) ans[e[j].t] += Qry(e[j].y) * e[j].add;
	}
	F(tt, l, i-1) if (e[tt].op == 1) Upd(e[tt].y, -e[tt].add);
	
	i = l, j = mid + 1;
	while (i <= mid && j <= r) {
		if (e[i].x <= e[j].x) tmp[++ct] = e[i++];
		else tmp[++ct] = e[j++];
	}
	while (i <= mid) tmp[++ct] = e[i++];
	while (j <= r) tmp[++ct] = e[j++];
	F(tt, l, r) e[tt] = tmp[tt - l + 1];
}
bool cmpt(E u, E v) {
	return u.t < v.t;
}
int main() {
	q = rd();
	F(i, 1, q) {
		int op = rd();
		if (op == 1) {
			int x = rd(), y = rd();
			pe[i] = (E){x, y, 0, 0, op};
			e[++ec] = (E){x, y, i, 1, 1};
			disc[++MAXV] = x, disc[++MAXV] = x;
		} else {
			int x = rd(), y = rd(), xx = rd(), yy = rd();
			pe[i] = (E){x, y, xx, yy, op};
			disc[++MAXV] = x-1, disc[++MAXV] = y-1, disc[++MAXV] = xx, disc[++MAXV] = yy;
			e[++ec] = (E){x-1, y-1, i, 2, 1};
			e[++ec] = (E){x-1, yy, i, 2, -1};
			e[++ec] = (E){xx, y-1, i, 2, -1};
			e[++ec] = (E){xx, yy, i, 2, 1};
		}
	}
	sort(disc + 1, disc + 1 + MAXV);
	MAXV = unique(disc + 1, disc + 1 + MAXV) - disc - 1;
	F(i, 1, ec) {
		e[i].x = lower_bound(disc + 1, disc + 1 + MAXV, e[i].x) - disc;
		e[i].y = lower_bound(disc + 1, disc + 1 + MAXV, e[i].y) - disc;
	}
	CDQ1(1, ec);
	
	MAXV = ec = 0;
	F(i, 1, q) {
		if (pe[i].add == 1) {
			disc[++MAXV] = pe[i].x, disc[++MAXV] = pe[i].y;
			e[++ec] = (E){pe[i].x, pe[i].y, i, 2, 1};
		} else {
			disc[++MAXV] = pe[i].x, disc[++MAXV] = pe[i].y, disc[++MAXV] = pe[i].t+1, disc[++MAXV] = pe[i].op+1;
			e[++ec] = (E){pe[i].x, pe[i].y, i, 1, 1};
			e[++ec] = (E){pe[i].x, pe[i].op+1, i, 1, -1};
			e[++ec] = (E){pe[i].t+1, pe[i].y, i, 1, -1};
			e[++ec] = (E){pe[i].t+1, pe[i].op+1, i, 1, 1};
		}
	}
	sort(disc + 1, disc + 1 + MAXV);
	MAXV = unique(disc + 1, disc + 1 + MAXV) - disc - 1;
	F(i, 1, ec) {
		e[i].x = lower_bound(disc + 1, disc + 1 + MAXV, e[i].x) - disc;
		e[i].y = lower_bound(disc + 1, disc + 1 + MAXV, e[i].y) - disc;
	}
	CDQ1(1, ec);
	
	F(i, 1, q) ans[i] += ans[i-1];
	F(i, 1, q) cout << ans[i] << '\n';
	return 0;
}
```
