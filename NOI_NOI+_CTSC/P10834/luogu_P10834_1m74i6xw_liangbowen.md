题解在干什么？？

为了方便，可将答案容斥为 $|S\cap T|=\frac{|S|+|T|-|ST|}2$，这样就只用算每个图形的黑色面积。

为了方便，只维护左上角 $\frac14$ 格子的答案，最后乘以 $4$ 即可。

那好，考虑线段树直接维护答案。将贡献拆在每个 $i^2$ 上考虑，$i^2$ 会有贡献当且仅当 $>i$ 的位置反色次数（即覆盖的正方形个数）是奇数。这个是后缀形式，线段树合并直接维护即可。不需要任何 tag，因为修改是单点修改。复杂度 $O(n\log n)$。

```cpp
#include <iostream>
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#define mems(x, v) memset(x, v, sizeof x)
#define mcpy(x, y) memcpy(x, y, sizeof x)
using namespace std;
typedef pair <int, int> pii;
typedef long long ll;
typedef unsigned long long ull;
typedef long double wisdom;

const int N = 6e5 + 5;
namespace SGT {
	int ls[N << 5], rs[N << 5], idx; bool sta[N << 5]; ll ans[N << 5];
	inline void up(int pos) {sta[pos] = sta[ls[pos]] ^ sta[rs[pos]], ans[pos] = ans[ls[pos]] * (sta[rs[pos]] ? -1 : 1) + ans[rs[pos]];}
	void upd(int l, int r, int &pos, int id) {
		if (!pos) pos = ++idx; if (l == r) {sta[pos] = 1, ans[pos] = 1ll * id * id; return;}
		int mid = (l + r) >> 1; id <= mid ? upd(l, mid, ls[pos], id) : upd(mid + 1, r, rs[pos], id); up(pos);
	}
	int merge(int l, int r, int X, int Y) {
		if (!X || !Y) return X + Y; if (l == r) {sta[X] ^= sta[Y]; ans[X] = sta[X] ? 1ll * l * l : 0; return X;}
		int mid = (l + r) >> 1; ls[X] = merge(l, mid, ls[X], ls[Y]), rs[X] = merge(mid + 1, r, rs[X], rs[Y]); up(X); return X;
	}
}
int rt[N << 1];
int main() {
	int n; scanf("%d", &n);
	for (int i = 1, x; i <= n; i++) scanf("%d", &x), SGT::upd(1, 5e5, rt[i], x / 2);
	for (int i = n + 1; i < 2 * n; i++) {
		int x, y; scanf("%d%d", &x, &y);
		ll S = SGT::ans[rt[x]], T = SGT::ans[rt[y]];
		rt[i] = SGT::merge(1, 5e5, rt[x], rt[y]); ll ST = SGT::ans[rt[i]];
		printf("%lld\n", 2 * (S + T - ST));
	}
	return 0;
}
```

冷静思考一下，其他题解做个差分就是这个做法了，好写很多啊，咋没人会呢......
