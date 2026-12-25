妙妙题。

询问次数和数据范围提醒我们进行二分，每次大概让答案范围除以 $2$。

用整数不太好确定范围，因为一些末尾有 $0$ 的数会删去这些 $0$。所以考虑用科学计数法表示数字。

首先显然询问一次 $1$，这样就确定了 $n$ 的首位 $d$，假设 $n$ 用科学计数法表示为 $m\times 10^k$，那么 $d\le m<d+1$。

考虑用小数来二分，将最后得到的答案乘上 $10^7$ 然后去掉末尾的 $0$ 即为答案。但是可能会有一些误差，所以我们需要记录每次询问，然后枚举与得到的答案乘上 $10^7$ 相差很少的数，判断其是否贴合我们的询问即可。

二分的上下界显然是 $d$ 及 $d+1$，那么每次我们如何判断 $m$ 与 $mid$ 的大小关系呢？

考虑到如果 $m\ge mid$，那么 $\frac{m}{mid}$ 的首位数字一定为 $1$，否则不为 $1$。那么我们每次询问 $\frac{10^9}{mid}$ 即可。注意到我们询问的必须是整数，所以需要将 $mid$ 微调一下。

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define double long double

int ask(int x) {
	cout << "? " << x << "\n";
	cout.flush();
	int d;
	cin >> d;
	return d;
}

int da(int x) {
	while (1) {
		if (x < 10)
			return x;
		x /= 10;
	}
}

struct node {
	int x, dd;
};
node a[1005];

signed main() {
	int t, q;
	cin >> t >> q;
	while (t--) {
		int d = ask(1);
		double l = d, r = d + 1;
		double k = 1000000000, uu = 0.5;
		int cnt = 0;
		for (int i = 1; i < q; i++) {
			double mid = (l + r) / 2;
			double p = k;
			int x = max(1LL, (int)(p / mid + uu));
			double now = p / x;
			while (x < 1000000000 && now >= r) {
				x++;
				now = p / x;
			}
			while (x > 1 && now <= l) {
				x--;
				now = p / x;
			}
			if (now < l || now > r)
				break;
			int dd = ask(x);
			a[++cnt] = {x, dd};
			if (dd == 1)
				l = now;
			else
				r = now;
		}
		int ans = (l + r) / 2 * 10000000, tmp = ans;
		double one = 1;
		for (int i = ans - 100; i <= ans + 100; i++) {
			int ff = 0;
			double now = one * i / 10000000;
			for (int j = 1; j <= cnt; j++)
				if (da(now * a[j].x) != a[j].dd)
					ff = 1;
			if (!ff)
				tmp = i;
		}
		while (tmp % 10 == 0)
			tmp /= 10;
		cout << "! " << tmp << "\n";
	}
}
```
::::
