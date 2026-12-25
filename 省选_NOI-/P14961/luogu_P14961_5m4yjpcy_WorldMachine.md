考虑这个操作实质上是在干什么，设 $d_i=a_i\oplus a_{i+1}$，容易验证一次操作相当于交换了两个相邻的 $d$。

把 $=0$ 的 $d$ 去掉，现在问题变成了，能否排列 $d$，使得对应的序列单调不减（$a_1$ 业已固定）。

对于最高位为 $k$ 的数，假设其共有 $c_k$ 个，现在要将其安置在序列中，那么相邻两个这样的 $d$ 之间一定会插有至少一个“最高位 $>k$ 且第 $k$ 位为 $1$”的数，否则异或之后就会变小。

然后统计这样的数够不够用即可，注意还要判下 $a_1$ 的第 $k$ 位是否是 $1$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e5 + 5;
int T, n, a[N];
basic_string<int> vec[60];
signed main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> T; while (T--) {
		cin >> n; bool flg = 1;
		for (int i = 1; i <= n; i++) cin >> a[i];
		for (int i = 1, w; i < n; i++) if (w = (a[i] ^ a[i + 1])) vec[63 - __builtin_clzll(w)] += w;
		for (int i = 0; i < 60; i++) {
			int c = 0;
			for (int j = i + 1; j < 60; j++) for (int x : vec[j]) c += x >> i & 1;
			if (vec[i].size() > c + !(a[1] >> i & 1)) { flg = 0; break; }
		} cout << (flg ? "YES\n" : "NO\n");
		for (int i = 0; i < 60; i++) vec[i].clear();
	}
}
```

![](https://cdn.luogu.com.cn/upload/image_hosting/19zgw00d.png)
