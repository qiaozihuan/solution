一个简单的根分做法。

对于出现次数小于 $\sqrt{n}$ 的哪些数直接暴力枚举合法段内最左侧与最右侧的值，进行一些简单计算就可以把时间做到出现次数的平方这个量级，分析一下总时间是  $n\sqrt n$ 的。

出现次数多的直接暴力扫一遍，用树状数组维护做到一个 $n\sqrt n \log n$ 的时间。

总时间不太优美，但我们发现第一类是有极大的空缺，也就是根本跑不满，把块长开大就过了。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace xmx {
#define int long long
	const int N = 5e5+5;
	const int bol = 5000;
	int n, m;
	int a[N];
	vector<int>v[N];
	int sum[N];
	int t[N * 2];
#define lowbit(x) x&-x
	inline void update(int rt, int val) {
		for (; rt <= n * 2; rt += lowbit(rt))t[rt] += val;
	}
	inline int query(int rt, int ans = 0) {
		for (; rt >= 1; rt -= lowbit(rt))ans += t[rt];
		return ans;
	}
	int qc[N];
	signed main() {
		cin >> n;
		for (int i = 1; i <= n; i++)cin >> a[i], qc[i] = a[i];
		sort(qc + 1, qc + n + 1);
		for (int i = 1; i <= n; i++)a[i] = lower_bound(qc + 1, qc + n + 1, a[i]) - qc - 1;
		unordered_map<int, int>mp;
		for (int i = 1; i <= n; i++)mp[a[i]]++, v[a[i]].push_back(i);
		int ans = 0;
		for (auto [ax, by] : mp) {
			if (by <= bol) {//<=sqrt
				for (int lef = 0; lef < (int)v[ax].size(); lef++) {
					for (int rig = lef; rig < (int)v[ax].size(); rig++) {
						int kzl = 0, kzr = 0;
						if (lef == 0) kzl = v[ax][0] - 1;
						else kzl = v[ax][lef] - v[ax][lef - 1] - 1;
						if (rig + 1 == (int)v[ax].size()) kzr = n - v[ax][rig];
						else kzr = v[ax][rig + 1] - v[ax][rig] - 1;
						int cg = (rig - lef + 1) * 2 - v[ax][rig] + v[ax][lef] - 2;
						if (cg >= 0) {
							if (cg >= kzl + kzr)ans += (kzl + 1) * (kzr + 1);
							else {
								ans += max(0ll, min(kzl, cg - kzr) + 1) * (kzr + 1);
								int Lef = max(0ll, cg - kzr + 1), Rig = min(kzl, cg);
								if (Lef <= Rig) {
									int len = Rig - Lef + 1;
									ans += len * (cg + 1) - (Lef + Rig) * len / 2;
								}
							}
						}
					}
				}
			} else {//>sqrt
				sum[0] = n;
				update(n, 1);
				for (int i = 1; i <= n; i++) {
					if (a[i] == ax)sum[i] = sum[i - 1] + 1;
					else sum[i] = sum[i - 1] - 1;
					ans += query(sum[i] - 1), update(sum[i], 1);
				}
				update(n, -1);
				for (int i = 1; i <= n; i++) {
					update(sum[i], -1);
				}
			}
		}
		cout << ans << "\n";
		return 0;
	}
#undef int
}
signed main() {
//	freopen("C:\\Users\\admin\\Downloads\\P14558_41.in", "r", stdin);
	ios::sync_with_stdio(false);
	cin.tie(nullptr), cout.tie(nullptr);
	xmx::main();
	return 0;
}
```

:::
