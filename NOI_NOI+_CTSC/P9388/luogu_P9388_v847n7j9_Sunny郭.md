注意到操作可以转换为：每次询问向当前数列前面插入一个数，设当前位置到原序列位置 $i$ 的前 $i$ 大的和为 $sum_i$，那么答案即为 $sum_r - sum_{l-1}$，维护前 k 大的状物可以直接上主席树，代码不长
```cpp
#include<bits/stdc++.h>
#define mid (l + r >> 1)
using namespace std;
using ll = long long;
const int N = 1e6 + 7;
int i, j, n, m, k;
int x, l, r;
int P, rt[N];

struct pq {
	ll s; int lc, rc, t;
	#define s(p) d[p].s
	#define t(p) d[p].t
	#define lc(p) d[p].lc
	#define rc(p) d[p].rc 
} d[N<<5];

void add(int& p, int pp, int x, int l=1, int r=n) {
	p = ++P; d[p] = d[pp];
	s(p) += x, t(p)++;
	if(l == r) return;
	x <= mid ? add(lc(p), lc(pp), x, l, mid) : add(rc(p), rc(pp), x, mid+1, r);
}

ll ask(int p, int pp, int x, int l=1, int r=n) {
	if(l == r) return 1ll * x * l;
	return t(rc(p)) - t(rc(pp)) >= x ? ask(rc(p), rc(pp), x, mid+1, r) : ask(lc(p), lc(pp), x - t(rc(p)) + t(rc(pp)), l, mid) + s(rc(p)) - s(rc(pp));
}

signed main() {
	scanf("%d %d", &n, &m);
	for(i=1; i<=n; i++) scanf("%d", &rt[i]);
	for(i=n; i; i--) add(rt[i+m], rt[i+1+m], rt[i]);
	for(i=m; i; i--) {
		scanf("%d %d %d", &x, &l, &r);
		add(rt[i], rt[i+1], x);
		printf("%lld\n", ask(rt[i], rt[m+r+1], r) - ask(rt[i], rt[m+l], l-1));
	}
	return 0;
}

```
