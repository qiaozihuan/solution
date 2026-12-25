细节 $\stackrel{AND}{与} \stackrel{OR}{或}\stackrel{XOR}{异或}$

---

## Subtask 1

注意到区间长度为奇数时，Maya 作为最后一个操作者总是能使最后一个数变成 0（$1\oplus1=0, 1\land0=0,0\lor0=0$）。

故 Vita 直接判负。

但是长度为一也是奇数，显然这个时候要看是不是那个数是不是 1。

## Subtask 2 & 3

简单模拟暴力，不多说。

## Subtask 4 & 5

注意到只有 $0\land0=0,0\lor0=0,0\oplus0=0$，所以作为 Vita 要尽量减少 0 的数量，Maya 则是要减少 1 的数量。

但是 Vita 最多一次只能减少一个 0，出现两个 1 相邻就只能减少一个 1，而 Maya 则是保底减少一个 1，出现两个 1 相邻能直接都删掉。

我们发现两个相邻的 1 必须由 Maya 操作一次变成一个 0，再由 Vita 操作一次删掉这个 0 才能彻底删掉，故两个相邻的 1 对局面无效。

于是考虑没有相邻的 1 的情况，这时两人删数的速度一样，于是如果 1 的数量比 0 多那么 Vita 就能赢。

简单手模一下，发现这种情况只能是 `1010...10100101...0101` 的情况（因为长度是偶数，所以不是 `101010...10101`），于是我们两两一组，那么出现的只能是 `10` 和 `01`，而且 `10` 要在 `01` 前面。

在加上 `11`，我们就能判断 Vita 是否必胜了。

## Subtask 6 & 7

现在考虑如何计数。

令 $dp_{i,0/1}$ 表示前 $i$ 位是否出现过 `01` 的方案数，$f(i, 0/1, 0/1)$ 表示第 $i$ 位为 $0/1$，$i + 1$ 位为 $0/1$ 是否可行，则：

$$\begin{alignedat}{3}
dp_{i,0} & = dp_{i - 2,0} * (f(i - 1, 1, 0) + f(i - 1, 1, 1)) \\
dp_{i,1} & = dp_{i-2, 0} * f(i - 1, 0, 1) + dp_{i - 2, 1} * (f(i - 1, 0, 1) + f(i - 1, 1, 1))\\
\end{alignedat}$$

而 $dp_{r-l+1,0}+dp_{r-l+1,1}$ 就是答案。

发现 $i$ 只跟 $i - 2$ 有关，于是考虑矩阵优化，通过神秘推式子得到：

$$
\begin{bmatrix}
dp_{i,0}  \\
dp_{i,1} 
\end{bmatrix}
=
\begin{bmatrix}
dp_{i-2,0}  \\
dp_{i-2,1} 
\end{bmatrix}
\begin{bmatrix}
f(i-1,1,0)+f(i-1,1,1) & 0  \\
f(i-1,0,1) & f(i-1,0,1)+f(i-1,1,1)
\end{bmatrix}$$

于是我们用线段树存储每一位的转移矩阵，由于是 $i - 2$，所以要分奇偶位开两个树，然后计算区间 $[l, r]$ 的时候根据 $l$ 的奇偶性查询这个区间的矩阵乘积即可。

由于 $dp_{0,0}=1,dp_{0,1}=0$，所以输出矩阵第一列的和即可。

注意：如果你的 $dp$ 是列向量，那么线段树合并的时候是右子树乘左子树，而行向量就不用，具体原因是因为我们把向量补成了一个完整的矩阵，而：

$$
\begin{bmatrix}
a & b  \\
c & d 
\end{bmatrix}
\begin{bmatrix}
1 & 0  \\
0 & 0
\end{bmatrix}
=
\begin{bmatrix}
a & 0  \\
c & 0
\end{bmatrix}$$

$$
\begin{bmatrix}
1 & 0  \\
0 & 0
\end{bmatrix}
\begin{bmatrix}
a & b  \\
c & d 
\end{bmatrix}
=
\begin{bmatrix}
a & b  \\
0 & 0
\end{bmatrix}$$

数学，很神奇吧（

---

code（列向量）

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define pb push_back
#define endl '\n'
using namespace std;

const int maxn = 2e5 + 10, inf = 1e18, mod = 998244353, rp = 42e8 + 3e7;
int a[maxn];
struct mat {
	int a[3][3];
    mat() { memset(a, 0, sizeof a); }
	mat operator + (const mat &b) {
		mat c;
		for (int i = 1; i <= 2; i++) 
			for (int j = 1; j <= 2; j++) 
				for (int k = 1; k <= 2; k++)
					(c.a[i][j] += a[i][k] * b.a[k][j]) %= mod;
		return c;
	} 
};
int c(int i, int o, int p) {
	return !((a[i] != 2 && a[i] != o) || (a[i + 1] != 2 && a[i + 1] != p));
}
struct seg {
	mat t[2][maxn << 2];
	#define ls x << 1
	#define rs ls | 1
	#define mid ((l + r) >> 1)
	void pushup(int op, int x) { t[op][x] = t[op][rs] + t[op][ls]; }
	void build(int op, int x, int l, int r) {
		if (l == r) {
            l = 2 * l - op;
			t[op][x].a[1][1] = c(l, 1, 1) + c(l, 1, 0), t[op][x].a[1][2] = 0, t[op][x].a[2][1] = c(l, 0, 1), t[op][x].a[2][2] = c(l, 1, 1) + c(l, 0, 1); 
			return;
		}
		build(op, ls, l, mid), build(op, rs, mid + 1, r);
		pushup(op, x);
	}
	mat qry(int op, int x, int l, int r, int ml, int mr) {
		if (ml <= l && r <= mr) return t[op][x];
		if (mr <= mid) return qry(op, ls, l, mid, ml, mr);
		if (mid < ml) return qry(op, rs, mid + 1, r, ml, mr);
		return qry(op, rs, mid + 1, r, ml, mr) + qry(op, ls, l, mid, ml, mr);
	}
} t;
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int n, q;
    cin >> n >> q;
    for (int i = 1; i <= n; i++) {
    	char c;
    	cin >> c;
    	if (c == '?') a[i] = 2;
    	else a[i] = c - '0';
	}
	t.build(0, 1, 1, (n - 1) / 2), t.build(1, 1, 1, n / 2);
    while (q--) {
        int l, r;
        cin >> l >> r;
        if ((r - l + 1) & 1) cout << (l == r && a[l] != 0) << endl;
        else {
            mat ans = t.qry(l & 1, 1, 1, (n - (l & 1 ^ 1)) / 2, (l + (l & 1)) / 2, (r + (l & 1)) / 2);
            cout << (ans.a[1][1] + ans.a[2][1]) % mod << endl;
        }
    }
    return 0;
}
```
---
我线段树只开了两倍空间过了（
