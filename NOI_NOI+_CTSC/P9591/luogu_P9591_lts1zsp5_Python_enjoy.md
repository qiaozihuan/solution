调了一个月，写篇题解来庆祝。

写这题一定要搞清楚思路。

我们看到题没有思绪，果断随机化。要说模拟退火也行，但是朴素的更加简单易懂，也容易写 AC。

先计算目标值。然后选取前 $m$ 个数，计算其异或和。若和等于目标值直接输出随后通过随机交换：在已选的数和未选数中各随机选一个交换，同步更新异或和，重复多次。若某次交换后和等于目标值立即输出答案；循环结束仍未找到则输出 $-1$。

记得判断 $n=m$ 的情况。

AC 代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e6 + 5;
const int inf = 1e9 + 7;
int n, m, T;
int a[N];
int b[N];
int op;
mt19937 rnd(time(NULL));
int goal;
int qpow(int a, int b) {
	int res = 1;
	while (b > 0) {
		if (b % 2 == 1) {
			res *= a;
		}
		a *= a;
		b /= 2;
	}
	return res;
}
int now;
void out() {
	for (int i = 1; i <= m; i++) {
		cout << a[i] << " ";
	}
	cout << endl;
}
void change() {
	int dx = rnd() % m + 1;
	int dy = rnd() % (n - m) + m + 1;
	now ^= a[dx];
	now ^= a[dy];
	swap(a[dx], a[dy]);
}
void work() {
	cin >> n >> m;
	
	now = 0;
	for (int i = 1; i <= m; i++) {
		now ^= i;
	}
	for (int i = 1; i <= n; i++) {
		a[i] = i;
	}
	int goal = qpow(2, (int)(log2(n)) + 1) - 1;
	if (now == goal) {
		out();
		return;
	}
	else if (n == m) {
		cout << -1 << endl;
		return;
	}
    int t = 6e5;
	while (t--) {
		change();
		if (now == goal) {
			out();
			return;
		}
	}
	cout << -1 << endl;
}
signed main() {
	cin >> T;
	while (T--) {
		work();
	}
	return 0;
} 
```
