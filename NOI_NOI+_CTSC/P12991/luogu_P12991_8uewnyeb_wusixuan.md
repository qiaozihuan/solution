目前的题解好像都有点太复杂了。

初看没思路，就先从只加一个数开始。记所有数的和为 $s1$，平方和为 $s2$。设增加的数为 $x$，则有 $(s1+x)^2=s2+x^2$，得 $2s1\times x=s2-s1^2$，解含参方程即可。

如果一个数不行，就考虑两个数。设增加的数为 $x,y$，则有 $(s1+x+y)^2=s2+x^2+y^2$，拆开得 $2s1\times x+2s1\times y+2xy=s2-s1^2$，由于 $s2-s1^2$ 一定是偶数，两边同时除以二后因式分解得 $(x+s1)(y+s1)=\frac{s2+s1^2}{2}$，直接让 $x+s1=1$ 即可，所以一定能在两个数以内解决。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

namespace Cute_wsx {
	signed main() {
		int t;
		cin >> t;
		for (int _ = 1; _ <= t; _++) {
			int n, k;
			cin >> n >> k;
			int s1 = 0, s2 = 0;
			while (n--) {
				int x;
				cin >> x;
				s1 += x, s2 += x * x;
			}
			cout << "Case #" << _ << ": ";
			if (k >= 2)
				cout << (1 - s1) << " " << ((s2 + s1 * s1) / 2 - s1) << endl;
			else {
				if (s1 == 0) {
					if (s2 - s1 * s1 == 0)
						cout << 0 << endl;
					else
						cout << "IMPOSSIBLE" << endl;
					continue;
				}
				if ((s2 - s1 * s1) % (2 * s1) != 0)
					cout << "IMPOSSIBLE" << endl;
				else
					cout << (s2 - s1 * s1) / (2 * s1) << endl;
			}
		}
		return 0;
	}
}

signed main() {
	return Cute_wsx::main();
}

```
