神题。被狠狠上了一课。

发现背包非常容易，由于单独计数，只需要枚举每种轮胎放多少个。

但是这样的问题在于，最多可以放 $m$ 个啊，这样直接就 $O(nm^2)$ 了。

不能动态规划，那就贪！然而会发现这个题有一个 $t$。也就是说贪心未必是优秀的。

但是，可以发现这个 $t$ 到后面可以不管。因为 $j$ 一旦大上去，一圈的代价会大于 $t$。那这个时候就可以贪了。

那么不妨设一个 $B$ 为分解点，$24$ 就可以，前面的用背包做，后面的贪心拿。最后把答案合并起来即可。

分析复杂度，发现是 $O(n^2 B^2+m\log n)$。可以通过。

实现细节其实不多，需要维护一个 `lim` 记录背包跑出来的容量上界。然后堆的话默认是大根堆，可以用 `pair` 把第一维设成负的代价。

具体看代码。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n, m, t, a[505], b[505], c[505][30], f[11831 + 2333], g[200005], p[505], lim, res;
priority_queue< pair<int, int> > Q;
const int B = 24;
int calc(int i, int j){
	return a[i] + b[i] * (j - 1) * (j - 1);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> m >> t;
	for (int i = 1; i <= n; i++){
		cin >> a[i] >> b[i];
		p[i] = B + 1;
		Q.push(make_pair(-calc(i, p[i]), i));
	}
	for (int i = 1; i <= n; i++){
		c[i][1] = a[i] + t;
		for (int j = 2; j <= B; j++)
			c[i][j] = c[i][j - 1] + calc(i, j);
	}
	memset(f, 0x3f, sizeof f);
	f[0] = 0;
	for (int i = 1; i <= n; i++){
		lim = min(m, lim + B);
		for (int j = lim; ~j; j--){
			for (int k = 1; k <= B; k++)
				if (j + k <= lim)
					f[j + k] = min(f[j + k], f[j] + c[i][k]);
		}
	}
	for (int i = 1; i <= m; i++){
		auto tmp = Q.top();
		Q.pop();
		int c = tmp.first, u = tmp.second;
		g[i] = g[i - 1] - c;
		p[u]++;
		Q.push(make_pair(-calc(u, p[u]), u));
	}
	res = LLONG_MAX;
	for (int i = 0; i <= min(m, lim); i++)
		res = min(res, f[i] + g[m - i]);
	cout << res - t;
	return 0;
}
```
