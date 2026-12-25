考虑利用 P7962 的套路，将序列差分，令差分数组为 $d$。则原操作变为交换 $d_i$ 和 $d_{i+1}$，即在有限次操作内将 $d$ 任意排列。

考虑当 $n$ 递增时 $d$ 的性质。想要 $a$ 单调递增就必须满足 $a_i\le a_i\oplus d_i$。我们先从简单情况入手，考虑什么样的整数满足 $x\le x\oplus y$。不难发现当 $y$ 的最高位在 $x$ 上是 $0$ 时才能递增。

接下来考虑如何判断，根据上面的分析，先求出最高位为 $k$ 和第 $k$ 为 $1$ 的数分别有多少个。计这些数的数量为 $cnt1_k$ 和 $cnt2_k$。对于两个最高位为 $k$ 的数，其中间一定需要插一个第 $k$ 位为 $1$ 的数，否则不满足后面那个数的条件，即需要 $cnt2_k-cnt1_k\ge cnt1_k-1$ 个数。

但这样只有 $a_1=0$ 时正确，由于差分的定义，我们要保证 $a_1\oplus d_1\oplus d_2\oplus\dots\oplus d_k\le d_{k+1}$。但是我们前面的讨论没有考虑到 $a_1$，这个也很容易处理，将 $a_1$ 后面再插一个即可，即当 $a_1$ 的第 $i$ 位为 $1$ 时，需满足 $cnt2_k-cnt1_k\ge cnt1_k$。

按照上述方法判断即可。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

using i32 = int32_t;
using i64 = int64_t;
using ui32 = uint32_t;
using ui64 = uint64_t;

namespace strdp {
	const int N = 5e5;
	int n, a[N + 5], d[N + 5], cnt1[75], cnt2[75];
	void main() {
		memset(cnt1, 0, sizeof cnt1);
		memset(cnt2, 0, sizeof cnt2);
		cin >> n;
		for (int i = 1; i <= n; i++) cin >> a[i];
		for (int i = 1; i < n; i++) d[i] = a[i] ^ a[i + 1];
		for (int i = 1; i < n; i++) {
			if (d[i] == 0) continue;
			cnt1[(int) log2l(d[i])]++;
			for (int j = 0; j <= 60; j++) {
				if ((d[i] >> j) & 1) {
					cnt2[j]++;
				}
			}
		}
		for (int i = 0; i <= 60; i++) {
			if (cnt2[i] - cnt1[i] < cnt1[i] - 1) {
				cout << "NO\n";
				return;
			}
			if (cnt2[i] - cnt1[i] == cnt1[i] - 1 && ((a[1] >> i) & 1)) {
				cout << "NO\n";
				return;
			}
		}
		cout << "YES\n";
	}
}

i32 main() {

	int t = 1;
	cin >> t;

	while (t--) strdp::main();
	return 0;
}
```
