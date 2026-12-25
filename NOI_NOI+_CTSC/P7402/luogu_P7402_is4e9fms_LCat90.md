我们可以选取一段单调的序列。那么这个序列一定不能通过划分，使得权值优于直接选这个序列而不分的权值。

于是我们把整个序列分成若干段单调的序列，并且每个子序列最长。要证明这样可行，只需要再证明两个不同的单调序列进行合并更劣。显然地，如果一个元素加入了另一个单调序列，因为不满足单调性，那么它一定会使最大值更小或使最小值更大。不满足。

问题就转化成了求所有单调序列中最大值减最小值的差的和。但是这样来看查询和修改都比较麻烦。

想到差分，设 $d_i=a_i-a_{i-1}$，则区间修改就可以变为单点修改，即将 $d_{l-1}$ 加上 $x$，将 $d_r$ 减去 $x$。

然后是查询。我们注意差分的性质。如果 $d_i$ 为正数，即 $a_i-a_{i-1}> 0$，那么可以说明 $a_i>a_{i-1}$。根据不等式的传递性，我们得知一段连续的为正数的 $d$ 一定说明 $a$ 的这一段具有单调递增性。负数同理。

再者，有 $ans=|a_r-a_l|=\sum _ {i=l+1}^r |d_i|$，所以查询就变成了区间求和，可以使用线段树维护。对于 ``pushup``，我们需要分类讨论。因为同一个 $i$ 不能存在于 $2$ 个子序列中，而一个 $i$ 会关联上 $d_{i-1}$ 和 $d_{i+1}$，二者如果要合并就表示将两个序列合并在了一起，所以还要判断是否有单调性。

讲一讲 ``pushup`` 方面的实现，我们维护 $T_{x,0/1,0/1}$ 表示当前线段树的 $x$ 节点选与不选左右的 $d_i$ 的情况。对于其子树 $ls$ 和 $rs$，首先当它们没有相交后重复时都可以选。而如果重复了，即 $ls$ 的右边和 $rs$ 的左边都选了，我们就需要判断是否这个 $d_i$ 对应的两个 $a_j$ 是否同号，只有这样才能满足连续单调性，合并才是正确的。

其余细节可以参考清纯代码。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e5 + 5;
int n, m, q, a[N];
struct node {
	int l, r, x;
} T[N << 2][2][2];
void pushup(int p) {
	for(int a1 = 0;a1 <= 1; ++a1) 
	for(int a4 = 0;a4 <= 1; ++a4) {
		T[p][a1][a4].x = -1e9;
		for(int a2 = 0;a2 <= 1; ++a2)
		for(int a3 = 0;a3 <= 1; ++a3) {
			if(a2 != 1 or a3 != 1 or (a[T[p << 1][0][0].r] * a[T[p << 1 | 1][0][0].l] >= 0))
				T[p][a1][a4].x = max(T[p][a1][a4].x, T[p << 1][a1][a2].x + T[p << 1 | 1][a3][a4].x);
		}
	}
}
void build(int p, int l, int r) {
	for(int a1 = 0;a1 <= 1; ++a1)
	for(int a2 = 0;a2 <= 1; ++a2) T[p][a1][a2].l = l, T[p][a1][a2].r = r;
	if(l == r) {
		T[p][1][1].x = abs(a[l]); 
		return ; 
	}
	int mid = l + r >> 1;
	build(p << 1, l, mid);
	build(p << 1 | 1, mid + 1, r);
	pushup(p);
}
void update(int p, int k, int x) {
	if(T[p][0][0].l == T[p][0][0].r) {
		T[p][1][1].x = abs(a[k] += x);
		return ;
	}
	int mid = T[p][0][0].l + T[p][0][0].r >> 1;
	if(mid >= k) update(p << 1, k, x); 
	else update(p << 1 | 1, k, x);
	pushup(p);
}
signed main() {
	cin >> n >> q;
	for(int i = 1, x, lst = 0;i <= n; ++i) {
		scanf("%lld", &x);
		if(i != 1) a[i - 1] = x - lst;
		lst = x;
	}
	build(1, 1, n - 1);
	while(q--) {
		int l, r, x;
		scanf("%lld %lld %lld", &l, &r, &x);
		if(l - 1 >= 1) update(1, l - 1, x);
		if(r < n) update(1, r, -x);
		printf("%lld\n", T[1][1][1].x);
	}
	return 0;	
}
```
