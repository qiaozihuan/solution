> 回来吧我的 BIT！我最高傲的信仰！
> 
> 回来吧我的 BIT！我最高傲的信仰！
>
> 回来吧我的 BIT！我最高傲的信仰！

考虑维护一颗权值树状数组。

对于每个树状数组结点，维护一个有序 `vector` 表示有哪些位置的值在这个结点的范围内。那么我们就可以通过二分查找得出这个树状数组结点中有多少个数在 $[l,r]$ 之间，再套一层二分查找就可以 $O(\log^3 n)$ 地完成一次查询。这部分的代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define MAXN 200001

int n, m, l, r, k, d;
int a[MAXN], b[MAXN];

void init(){
	memcpy(b, a, sizeof(a));
	sort(b+1, b+n+1);
	d = unique(b+1, b+n+1)-b-1;
	for (int i(1); i<=n; ++i) a[i] = lower_bound(b+1, b+d+1, a[i])-b;
}

namespace BIT{
#define lowbit(x) ((x) & -(x))
	vector<int> c[MAXN];
	void add(int x, int ind){
		while (x <= d){
			c[x].push_back(ind);
			x += lowbit(x);
		}
	}
	
	int query(int x){
		int res(0);
		while (x){
//			cout << "QUERY:" << 
			res += upper_bound(c[x].begin(), c[x].end(), r)-upper_bound(c[x].begin(), c[x].end(), l-1);
			x -= lowbit(x);
		}
		return res;
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	
	cin >> n >> m;
	for (int i(1); i<=n; ++i) cin >> a[i];
	init();
	for (int i(1); i<=n; ++i) BIT::add(a[i], i);
	
	while (m--){
		cin >> l >> r >> k;
		
		int L(1), R(d), mid;
		while (L < R){
			mid = (L+R) >> 1;
			if (BIT::query(mid) >= k) R = mid;
			else L = mid+1;
		}
		cout << b[L] << '\n';
	}
	
	return 0;
}
```

但是无法通过，所以考虑再消掉一个 $\log$。可以把二分写进树状数组里面，就像线段树上二分那样。但是树状数组只有左儿子，没有右儿子。这样好像又没法做了。

其实完全可以不用考虑右儿子的存在与否。可以只用左儿子完成二分。可以像倍增一样，令 $p$ 表示当前可以确定的最小右端点，$c(x)$ 表示 $x$ 号结点在 $[l,r]$ 之间的答案，$k$ 表示我们当前要求的排名。对于 $i \in [0,\lceil\log n\rceil)$，都将 $c(p-2^i)$ 和 $k$ 比较。有两种情况：

- $c(p-2^i) \ge k$。那么就表示第 $k$ 小在左儿子中。此时需要 $p \leftarrow p-2^i$。
- $c(p-2^i) \ge k$。那么就表示第 $k$ 小在右儿子中。这时候问题就变成了“在右儿子中找到第 $k-c(p-2^i)$ 小数”，需要 $k \leftarrow k-c(p-2^i)$。

最后所得的 $p$ 就是答案。

这样我们就得到了 $O(\log^2 n)$ 的查询复杂度，得益于树状数组的优秀常数，我们可以在时限的一半以内[通过](https://www.luogu.com.cn/record/148870911)本题。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define MAXN 200001

int n, m, l, r, k, d, _log;
int a[MAXN], b[MAXN];

void init(){
	memcpy(b, a, sizeof(a));
	sort(b+1, b+n+1);
	d = unique(b+1, b+n+1)-b-1;
	for (int i(1); i<=n; ++i) a[i] = lower_bound(b+1, b+d+1, a[i])-b;
}

namespace BIT{
#define lowbit(x) ((x) & -(x))
	vector<int> c[MAXN];
	void add(int x, int ind){
		while (x <= d){
			c[x].push_back(ind);
			x += lowbit(x);
		}
	}

#define tms(x) (x <= d ? upper_bound(c[x].begin(), c[x].end(), r)-upper_bound(c[x].begin(), c[x].end(), l-1) : INT_MAX)
	int query(int x){
		int pos(1<<_log);
        for (int i(_log-1); i>=0; --i){
            if (tms(pos-(1<<i)) >= x) pos -= (1<<i);
            else x -= tms(pos-(1<<i));
        }
        return pos;
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);

	cin >> n >> m;
	for (int i(1); i<=n; ++i) cin >> a[i];
	init();
    _log = ceil(log2(d));
	for (int i(1); i<=n; ++i) BIT::add(a[i], i);

	while (m--){
		cin >> l >> r >> k;
        cout << b[BIT::query(k)] << '\n';
	}

	return 0;
}
```
