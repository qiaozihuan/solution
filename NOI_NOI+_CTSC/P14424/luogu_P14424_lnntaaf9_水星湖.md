进行反转方向操作的车站不需要额外计算打卡的代价。否则在车站 $i$ 打卡有从上行和从下行两种打卡方式，代价分别为 $a_i,b_i$，显然每个车站都可以用 $a_i$ 的代价打卡。能用 $b_i$ 的代价打卡的充要条件是这个车站前面的所有车站中，由上行转为下行的次数小于由下行转为上行的次数。

因此 dp 的时候记录下行转上行次数减去上行转下行次数即可，这个值显然一直是正数。在一个点可以有多次上行转下行或者下行转上行，可以用类似完全背包的方式转移。经过一条边的费用要提前计算。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 3e3 + 5;
int n, m, f[N][N], a[N], b[N], c[N], d[N];
void chkmin(int &x, int y) { if(x > y) x = y; }
void main() {

	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	cin >> n >> m;
	for(int i = 1; i <= n; i++) {
		int x, y, z, w; cin >> x >> y >> z >> w;
		a[i] = x + y;
		b[i] = x + w;
		c[i] = y + z;
		d[i] = z + w;
	}
	memset(f, 0x3f, sizeof(f));
	f[0][0] = 0;
	for(int i = 1; i <= n; i++) {
		for(int j = 0; j <= n; j++) {
			chkmin(f[i][j], f[i - 1][j] + a[i]);
			if(j) chkmin(f[i][j], f[i - 1][j] + d[i]);
		}
		int minn = 0x3f3f3f3f3f3f3f3f;
		for(int j = 1; j <= n; j++) {
			minn = min(minn, f[i - 1][j - 1]) + c[i];
			chkmin(f[i][j], minn);
		}
		minn = 0x3f3f3f3f3f3f3f3f;
		for(int j = n - 1; j >= 0; j--) {
			minn = min(minn, f[i - 1][j + 1]) + b[i];
			chkmin(f[i][j], minn);
		}
		for(int j = 1; j <= n; j++)
			f[i][j] += 2 * j * m;
	}
	cout << f[n][0] + (n + 1) * m << '\n';

}

#undef int

}


int main()
{
	z::main();
	return 0;
}
```
