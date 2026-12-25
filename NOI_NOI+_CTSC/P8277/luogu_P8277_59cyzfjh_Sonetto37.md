### 分析

考虑暴力，我们定义 $dp_{i, j}$ 表示此时原序列中的第 $i$ 个值在子序列中的第 $j$ 个值是否合法。

我们有 $dp_{i, 1} = 1$。

考虑转移，我们枚举一个 $k$ 表示此时子序列上一个值在原序列的下标。

可以很轻松地知道，如果存在 $k$，满足 $dp_{k, j-1} = 1, a_k < a_i$，字符串的第 $k$ 位为 `U`，那么 $dp_{i, j}$ 为 $1$，否则为 $0$。或者存在 $k$，满足 $dp_{k, j-1} = 1, a_k > a_i$，字符串的第 $k$ 位为 `D`，那么 $dp_{i, j}$ 为 $1$，否则为 $0$。

此时时间复杂度为 $O(n^3)$。

有一份参考代码：

```cpp
vector<vector<int> > dp(n+1, vector<int>(n+1, 0));
for (int i = 1;i<= n;i++) {
  dp[i][1] = 1;
  for (int j = 2;j<= n;j++) {
    if (p[j] == 1) 
      for (int k = 1;k< i;k++) 
        if (a[k] < a[i]) 
          dp[i][j] += dp[k][j-1];
    else 
      for (int k = 1;k< i;k++) 
        if (a[k] > a[i]) 
          dp[i][j] += dp[k][j-1];
  }
}
int ans = 0;
for (int i = 1;i<= n;i++) {
  for (int j = 1;j<= n;j++) {
    if (dp[i][j]) ans = max(ans, j);
  }
}
cout << ans-1 << endl;
```

我们考虑优化，我们发现可以将值域下降到下标，用树状数组计算就行了。

此时时间复杂度为 $O(n^2\log(n))$。

参考代码

```cpp
const int N = 5e3+10;
class bit {
	private:
		int c[N];
	public:
		int lowbit(int x);
		void add(int x, int k);
		int getSum(int x);
} f[N];
int n;
bool dp[N][N];
int bit::lowbit(int x) {
	return x & -x;
}
void bit::add(int x, int k) {
	while (x <= n) {
		c[x] += k;
		x += lowbit(x);
	}
}
int bit::getSum(int x) {
	int res = 0;
	while (x) {
		res += c[x];
		x -= lowbit(x);
	} 
	return res;
}
signed main() {
	for (int i = 1;i<= n;i++) {
		dp[i][1] = 1;
		f[1].add(a[i], 1);
		for (int j = 2;j<= n;j++) {
			if (p[j] == 1) {
				dp[i][j] |= f[j-1].getSum(a[i]-1);
				f[j].add(a[i], dp[i][j]);
			} else {
				dp[i][j] |= (f[j-1].getSum(n)-f[j-1].getSum(a[i]));
				f[j].add(a[i], dp[i][j]);
			}
		}
	}
} 
```

此时，我们发现，这个代码好像已经优化不下去了。

有一个经典的技巧，对于是否合法问题，可以把 dp 中的某一位放到 value 上。

所以我们定义 $dp_i$ 表示对于原序列的第 $i$ 位，最多可以组成长度 $dp_i$ 的子序列。

再次定义 $f_{i, 0/1}$ 表示对于子序列最后一位的值为 $j$，暂时处于上升/下降的最大长度的子序列为 $f_{i, 0/1}$。

此时，初始状态就是 $dp_{i} = 1$。

上升转移就是 $dp_{i} = \max_{j=1}^{a_i-1} f_{j, 0}$。

下降的转移同理。

参考代码如下：

```cpp
const int N = 3e5+10;

int n;
int dp[N], f[N][5];

signed main() {
	/*输入*/
	for (int i = 1;i<= n;i++) {
		dp[i] = 1;
		for (int j = 1;j< a[i];j++) {
			dp[i] = max(dp[i], f[j][0]+1);
		}
		if (p[dp[i]+1] == 1) f[a[i]][0] = max(f[a[i]][0], dp[i]);
		else f[a[i]][1] = max(f[a[i]][1], dp[i]);
		dp[i] = 1;
		for (int j = a[i]+1;j<= n;j++) {
			dp[i] = max(dp[i], f[j][1]+1);
		}
		if (p[dp[i]+1] == 1) f[a[i]][0] = max(f[a[i]][0], dp[i]);
		else f[a[i]][1] = max(f[a[i]][1], dp[i]);
	}
	int ans = 0;
	for (int i = 1;i<= n;i++) {
		ans = max(ans, f[i][0]);
		ans = max(ans, f[i][1]);
	}
	cout << ans-1 << endl;
	return 0;
} 
```

现在的时间复杂度为 $O(n^2)$。

对于这个代码很容易就可以发现，还是可以将值域下降为下标处理。线段树处理即可。

最终时间复杂度为 $O(n\log(n))$。

参考代码如下：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 3e5+10;

class seg {
	private:
		int ma[4*N];
	public:
		void doChange(int k, int l, int r, int x, int dx) {
			if (r < x || x < l) return ;
			if (l == r) {
				ma[k] = max(ma[k], dx);
				return ;
			}
			int mid = (l + r) >> 1;
			doChange(k*2, l, mid, x, dx);
			doChange(k*2+1, mid+1, r, x, dx);
			ma[k] = max(ma[k*2], ma[k*2+1]);
		}
		
		int doQuery(int k, int l, int r, int x, int y) {
			if (r < x || y < l) return 0;
			if (x <= l && r <= y) return ma[k];
			int mid = (l + r) >> 1;
			return max(doQuery(k*2, l, mid, x, y), doQuery(k*2+1, mid+1, r, x, y)); 
		}
} f[5];

int n;
int dp[N];

signed main() {
	cin >> n;
	vector<int> a(n+1), p(n+1);
	for (int i = 1;i<= n;i++) {
		cin >> a[i];
	}
	for (int i = 1;i<= n-1;i++) {
		char ch;
		cin >> ch;
		if (ch == 'U') p[i+1] = 1;
		else p[i+1] = 0;
	}
	for (int i = 1;i<= n;i++) {
		dp[i] = max(1ll, f[0].doQuery(1, 1, n, 1, a[i]-1)+1);
		if (p[dp[i]+1] == 1) f[0].doChange(1, 1, n, a[i], dp[i]);
		else f[1].doChange(1, 1, n, a[i], dp[i]);
		dp[i] = max(1ll, f[1].doQuery(1, 1, n, a[i]+1, n)+1);
		if (p[dp[i]+1] == 1) f[0].doChange(1, 1, n, a[i], dp[i]);
		else f[1].doChange(1, 1, n, a[i], dp[i]);
	}
	cout << max(f[0].doQuery(1, 1, n, 1, n), f[1].doQuery(1, 1, n, 1, n))-1 << endl;
	return 0;
} 
```
