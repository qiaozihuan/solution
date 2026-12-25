首先容易想出记录 $h$ 的 dp 做法但无法优化。

手玩一下：先不考虑其他操作，假设 $i-1$ 和 $i+1$ 的高度已经定下来了，那么只有 $h_i\le\min(h_{i-1},h_{i+1})$ 的时候对 $i$ 操作才可能更优。那是否一定只有满足上述条件的才变？

很可惜，并不是。不妨设 $h_{i-1}<h_{i+1}$，如果 $h_i$ 增加到了 $h_{i-1}$，那么接下来 $i-1$ 也可以动了。但是一直动总有个头吧，并且可以发现之后一定是 $i-1$ 和 $i$ 一起增加，所以可以推广一下：最终一定是某些位置不变，对于两个不变的位置，中间的位置最终一定都变成一样的高度。

根据这样的性质，就可以设计状态数 $O(n)$ 的 dp 了：设 $f_i$ 表示只考虑前 $i$ 个数，并且钦定 $i$ 不变的最小代价。但是转移仍然是要枚举 $j$ 表示上一个不变的位置，考虑继续优化。

观察到很多 $[j,i]$ 其实是不合法的，因为要求 $\max_{j<k<i}a_k<\min(a_i,a_j)$ 并且最多增加到 $\min(a_i,a_j)$（类似一个数的情况）。进一步，对于一个位置 $x$，它可作为端点的另一端一定是 $x$ 前后第一个比 $x$ 大的数，于是总的有用转移是 $O(n)$ 的，维护一个单调栈在弹栈和入栈的时候转移即可。

最终还剩下一个问题：中间这一段该变成什么高度最优。直接枚举显然不现实，但把贡献写出来：$\sum(h'-h_k)^2+c(h_i+h_j-2h')$，展开发现这是一个关于 $h'$ 的二次函数，其 $h'$ 可以 $O(1)$ 求得。

实现有一定细节：

- 可能会爆 `long long`，怕实现不好的可以开 `__int128`。
- 要求 $\max_{j<k<i}a_k\le h'\le \min(a_i,a_j)$，所以端点不一定能取到。
- 对于 $i=0$ 和 $j=n+1$ 的情况要特殊处理一下。

时间复杂度线性，但常数很大。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e6 + 5, M = 22;
const __int128 INF = 1e20;
int n, c, a[N], s[N], mx[N], mxl[N], mxr[N];
__int128 f[N], ss[N]; 
__int128 get(int l, int r, int x, int o, int Mx) {
    if (x < 0 || x > min(a[l], a[r]) || x < Mx) return INF; 
    return (__int128)(r - l - 1) * x * x - (2 * (s[r - 1] - s[l]) + o * c) * x;
}
inline __int128 cal(int l, int r, int Mx) {
    if (l >= r - 1) return 0; int o = (l >= 1) + (r <= n);
    int x = (2 * (s[r - 1] - s[l]) + o * c) / (2 * (r - l - 1)), w = min(a[l], a[r]);
    return min({get(l, r, x, o, Mx), get(l, r, x + 1, o, Mx), get(l, r, w, o, Mx), get(l, r, Mx, o, Mx)}) 
        + ss[r - 1] - ss[l] + c * ((l ? a[l] : 0) + (r <= n ? a[r] : 0));
}
stack <int> q;
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0); 
    cin >> n >> c; 
    for (int i = 1; i <= n; i++) {
         cin >> a[i], s[i] = s[i - 1] + a[i];
        ss[i] = ss[i - 1] + a[i] * a[i];
    }
    for (int i = 1, mx = -1; i <= n; i++) {
    	if (a[i] >= mx) mx = a[i];
    	mxl[i] = mx;
	}
    for (int i = n, mx = -1; i >= 1; i--) {
    	if (a[i] > mx) mx = a[i];
    	mxr[i] = mx; 
	}
    __int128 ans = INF; a[0] = a[n + 1] = 1e18, q.push(1); 
    for (int i = 2; i <= n; i++) {
        f[i] = f[i - 1] + c * abs(a[i] - a[i - 1]);
        f[i] = min(f[i], cal(0, i, mxl[i - 1]));
        while (q.size() && a[q.top()] <= a[i]) {
        	int j = q.top();
        	if (j ^ i - 1) f[i] = min(f[i], f[j] + cal(j, i, mx[i]));
        	mx[i] = max({mx[i], mx[j], a[j]}); q.pop();
		}
		if (q.size()) {
			int j = q.top();
			if (j ^ i - 1) f[i] = min(f[i], f[j] + cal(j, i, mx[i]));
		} q.push(i); 
        ans = min(ans, f[i] + cal(i, n + 1, mxr[i + 1]));
    } cout << (int)ans << '\n'; 
    return 0; 
}
```
