::::info[闲话]
我们 NOIP 模拟赛 T1 放这个。结果我不会做。

这还是 NOIP 吗。
::::

## 思路

首先，直接计算一个序列的颜色段个数是困难的，我们考虑转化问题，注意到一个序列的颜色段个数等同于**相邻不同的元素个数**加一，所以我们考虑统计这个期望。

由于是将序列随机打乱，所以对于每一个空位的期望都是一样的。形式化的，假如我们定义 $n$ 为子序列的长度，$c_i$ 表示子序列中 $i$ 的出现次数，$\mathbb{E}(x)$ 表示空格两边是不同的的期望，那么有如下公式：

$$\mathbb{E}(x)=\frac{\sum^{\infin}_{i=0}c_i(n-c_i)}{\binom{n}{2}}=\frac{\sum^{\infin}_{i=0}(nc_i-c_i^2)}{n^2-n}$$

然后，我们对于一个序列求得就是每一个空格两边不同的期望次数。这一个序列总共有 $n-1$ 个空格，因此，令 $\mathbb{E}(p)$ 表示序列中重排后期望的颜色段数，答案就是空格个数乘上单个空格的期望，再加上 $1$。形式化的，

$$\begin{aligned}\mathbb{E}(p)&=(n-1)\mathbb{E}(x)+1\\&=\frac{(n-1)\sum^{\infin}_{i=0}(nc_i-c_i^2)}{n^2-n}+1\\&=\frac{\sum^{\infin}_{i=0}(nc_i-c_i^2)}{n}+1\\&=\sum^{\infin}_{i=0}c_i-\frac{\sum^{\infin}_{i=0}c_i^2}{n}+1\\&=n-\frac{\sum^{\infin}_{i=0}c_i^2}{n}+1\end{aligned}$$

对于区间 $c_i^2$ 之和可以使用**莫队**维护。其余部分是简单的，直接计算即可。

## 实现细节 & 时空复杂度

- 记得一定不要漏取模。比如说在计算答案之前 $\sum^{\infin}_{i=1}c_i^2$ 一定要取模，不然最大会有 $10^{10}$，乘上 $998244353$ 会爆 long long。
- 虽然莫队理论块长 $O(\frac{n}{\sqrt q})$ 最优秀，但是为了方便（防止除零），代码里面取了 $\sqrt n$ 作为块长。
- 更新一个 $x$ 的值的时候，假设其原本个数为 $c_x$，那么它对于 $c_x^2$ 的贡献是 $2c_x+1$。（代码里写的是添加后的个数所以是 $2c_x-1$）删除的时候同理。

块长取 $\sqrt n$ 的莫队的时间复杂度是 $O(n\sqrt n+q\sqrt n)$，证明请去莫队模板。空间复杂度显然 $O(n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;

const int N = 1e5 + 5;
const int MOD = 998244353;
int T, n, q, a[N], len[N], ans[N], blk[N], buc[N], cnt, L = 1, R = 0;
struct Query { int l, r, id; } w[N];

int qpow(int x, int b = MOD - 2) {
    int res = 1;
    for(; b; b >>= 1, x = x * x % MOD) if(b & 1) res = res * x % MOD;
    return res;
}

bool cmp(Query a, Query b) {
	if(blk[a.l] != blk[b.l]) return blk[a.l] < blk[b.l];
	else return (blk[a.l] & 1) ? a.r < b.r : a.r > b.r;
}

void add(int x) { buc[x] ++ , cnt += buc[x] * 2 - 1; }
void del(int x) { buc[x] -- , cnt -= buc[x] * 2 + 1; }
void moveto(int l, int r) {
	while(L < l) del(a[L]), L ++ ;
    while(L > l) L -- , add(a[L]);
    while(R < r) R ++ , add(a[R]);
    while(R > r) del(a[R]), R -- ;
}

signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> T;
	while(T -- ) {
		cin >> n >> q;
		for(int i = 1; i <= n; i ++ ) cin >> a[i];
		for(int i = 1; i <= q; i ++ ) {
			cin >> w[i].l >> w[i].r;
			w[i].id = i;
			len[i] = w[i].r - w[i].l + 1;
		}
        L = 1, R = 0, cnt = 0;
        for(int i = 1; i <= n; i ++ ) buc[i] = 0;
		for(int i = 1; i <= n; i ++ ) blk[i] = i / sqrt(n);
		sort(w + 1, w + q + 1, cmp);
		for(int i = 1; i <= q; i ++ ) {
			moveto(w[i].l, w[i].r);
			ans[w[i].id] = cnt;
		}
        for(int i = 1; i <= q; i ++ )
            cout << (len[i] - ans[i] % MOD * qpow(len[i]) % MOD + MOD + 1) % MOD << endl; 
	}
	return 0; 
}
```
