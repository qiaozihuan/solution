首先，这道题主要点在于排序，我们不好 $O(n \log n)$ 暴力排序，加上 $3$ 操作，会打乱之前排好序的数字，所以我们不能直接做。

考虑先从区间查询入手，观察到只考虑 $1,2,4$ 操作时，序列一定是前面一段有序，后面一段新插入的无序。加上 $3$ 操作，因为是全局异或，我们考虑拆位计算。

对于第 $j$ 位，我们注意到一次异或会使得这一位的 $0$ 和 $1$ 互换，所以我们可以用**全局异或标记**来代替暴力修改或数据结构维护。具体的，使用拆位的前缀和处理新插入的数字即可。

```cpp
il void add(ll x){
	x ^= xor_tag, a[++n] = x;
	for (int j = 0; j <= K; j++) sum[n][j] = sum[n - 1][j] + ((x >> j) & 1);
}

il ll ask_seg(ll l, ll r){
	ll ans = 0;
	for (int j = 0; j <= K; j++){
		if ((xor_tag >> j) & 1) ans += 1ll * (1 << j) * (r - l + 1 - sum[r][j] + sum[l - 1][j]);
		else ans += 1ll * (1 << j) * (sum[r][j] - sum[l - 1][j]);
	}return ans;
}
```

然后我们处理前面排好序的。如果没有 $3$ 操作对前面的干扰。每次排序我们可以暴力把后面无序的插入进去，可以直接使用平衡树。但是有了全局异或的干扰，前面排好序的也会乱掉，所以我们应该换一种排序方法，基数排序。因为我们前面已经拆位了，所以可以基数排序。

我们建出一颗 01 Trie，然后插入时将这个数字从高到低比较进行插入。并且这样子，我们就可以很好的应对全局异或这个问题。因为如果第 $j$ 位异或了一次，那么就是将左右子树交换。当然，直接暴力交换会 $T$ 飞，所以我们一样的存一个懒标记，但是这个标记是打给是否交换子树的，与前面的全局异或标记不同。然后再查询的时候，如果这一位在排序的时候有一次全局异或操作，那么就把左右儿子交换。这样子，插入就不用单独考虑了。

最后是 Trie 的区间查询。我们先转化成前缀查询，然后如果位置 $x$ 在左边，就直接下去，如果在右边，就先加上左子树，然后下到右子树。因为在查询的时候会有新的全局异或标记，我们一样要拆位，所以我们要多存一个这一个点子树中第 $j$ 位为 $1$ 的点个数。

```cpp
ll ask_trie(ll x){
	if (!x) return 0;
	ll ans = 0;
	for (int u = rt, j = K, st = 0; j >= -1; j--){
		ll ls = son[u][0], rs = son[u][1];
		if ((tag >> j) & 1) swap(ls, rs);
		if (j == -1) ans += (st ^ xor_tag ^ tag) * x;
		else if (x <= sz[ls]) u = ls;
		else{
			for (int t = 0; t <= K; t++){
				if ((xor_tag >> t) & 1) ans += 1ll * (1 << t) * (sz[ls] - tr[ls][t]);
				else ans += 1ll * (1 << t) * tr[ls][t];
			}u = rs, x -= sz[ls], st |= (1 << j);
		}
	}return ans;
}

void insert(ll x){
	for (int u = rt, j = K; j >= -1; j--){
		sz[u]++;
		for (int t = 0; t <= K; t++) if ((x >> t) & 1) tr[u][t]++;
		int p = ((x >> j) & 1);
		if (!son[u][p]) son[u][p] = ++ep;
		u = son[u][p];
	}
}
```

这样子，我们就实现了 $O(1)$ 插入和全局异或，$O(\log^2V)$ 的查询和排序，空间复杂度因为要存每个点的第 $j$ 位，有 $O(\log V)$ 个节点，所以是 $O(n\log^2V)$ 的空间复杂度。$V$ 指的是值域

完整代码如下，这题完全不卡常，但是那个 $O(n\log^2V)$ 的数组不能开 `long long`。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 200005
il ll rd(){
	ll s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}const ll K = 30;
ll sum[N][35];
int n, a[N], tr[N << 5][35], lst, sz[N << 5], son[N << 5][2], ep = 1, op, x, l, r, ans, xor_tag, tag, rt = 1;
il void add(ll x){
	x ^= xor_tag, a[++n] = x;
	for (int j = 0; j <= K; j++) sum[n][j] = sum[n - 1][j] + ((x >> j) & 1);
}ll ask_trie(ll x){
	if (!x) return 0;
	ll ans = 0;
	for (int u = rt, j = K, st = 0; j >= -1; j--){
		ll ls = son[u][0], rs = son[u][1];
		if ((tag >> j) & 1) swap(ls, rs);
		if (j == -1) ans += (st ^ xor_tag ^ tag) * x;
		else if (x <= sz[ls]) u = ls;
		else{
			for (int t = 0; t <= K; t++){
				if ((xor_tag >> t) & 1) ans += 1ll * (1 << t) * (sz[ls] - tr[ls][t]);
				else ans += 1ll * (1 << t) * tr[ls][t];
			}u = rs, x -= sz[ls], st |= (1 << j);
		}
	}return ans;
}void insert(ll x){
	for (int u = rt, j = K; j >= -1; j--){
		sz[u]++;
		for (int t = 0; t <= K; t++) if ((x >> t) & 1) tr[u][t]++;
		int p = ((x >> j) & 1);
		if (!son[u][p]) son[u][p] = ++ep;
		u = son[u][p];
	}
}il ll ask_seg(ll l, ll r){
	ll ans = 0;
	for (int j = 0; j <= K; j++){
		if ((xor_tag >> j) & 1) ans += 1ll * (1 << j) * (r - l + 1 - sum[r][j] + sum[l - 1][j]);
		else ans += 1ll * (1 << j) * (sum[r][j] - sum[l - 1][j]);
	}return ans;
}
int main(){
	for (int i = rd(); i--;) add(rd());
	for (int T = rd(); T--;){
		op = rd();
		if (op == 1) add(rd());
		if (op == 2){
			l = rd(), r = rd(), ans = 0;
			if (r <= lst) printf ("%lld\n", ask_trie(r) - ask_trie(l - 1));
			else if (l <= lst) printf ("%lld\n", ask_trie(lst) - ask_trie(l - 1) + ask_seg(lst + 1, r));
			else printf ("%lld\n", ask_seg(l, r));
		}if (op == 3) xor_tag ^= rd();
		if (op == 4){
			for (int i = lst + 1; i <= n; i++) insert(a[i]);
			tag = xor_tag, lst = n;
		}
	}
	return 0;
}

```
