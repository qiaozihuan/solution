设 $g(x)$ 表示 $x$ 的质因子个数，对于两个数 $x$ 和 $y$，$d(x,y)=g(x)+g(y)-2g(\gcd(x,y))=\min_{k|x,k|y}(g(x)+g(y)-2g(k))$。

于是我们枚举 $x,k$，设 $f(k)$ 表示质因数个数最小的满足为 $k$ 的倍数的在序列 $a$ 中的数，则更新答案 $dis(x,f(k))$。

枚举 $x,k$ 的复杂度为 $O(n\sqrt{m})$，由于 $f(k)$ 可能等于 $x$，所以从前往后扫一遍，再从后往前扫一遍。

## code

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 100010, M = 1000010;
int d[M], vis[M], prime[M], tot;
int ans[N], pos[N], a[N], Mn[M], id[M];

void init() {
	d[1] = 0;
	for (int i = 2; i < M; i ++ ) {
		if (!vis[i]) {
			prime[++ tot] = i;
			d[i] = 1;
		}
		for (int j = 1; prime[j] * i < M; j ++ ) {
			d[i * prime[j]] = d[i] + 1;
			vis[i * prime[j]] = true;
			if (i % prime[j] == 0) break;
		}
	}
}

void update(int x, int y, int val) {
	if (ans[x] > val) {
		ans[x] = val, pos[x] = y;
	} else if (ans[x] == val) {
		pos[x] = min(pos[x], y);
	}
}

int main() {
	memset(ans, 0x3f, sizeof ans);
	init();
	int n;
	scanf("%d", &n);
	for (int i = 1; i <= n; i ++ )
		scanf("%d", &a[i]);
	memset(Mn, 0x3f, sizeof Mn);
	for (int i = 1; i <= n; i ++ ) {
		for (int j = 1; j * j <= a[i]; j ++ ) {
			if (a[i] % j == 0) {
				update(i, id[j], d[a[i]] - 2 * d[j] + Mn[j]);
				update(i, id[a[i] / j], d[a[i]] - 2 * d[a[i] / j] + Mn[a[i] / j]);
			}
		}
		for (int j = 1; j * j <= a[i]; j ++ ) {
			if (a[i] % j == 0) {
				if (d[a[i]] < Mn[j]) {
					Mn[j] = d[a[i]], id[j] = i;
				}
				if (d[a[i]] < Mn[a[i] / j]) {
					Mn[a[i] / j] = d[a[i]], id[a[i] / j] = i;
				}
			}
		}
	}
	memset(Mn, 0x3f, sizeof Mn);
	for (int i = n; i >= 1; i -- ) {
		for (int j = 1; j * j <= a[i]; j ++ ) {
			if (a[i] % j == 0) {
				update(i, id[j], d[a[i]] - 2 * d[j] + Mn[j]);
				update(i, id[a[i] / j], d[a[i]] - 2 * d[a[i] / j] + Mn[a[i] / j]);
			}
		}
		for (int j = 1; j * j <= a[i]; j ++ ) {
			if (a[i] % j == 0) {
				if (d[a[i]] < Mn[j]) {
					Mn[j] = d[a[i]], id[j] = i;
				} else if (d[a[i]] == Mn[j]) {
					id[j] = i;
				}
				if (d[a[i]] < Mn[a[i] / j]) {
					Mn[a[i] / j] = d[a[i]], id[a[i] / j] = i;
				} else if (d[a[i]] == Mn[a[i] / j]) {
					id[a[i] / j] = i;
				}
			}
		}		
	}
	for (int i = 1; i <= n; i ++ ) printf("%d\n", pos[i]);
	return 0;
}
```
