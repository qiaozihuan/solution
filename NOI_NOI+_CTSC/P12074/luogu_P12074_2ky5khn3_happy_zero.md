前情提要：某非洛谷公开赛出了这题或许是弱化版，然后同学直接发现就是这题，

为什么单 $\log$ 的题解全是 slope trick 啊？？？

直接快进到等价于给每个 $x_i$ 赋一个 $+1,-1$ 的权值，要求后缀和在 $[0,n]$ 之间，为什么可以看其他题解。翻转一下，就变成前缀和在 $[0,n]$ 之间。

最优情况下，肯定是正的 $x$ 全部为 $1$，负的全部为 $-1$，但这样前缀和 $s$ 可能不满足条件。

直接大力贪心。若 $s<0$ 要将一个 $-1$ 改成 $1$，在改完仍合法的前提下选尽可能小的。也就是，找到前面第一个前缀和大于等于 $n-1$ 的位置 $pos$，在 $(pos,i]$ 中选一个权值最小的 $-1$ 改成 $1$。

$s>n$ 同理。这个直接上线段树维护即可，$pos$ 可以线段树二分找到。复杂度单 $\log$。


:::info[附加任务：不妨根据以下代码推断出公开赛的题面。]

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define fi first
#define se second
#define ls(k) (k << 1)
#define rs(k) (k << 1 | 1) 
using namespace std;
const int N = 4e5 + 5;
const int INF = 2e9; 
char a[N];
int H, c[N]; 
pii wl[N << 2], wr[N << 2];
int mn[N << 2], mx[N << 2], tg[N << 2];
inline void pushup(int k) {
	mn[k] = min(mn[ls(k)], mn[rs(k)]);
	mx[k] = max(mx[ls(k)], mx[rs(k)]); 
	wl[k] = min(wl[ls(k)], wl[rs(k)]);
	wr[k] = min(wr[ls(k)], wr[rs(k)]); 
}
void build(int k, int l, int r) {
	if (l == r) {
		mn[k] = INF, mx[k] = -INF;
		if (a[l] == '(') 
			wl[k] = {c[l], l}, wr[k] = {INF, l};
		else wr[k] = {c[l], l}, wl[k] = {INF, l}; 
		return; 
	}
	int m = l + r >> 1;
	build(ls(k), l, m), build(rs(k), m + 1, r);
	pushup(k);
}
inline void f(int k, int v) { mn[k] += v, mx[k] += v, tg[k] += v;  }
inline void pushdown(int k) {
	f(ls(k), tg[k]), f(rs(k), tg[k]), tg[k] = 0; 
}
void modify(int k, int l, int r, int x, int v, int op) {
	if (l == r) {
		if (op == 1) mn[k] = mx[k] = v;
		else if (op == 2) wl[k] = {v, l}, wr[k] = {INF, l};
		else wr[k] = {v, l}, wl[k] = {INF, l};
		return; 
	}
	int m = l + r >> 1; pushdown(k); 
	if (x <= m) modify(ls(k), l, m, x, v, op);
	else modify(rs(k), m + 1, r, x, v, op);
	pushup(k);
}
void updata(int k, int l, int r, int L, int R, int v) {
	if (L <= l && r <= R) return f(k, v);
	int m = l + r >> 1; pushdown(k);
	if (L <= m) updata(ls(k), l, m, L, R, v);
	if (R > m) updata(rs(k), m + 1, r, L, R, v);
	pushup(k); 
}
int get1(int k, int l, int r) {
	if (l == r) return mn[k] > 1 ? l : l + 1; 
	int m = l + r >> 1; pushdown(k); 
	if (mn[rs(k)] > 1) return get1(ls(k), l, m);
	else return get1(rs(k), m + 1, r);
}
int get2(int k, int l, int r) {
	if (l == r) return mx[k] < H - 1 ? l : l + 1;  
	int m = l + r >> 1; pushdown(k);
	if (mx[rs(k)] < H - 1) return get2(ls(k), l, m); 
	else return get2(rs(k), m + 1, r);
}
pii query(int k, int l, int r, int L, int R, int op) {
	if (L <= l && r <= R) return op ? wr[k] : wl[k]; 
	int m = l + r >> 1; pii res = {INF, 0}; pushdown(k);
	if (L <= m) res = query(ls(k), l, m, L, R, op);
	if (R > m) res = min(res, query(rs(k), m + 1, r, L, R, op));
	return res;  
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0); 
    int T; cin >> T;
    while (T--) {
        int n, ans = 0; cin >> H >> n; 
        for (int i = n; i; i--) cin >> c[i];
        for (int i = 1; i <= n; i++) {
            if (c[i] >= 0) a[i] = '(';
            else a[i] = ')', c[i] = -c[i]; 
            ans += c[i], c[i] *= 2; 
        }
        build(1, 1, n); int s = 0; 
        for (int i = 1; i <= n; i++) {
        	s += a[i] == '(' ? 1 : -1;
        	modify(1, 1, n, i, s, 1);
        	if (s < 0) {
        		int pos = get2(1, 1, n);  
        		pii w = query(1, 1, n, pos, i, 1); ans -= w.fi;
        		modify(1, 1, n, w.se, c[w.se], 2);
        		updata(1, 1, n, w.se, i, 2), s += 2; 
    		} else if (s > H) {
    			int pos = get1(1, 1, n);
    			pii w = query(1, 1, n, pos, i, 0); ans -= w.fi; 
    			modify(1, 1, n, w.se, c[w.se], 3);
    			updata(1, 1, n, w.se, i, -2), s -= 2; 
    		}
    	}
    	cout << ans << '\n'; 
    }
    return 0; 
}
```

:::

---

:::info[题外话]

根本没有这样的题解。

:::
