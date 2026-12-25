怎么题解都是人类智慧做法，发一个正常的。

答案是不同的，看为 $3$ 个条件，容斥一下，变为求两个相同的与三个相同的个数。

这东西不太好求，于是用二分求有没有比 $mid$ 大的解，可以 $O(n)$ 求取，时间 $O(n\log n)$。

模拟赛偷懒用 ump 被肘击了，可以换手写的。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace xmx {
#define int long long
	const int N = 1e6 + 5;
	const int mod = 2097152;
	int n;
	char c[N];
	int clc[N][4], key[mod];
	int cnt[3][N * 2], cnt3[mod];
	bool vis[mod];
	inline int calc(int ax, int by, int cz) {
		return ax * N * N + by * N + cz;
	}
	inline int getid(int x) {
		unsigned long long ax;
		ax += 0x9e3779b97f4a7c15ULL;
		ax = (ax ^ (ax >> 30)) * 0xbf58476d1ce4e5b9ULL;
		ax = (ax ^ (ax >> 27)) * 0x94d049bb133111ebULL;
		ax ^= ax >> 31;
		int tp = ax & (mod - 1);
		while (vis[tp] && key[tp] != x)tp = (tp + 1) & (mod - 1);
		vis[tp] = 1, key[tp] = x;
		return tp;
	}
	inline int check(int mid) {
		memset(cnt, 0, sizeof cnt);
		memset(cnt3, 0, sizeof cnt3);
		int res = 0;
		for (int i = 1; i <= n; i++) {
			if (i >= mid) {
				cnt[0][clc[i - mid][0] + n]++, cnt[1][clc[i - mid][1] + n]++;
				cnt[2][clc[i - mid][2] + n]++, cnt3[clc[i - mid][3]]++;
			}
			res += cnt[0][clc[i][0] + n], res += cnt[1][clc[i][1] + n];
			res += cnt[2][clc[i][2] + n], res -= cnt3[clc[i][3]] * 2;
		}
		int al = (n - mid + 2) * (n - mid + 1) / 2;
		return res < al;
	}
	signed main() {
		cin >> n;
		for (int i = 1; i <= n; i++)cin >> c[i];
		int sua = 0, sub = 0, suc = 0;
		clc[0][3] = getid(0);
		for (int i = 1; i <= n; i++) {
			if (c[i] == 'B')sua++;
			if (c[i] == 'S')sub++;
			if (c[i] == 'C')suc++;
			clc[i][0] = sua - sub, clc[i][1] = sub - suc, clc[i][2] = suc - sua;
			clc[i][3] = getid(calc(sua - sub, sub - suc, suc - sua));
		}
		int lef = 1, rig = n, ans = -1;
		while (lef <= rig) {
			int mid = (lef + rig) >> 1;
			if (check(mid))lef = mid + 1, ans = mid;
			else rig = mid - 1;
		}
		if (ans == -1)cout << "NIE" << "\n";
		else cout << ans << "\n";
		return 0;
	}
#undef int
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr), cout.tie(nullptr);
	xmx::main();
	return 0;
}
```
:::
