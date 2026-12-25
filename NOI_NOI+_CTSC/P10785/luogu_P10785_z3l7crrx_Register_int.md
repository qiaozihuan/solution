场外选手口胡。

首先有说句废话：一个区间 $[l,r]$ 是好的，当且仅当对于 $a_{[l,r]}$ 中的每一个元素 $x$，都存在 $b_{[l,r]}$ 中的另一个元素 $y$ 与其匹配，使得 $x,y$ 出现的位置相同。

不妨对于每一个左端点 $l$，求出最大的合法的右端点 $r$。可以尺取，用 sum hash 记录每个数在当前区间内的位置集合，再记录每一种位置集合在 $a$ 中出现的数量减去在 $b$ 中出现的数量。在差全为 $0$ 判断有解，否则判断无解即可。这部分复杂度是 $O(n+m)$，预处理后就能 $O(1)$ 回答每个询问，复杂度 $O(n+m+q)$。

# 不知死活的代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;
typedef unsigned long long ull;

const int MAXN = 6e5 + 10;

mt19937_64 eng(time(0));

int n, m, q, ans; unordered_map<ull, int> cnt;

ull w[MAXN], ha[MAXN], hb[MAXN]; int a[MAXN][3], b[MAXN][3], p[MAXN];

inline void add(ull x) { cnt[x]++ && --ans, cnt[x] && ++ans; }
inline void del(ull x) { cnt[x]-- && --ans, cnt[x] && ++ans; }

inline 
void upd(int i, int t) {
	del(ha[a[i][0]]), del(ha[a[i][1]]), del(ha[a[i][2]]);
	if (t == 1) ha[a[i][0]] += w[i], ha[a[i][1]] += w[i], ha[a[i][2]] += w[i];
	else ha[a[i][0]] -= w[i], ha[a[i][1]] -= w[i], ha[a[i][2]] -= w[i];
	add(ha[a[i][0]]), add(ha[a[i][1]]), add(ha[a[i][2]]);
	
	add(hb[b[i][0]]), add(hb[b[i][1]]), add(hb[b[i][2]]);
	if (t == 1) hb[b[i][0]] += w[i], hb[b[i][1]] += w[i], hb[b[i][2]] += w[i];
	else hb[b[i][0]] -= w[i], hb[b[i][1]] -= w[i], hb[b[i][2]] -= w[i];
	del(hb[b[i][0]]), del(hb[b[i][1]]), del(hb[b[i][2]]);
}

int main() {
	scanf("%d%d%d", &n, &m, &q);
	for (int i = 1; i <= n; i++) scanf("%d%d%d", &a[i][0], &a[i][1], &a[i][2]);
	for (int i = 1; i <= n; i++) scanf("%d%d%d", &b[i][0], &b[i][1], &b[i][2]);
	for (int i = 1; i <= n; i++) w[i] = eng();
	for (int i = 1, j = 0; i <= n; i++) { for (; j <= n && !ans; upd(++j, 1)); p[i] = j, upd(i, -1); }
	for (int l, r; q--;) scanf("%d%d", &l, &r), puts(p[l] > r ? "Yes" : "No");
}
```
