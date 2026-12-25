考虑一次操作会改变什么。


发现就是取出所有的不同位置上满足该位置是前缀最小值的所有数，集体后移一位，最后一个也就是全局最小值扔掉，再在开头的空位加上 $x$，取出的所有数要满足严格小于 $x$。


如果暴力维护，无论是权值线段树还是主席树都很乏力。因为很难做到一次性右移这样的困难操作。这里就需要惊人的注意力了。观察发现，对于一段前缀 $[1, p]$，它在每次修改里的变化是跟后面的其他数无关的，而且也满足我们上面说的变化的形式化操作。


这启发我们把区间和变成 $2$ 次前缀和的差，单独处理每个前缀。我们进一步弱化一下操作，由于已经拆成了前缀，我们只需要知道前缀的全局和即可。至于每个位置的数是什么，已经不重要了！这是很重要的转化，这意味着我们可以把前缀看成一个包含 $p$ 个数的集合，每次操作相当于把 $x$ 加到集合里，然后把集合中的最小数扔掉。


这样已经很优秀了，我们对于原数组的元素，使用主席树维护，而后来加进来的 $x$ 对于所有的前缀都是相同的，我们直接使用一个权值线段树维护，每次操作后，我们如果要求 $[1, p]$ 的和，我们就可以同时在两棵树上二分出前 $p$ 大，相当于把后面的元素都扔掉了。


::::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
int n, m;
const int N = 5e5 + 10;
int a[N];
int root[N];
struct perseg {
	struct node {
		int ls, rs, v, cnt;
	} tr[N * 20];
	void pushup(int u) {
		tr[u].v = tr[tr[u].ls].v + tr[tr[u].rs].v;
		tr[u].cnt = tr[tr[u].ls].cnt + tr[tr[u].rs].cnt;
	}
	int cnt = 0;
	void modify(int las, int &u, int l, int r, int pos, int v) {
		u = ++ cnt;
		tr[u] = tr[las];
		if(l == r) {
			tr[u].cnt ++;
			tr[u].v += v;
			return ;
		}
		int mid = l + r >> 1;
		if(pos <= mid) modify(tr[las].ls, tr[u].ls, l, mid, pos, v);
		else modify(tr[las].rs, tr[u].rs, mid + 1, r, pos, v);
		pushup(u);
	}
} t;
struct seg {
	int tr[N << 2], cnt[N << 2];
	void pushup(int u) {
		tr[u] = tr[(u << 1)] + tr[(u << 1 | 1)];
		cnt[u] = cnt[(u << 1)] + cnt[(u << 1 | 1)];
	}
	void modify(int u, int l, int r, int pos, int v) {
		if(l == r) {
			tr[u] += v;
			cnt[u] ++;
			return ;
		}
		int mid = l + r >> 1;
		if(pos <= mid) modify((u << 1), l, mid, pos, v);
		else modify((u << 1 | 1), mid + 1, r, pos, v);
		pushup(u);
	}
	int query(int u1, int u, int l, int r, int k) {
		if(l == r) return k * l;
		int mid = l + r >> 1;
		if(cnt[(u << 1 | 1)] + t.tr[t.tr[u1].rs].cnt >= k) return query(t.tr[u1].rs, (u << 1 | 1), mid + 1, r, k);
		return t.tr[t.tr[u1].rs].v + tr[(u << 1 | 1)] + query(t.tr[u1].ls, (u << 1), l, mid, k - (cnt[(u << 1 | 1)] + t.tr[t.tr[u1].rs].cnt));	
	}
} t2;
int solve(int pos) {
	if(!pos) return 0;
	int v = t2.query(root[pos], 1, 1, n, pos);
	return v;
}
signed main(void) {
    ios :: sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= n; i ++) {
    	cin >> a[i];
    	t.modify(root[i - 1], root[i], 1, n, a[i], a[i]);
    }
    for (int i = 1; i <= m; i ++) {
    	int x, l, r;
    	cin >> x;
    	t2.modify(1, 1, n, x, x);
    	cin >> l >> r;
    	cout << solve(r) - solve(l - 1) << endl;
    }
    return 0;
}
```
::::
