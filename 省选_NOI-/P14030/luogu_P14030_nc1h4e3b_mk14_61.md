有点降维打击那味了。

## 思路
引入一个叫做相对排名数组的东西，其定义为将数从左往右插入排列，第 $i$ 个数插入是有 $b_i$ 个数比他大。

显然 $\sum b_i$ 为序列的逆序对个数，$\sum a_ib_i$ 就是我们最大化的东西。

容易发现 $a_i > 0$ 时我们想有 $b_i=i-1$，否则 $b_i=0$，但是这个在 $a_i\le 0$ 的后缀是不合法的，所以考虑拎出这段后缀求出其的后缀 $\max$，在每个后缀 $\max$ 上贪心使得连通即可，具体的有 $b_i= i - lst + 1$，其中 $lst$ 为上一个后缀 $\max$。

正确性易证，排名数组还原使用线段树，可以用链表做到 $O(n)$ 但没必要。
## 代码
```cpp
#include <bits/stdc++.h>
#define ls (u * 2)
#define rs (u * 2 + 1)
#define mid (l + r >> 1)
#define ll long long
using namespace std;
const int N = 2e5 + 7, INF = 2e9;
int n, a[N], p[N], w, id[N], Ans[N];
ll ans;
struct Segtree {
	int tr[N << 2];
	void build(int u, int l, int r) {
		tr[u] = r - l + 1;
		if (l == r) return;
		build(ls, l, mid), build(rs, mid + 1, r);
	}
	void sub(int u, int l, int r, int w) {
		tr[u] --;
		if (l == r) return;
		if (w <= mid)
			sub(ls, l, mid, w);
		else
			sub(rs, mid + 1, r, w);
	}
	int query(int u, int l, int r, int k) {
		if (l == r)
			return l;
		if (k <= tr[rs])
			return query(rs, mid + 1, r, k);
		else
			return query(ls, l, mid, k - tr[rs]);
	}
}tr;
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
    int T;
    cin >> T;
    while (T --) {
        ans = 0;
        cin >> n, w = n;
        for (int i = 1; i <= n + 1; i ++)
            id[i] = p[i] = 0;
        for (int i = 1; i <= n; i ++)
            cin >> a[i];
        while (w && a[w] <= 0)
            w --;
        for (int i = 1; i <= w; i ++)
            if (a[i] > 0)
                ans += 1ll * a[i] * (i - 1), p[i] = i - 1;
        a[0] = -INF;
        for (int i = n; i >= w + 1; i --)
            id[i] = (a[id[i + 1]] < a[i] ? i : id[i + 1]);
        int u = w;
        while (u != n) {
            int to = id[u + 1];
            p[to] = (to - u - (u == 0));
            ans += 1ll * a[to] * p[to];
            u = to;
        }
        cout << ans << '\n';
        tr.build(1, 1, n);
        for (int i = n; i >= 1; i --) {
            Ans[i] = tr.query(1, 1, n, p[i] + 1);
            tr.sub(1, 1, n, Ans[i]);
        }
        for (int i = 1; i <= n; i ++)
            cout << Ans[i] << ' ';
        cout << '\n';
    }
	return 0;
}

```
