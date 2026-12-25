### 思路

设 $T(n)$ 表示长度为 $n$ 的序列进行快排的交换次数，可以得到：

$$
T(n) = T(x) + T(n - x) + \min(x, n - x)
$$

由于 $\min(x, n - x)\le \frac{n}{2}$，也就是每一层代价会减半，这类似于一个启发式合并的过程，所以交换次数是 $O(n\log n)$。

我们发现瓶颈在于移动 $i, j$ 指针，我们考虑指针移动是在干什么。

显然，每次 $i$ 移动是往后找到第一个 $\ge mid$ 的 $a_i$，$j$ 类似。

我们发现这个可以使用线段树二分实现，维护区间最大值、最小值即可。

::::info[具体如何线段树二分]

以往后找到第一个 $\ge mid$ 的 $a_i$ 为例。

若当前区间最大值 $< mid$，显然区间中都没有合法答案。

由于我们寻找第一个，所以优先递归左儿子。

若左儿子无合法答案，则往右儿子递归。

::::


```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 5e5 + 10;
int n, a[MAXN];
int ans = 0;
int qwq = 0;
int w[MAXN << 2];
int w1[MAXN << 2];
void pushup(int u) {
	w[u] = max(w[u << 1], w[u << 1 | 1]);
	w1[u] = min(w1[u << 1], w1[u << 1 | 1]);
}
int find(int u, int L, int R, int l, int r, int x) {
	if (R < l || L > r || w[u] < x) return -1;
	if (L == R) return L;
	int mid = (L + R) >> 1;
	int res = find(u << 1, L, mid, l, r, x);
	if (~res) return res;
	return find(u << 1 | 1, mid + 1, R, l, r, x);
}
int find2(int u, int L, int R, int l, int r, int x) {
	if (R < l || L > r || w1[u] > x) return -1;
	if (L == R) return L;
	int mid = (L + R) >> 1;
	int res = find2(u << 1 | 1, mid + 1, R, l, r, x);
	if (~res) return res;
	return find2(u << 1, L, mid, l, r, x);
}
void update(int u, int l, int r, int p, int x) {
	if (l == r) {
		w[u] = w1[u] = x;
		return;
	}
	int mid = (l + r) >> 1;
	if (p <= mid) update(u << 1, l, mid, p, x);
	else update(u << 1 | 1, mid + 1, r, p, x);
	pushup(u);
}
int partition(int l, int r){
    int mid = a[(l + r) >> 1];
    int i = l - 1, j = r + 1;
    while ("banana"){ 
    	i = find(1, 1, n, i + 1, r, mid);
    	j = find2(1, 1, n, l, j - 1, mid);
        if (i >= j) return j;
        update(1, 1, n, i, a[j]);
        update(1, 1, n, j, a[i]);
        swap(a[i], a[j]);
        ans++;
    }
}
void quicksort(int l,int r){
    if (l == r) return;
    int p = partition(l, r);
    quicksort(l, p);
	quicksort(p + 1, r);
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T;
	cin >> T;
	while (T--) {
		ans = 0, qwq = 0;
		cin >> n;
		for (int i = 1; i <= n; i++) cin >> a[i], update(1, 1, n, i, a[i]);
		quicksort(1, n);
		cout << ans << '\n';
	}
	return 0;
}
```
