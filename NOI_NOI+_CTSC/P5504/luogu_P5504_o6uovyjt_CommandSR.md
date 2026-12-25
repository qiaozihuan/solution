## 题意

[link](https://www.luogu.com.cn/problem/P5504)

## 题解

对于每一个 $i$ 预处理 $sum_i = \sum_{j=1}^{i} [a_i = a_j]$，即前面和它大小相同的柠檬个数。

朴素 dp 方程 $f_i = \max_{j=1}^{i-1} f_{j-1} + a_i \cdot (sum_i-sum_j+1)^2$，且满足 $a_i = a_j$。
$$
f_i = f_{j-1} + a_i \cdot (sum_i+1-sum_j)^2
$$

$$
f_i = f_{j-1} + a_i \cdot ((sum_i+1)^2 + sum_j^2 - 2sum_j(sum_i+1))
$$

$$
f_i = f_{j-1} + a_i \cdot (sum_i+1)^2 + a_j \cdot sum_j^2 - a_i \cdot 2sum_j(sum_i+1)
$$

$$
f_{j-1} + a_jsum_j^2 = f_i -  a_i \cdot (sum_i+1)^2 + 2a_isum_j(sum_i+1)
$$

令 $Y_j = f_{j-1} + a_jsum_j^2$， $X_j = 2a_jsum_j$，$K = sum_i + 1$ 维护上凸壳。

发现要求截距最大值，但是斜率是单调递增的，因此本题要使用单调栈进行斜率优化。

因为要满足 $a_i = a_j$ 的限制，因此要对每一个大小都开一个单调栈分别进行斜率优化。


## Code

```cpp
// Problem: P5504
#include <bits/stdc++.h>  
#define ll long long
#define sz(x) (int)x.size()
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 1e5 + 5;
int n, a[N], sum[N], pre[N];
vector<int> st[N];
ll f[N];
ll dy(int i, int j) { return (f[j-1] + 1ll*a[j]*sum[j]*sum[j]) - (f[i-1] + 1ll*a[i]*sum[i]*sum[i]); }
ll dx(int i, int j) { return 2 * (a[j]*sum[j] - a[i]*sum[i]); }
double slope(int i, int j) { return 1.0 * dy(i,j) / dx(i,j); }

int main() {
	n = rd();
	F(i, 1, n) a[i] = rd(), sum[i] = sum[pre[a[i]]] + 1, pre[a[i]] = i;
	F(i, 1, n) {
		int cur = a[i];
		while (sz(st[cur])>1 && slope(st[cur][sz(st[cur])-2], st[cur][sz(st[cur])-1]) <= slope(st[cur][sz(st[cur])-1], i)) st[cur].pop_back();
		st[cur].push_back(i);
		while (sz(st[cur])>1 && slope(st[cur][sz(st[cur])-2], st[cur][sz(st[cur])-1]) <= sum[i] + 1) st[cur].pop_back(); 
		int j = st[cur].back();
		f[i] = f[j-1] + 1ll*a[i]*(sum[i]-sum[j]+1)*(sum[i]-sum[j]+1);
	}
	cout << f[n];
	return 0;
}
```
