## 思路

发现答案和编号没有关系。

先考虑二分，大于 $mid$ 的为 $1$，否则为 $0$。

操作的 $3$ 个数只要有 $2$ 个是一那剩下来的就数 $1$。

然后如何 check 呢？

你可以建出操作树。

我们把每次操作剩下的节点视作一个新的节点，并作为它们的父亲。

以样例为例。

```
7 3
5 2
5 5
8 6
6
2
8
9
```

![](https://cdn.luogu.com.cn/upload/image_hosting/5wov1pdc.png)

节点最多 $2n$ 个。

然后在树上 dp。

$dp_i$ 表示让 $i$ 为 $1$ 需要最少的 $1$。

对于非叶子节点 $dp_u=\sum_{v \in son_u} dp_v-\max_{v \in son_u}dp_v$。也就是最小值加次小值（因为只要有两个 $1$ 它就是 $1$）。

对于叶子节点 $u$：

1. 如果它已经放了且 $val \ge mid$，那 $dp_u = 0$。
2. 如果它已经放了且 $val < mid$，那 $dp_u = \inf$。
3. 如果它没放，那 $dp_u = 1$。

然后就没了。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#ifdef UOGCoder
#define dc(x) cerr<<x
#define de(x) cerr<<#x<<"="<<(x)<<' '
#define bug(x) cerr<<#x<<"="<<(x)<<'\n'
#else
#define dc(x) (void)0
#define de(x) (void)0
#define bug(x) (void)0
#endif
#define rep(i,j,k) for(int i=(j);i<=(k);i++)
#define per(i,j,k) for(int i=(j);i>=(k);i--)
template<class T>inline bool ckmin(T &x,const T &y){return x>y?x=y,1:0;}
template<class T>inline bool ckmax(T &x,const T &y){return x<y?x=y,1:0;}
inline int read() {
    int f = 1, w = 0, ch = getchar();
    for (; !isdigit(ch); ch = getchar()) if (ch == '-') f = -1;
    for (; isdigit(ch); ch = getchar()) w = w * 10 + (ch ^ 48);
    return f * w;
}
const int N = 1e6 + 10;
int n, m;
struct Node {
	int val, id;
} a[N];
int b[N];
int tr[N][3], fa[N];
int cnt, dp[N];
void dfs(int u) {
	if (!tr[u][0]) return;
	dfs(tr[u][0]), dfs(tr[u][1]), dfs(tr[u][2]);
	int a = dp[tr[u][0]], b = dp[tr[u][1]], c = dp[tr[u][2]];
	int x = min({a, b, c}), z = max({a, b, c}), y = a + b + c - x - z;
	dp[u] = x + y;
}
bool check(int mid) {
	rep(i, 1, cnt) dp[i] = N;
	int res = 0;
	rep(i, 1, cnt) {
		if (a[i].val >= mid) dp[i] = 0;
		else if (a[i].val) dp[i] = N;
		else dp[i] = 1;
	}
	rep(i, m + 1, n) res += (b[i] >= mid);
	dfs(cnt);
	return (dp[cnt] <= res);
}
signed main() {
	n = read(), m = read();
	rep(i, 1, m) {
		int d = read(), p = read();
		a[p] = {d, i};
		b[i] = d;
	}
	rep(i, m + 1, n) b[i] = read();
	queue<int> q;
	rep(i, 1, n) q.push(i);
	cnt = n;
	while (q.size() > 1) {
		int t1, t2, t3;
		t1 = q.front(), q.pop();
		t2 = q.front(), q.pop();
		t3 = q.front(), q.pop();
		fa[t1] = fa[t2] = fa[t3] = ++cnt;
		tr[cnt][0] = t1, tr[cnt][1] = t2, tr[cnt][2] = t3;
		q.push(cnt);
	}
	int l = 1, r = 2e9, ans = -1;
	while (l <= r) {
		int mid = (l + r) >> 1;
		if (check(mid)) ans = mid, l = mid + 1;
		else r = mid - 1;
	}
	printf("%lld", ans);
	return 0;
}
```
