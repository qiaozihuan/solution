~极为严谨的题解~？

## 分析题目

看到题目乐坏了，发现绝大部分情况都是拆开来乘比合起来异或好，~要飘起来了~。

:::info[二元前置引理：对于整数 $a > 1$，$b > 1$，有 $ab - a - b \geq 0$]

$ab - a - b = (a - 1)(b - 1) - 1 \geq 1 \times 1 - 1 = 0$。

:::

:::info[三元前置引理：对于整数 $a > 1$，$b > 1$，$c > 1$，有 $abc - a - b - c \geq 0$]

套用两次**二元前置引理**即可。

$abc \geq a + bc \geq a + b + c$。

故 $abc - a - b - c \geq 0$。

:::

通过这两个小小前置引理，我们就可以进行更进一步的推导了。

:::info[同一组内，最多只有一个大于 $1$ 的数]

采用反证法，假如存在一组中有至少两个大于 $1$ 的数，我们将证明，一定可以调整为一个不劣的，且满足引理的形式。

设这一组内所有不超过 $1$ 的数的异或和为 $a \leq 1$；我们任取一个大于 $1$ 的数，设为 $x > 1$，并令其它所有大于 $1$ 的数的异或和为 $z$（注意，$z$ 可能不超过 $1$）；再令其它所有组的乘积为 $Mul$。

### $z > 1$
 
保持当前形态的价值 $S1 = (a \oplus z \oplus x)Mul$。
 
将 $x$ 分离出去的价值 $S2 = x(a \oplus z)Mul$。

$$ \begin{align*}
S2 - S1= \; &x(a \oplus z)Mul - (a \oplus z \oplus x)Mul \\
\geq \; &x(a \oplus z)Mul - (a \oplus z + x)Mul \\
= \; &Mul(x(a \oplus z) - x - (a \oplus z))
\end{align*} $$
 
因为 $a \leq 1$ 且 $z > 1$，所以 $a \oplus z > 1$。
 
又因为 $x > 1$，结合**二元前置引理**，有 $x(a \oplus z) - x - (a \oplus z) \geq 0$。
 
故 $S2 - S1 \geq 0$，即将 $x$ 分离出去一定不劣。

### $z \leq 1$

此时 $z$ 至少由两个数组成。

我们再从 $z$ 中提取出来一个 $y > 1$，并令 $z$ 中剩下的数的异或和为 $Z = z \oplus y$，显然一定有 $Z > 1$，我们考虑将 $x$ 和 $y$ 一起分离。

保持当前形态的价值 $S1 = (a \oplus Z \oplus x \oplus y)Mul$。

将 $x$，$y$ 分离出去的价值 $S2 = xy(a \oplus Z)Mul$。

$$ \begin{align*}
S2 - S1= \; &xy(a \oplus Z)Mul - (a \oplus Z \oplus x \oplus y)Mul \\
\geq \; &xy(a \oplus Z)Mul - (a \oplus Z + x + y)Mul \\
= \; &Mul(xy(a \oplus z) - x - y - (a \oplus Z))
\end{align*} $$

因为 $a \leq 1$ 且 $Z > 1$，所以 $a \oplus Z > 1$。

又因为 $x > 1$，$y > 1$，结合**三元前置引理**，有 $xy(a \oplus z) - x - y - (a \oplus Z) \geq 0$。

故 $S2 - S1 \geq 0$，即将 $x$ 和 $y$ 一同分离出去一定不劣。

:::

那么问题转化为：先将所有大于 $1$ 的数铺开，然后把 $1$ 和 $0$ 填进去，或者新开一组。

- $0$ 肯定不能单独一组，只能异或进去，价值没有变化。

  可以忽略。

- $1$ 的作用就是将一些非零偶数变为奇数（肯定不是把奇数变成偶数啊，帮倒忙了），多余的就单独一组乘。

  :::info[$1$ 异或的偶数越小，对答案的贡献越大]
  
  设将所有大于 $1$ 的数铺开的序列为 $oldM = \prod_{i=1}^{k1}{p_i} \times \prod_{i=1}^{k2}{q_i}$，满足所有 $p_i$ 为偶数，$q_i$ 为奇数。
  
  假设 $1$ 异或的数为 $p_{i0}$，则新的价值 $newM = \prod_{i=1}^{k1}{(p_i+[i = i0])} \times \prod_{i=1}^{k2}{q_i}$。
  
  贡献为 $newM-oldM=\frac {oldM}{p_i}$，显然 $p_i$ 越小越好。

  :::


## $\mathcal{O}(nq\log n)$

一个暴力就出来了，每次取出 $l$ 到 $r$ 的序列排序，然后从小到大贪心的把每个非零偶数加一。

## $\mathcal{O}{(n\log^2a_i)}$

如何优化？

设一个区间内 $1$ 的个数为 $k$，非零偶数的个数为 $h$。

那么答案就是前 $\min(k, h)$ 小的所有非零偶数加一后的乘积，乘以其它非零偶数的乘积，再乘以奇数的乘积。

这种涉及到区间前几小的统计，不难想到主席树。

可持久化线段树上，维护一下区间内偶数的个数，再维护一下所有偶数加一和不加一的乘积即可。

还有一个 $\log$，是主席树查询最后求逆元的，好吧还是 TLE。

## $\mathcal{O}{(n\log a_i)}$

也是受 oyoham 大佬的启发。

如何避免多次求逆元？

用分数统计不就行了。

## $a_i \leq 2^{30}$

~真搞不懂为什么要设计这么一个点~。

:::warning[建议]

可以不用继续往下看，先直接写一份代码提交，如果在 $a_i \leq 2^{30}$ 的点挂了，造个数据思考一下这个点会卡什么，为什么挂了，再面向错误调试，更有价值和思考深度。

:::

第一个细节就是 $a_i$ 读入之后不能直接取模，否则奇偶性什么就混了。

第二个就是统计前缀乘法时，由于可能 $a_i=mod$，乘积为 $0$，那么用类似 $\frac {mul_r}{mul_{l-1}}$ 时就会出现零除零的错误，其中 $mul$ 为乘法前缀和。

举一个例子，$\{0, 3, 1\}$ 在计算 $a_2$ 到 $a_3$ 的乘积时，会出现 $mul_3=mul_1=0$，出错。

这个错误在计算奇数之积，以及主席树中两个可持久化树根相除中都会碰到。

我们可以通过前缀和记录区间内 $a_i=mod$ 的个数，然后 $mul$ 只统计非 $0$ 的乘法前缀和，特判是否存在 $a_i=mod$ 就行了。

特判一下全 $0$ 哦。

## What you want to see.

哇去，写完瞬间不飘了。

:::success[AC code]
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 5e5+5, mod = 998244353;
int n, a[N], jimul[N], q, cnt1[N], cntou[N], cntmod[N], X, nrt[N], mrt[N];
long long sum[N];

int qpow(int a, int b) {
	int mul = 1;
	for (; b; b >>= 1, a = 1ll*a*a%mod)
		if (b&1) mul = 1ll*mul*a%mod;
	return mul;
}

pair<int, int> operator *(pair<int, int> a, pair<int, int> b) {
	return {1ll*a.first*b.first%mod, 1ll*a.second*b.second%mod};
}

const int S = 3e7+5;
struct SegmentTree {
	#define lson l, mid
	#define rson mid+1, r
	int mul[S], cnt[S], tot, cntmod[S], ls[S], rs[S];
	SegmentTree() {
		fill(mul, mul+30000001, 1);
	}
	void push_up(int p) {
		mul[p] = 1ll*mul[ls[p]]*mul[rs[p]]%mod;
		cnt[p] = cnt[ls[p]]+cnt[rs[p]];
		cntmod[p] = cntmod[ls[p]]+cntmod[rs[p]];
	}
	void update(int op, int &np, int l, int r, int pos) {
		if (!np) np = ++tot;
		if (l == r) {
			if (l == mod) cntmod[np] = cntmod[op]+1;
			else mul[np] = 1ll*mul[op]*l%mod;
			cnt[np] = cnt[op]+1;
			return ;
		}
		int mid = l+r>>1ll;
		if (pos <= mid) {
			update(ls[op], ls[np], lson, pos);
			rs[np] = rs[op];
		}
		else {
			update(rs[op], rs[np], rson, pos);
			ls[np] = ls[op];
		}
		push_up(np);
	}
	pair<int, int> lkmul(int p1, int p2, int l, int r, int k) {
		if (!k) return {1, 1};
		if (cnt[p1]-cnt[p2] <= k)
			return cntmod[p1]-cntmod[p2] ? make_pair(0, 1) : make_pair(mul[p1], mul[p2]);
		if (l == r)
			return {qpow(l, k), 1};
		int mid = l+r>>1;
		int lnum = min(k, cnt[ls[p1]]-cnt[ls[p2]]), rnum = k-lnum;
		return lkmul(ls[p1], ls[p2], lson, lnum)*lkmul(rs[p1], rs[p2], rson, rnum);
	}
	pair<int, int> rkmul(int p1, int p2, int l, int r, int k) {
		if (!k) return {1, 1};
		if (cnt[p1]-cnt[p2] <= k)
			return cntmod[p1]-cntmod[p2] ? make_pair(0, 1) : make_pair(mul[p1], mul[p2]);
		if (l == r)
			return {qpow(l, k), 1};
		int mid = l+r>>1;
		int rnum = min(k, cnt[rs[p1]]-cnt[rs[p2]]), lnum = k-rnum;
		return rkmul(ls[p1], ls[p2], lson, lnum)*rkmul(rs[p1], rs[p2], rson, rnum);
	}
}seg;

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	jimul[0] = 1;
	for (int i = 1; i <= n; ++i)
		cin >> a[i], X = max(X, a[i]+1);
	for (int i = 1; i <= n; ++i) {
		sum[i] = sum[i-1]+a[i];
		cntou[i] = cntou[i-1];
		cntmod[i] = cntmod[i-1];
		jimul[i] = jimul[i-1];
		cnt1[i] = cnt1[i-1]+(a[i] == 1);
		if (!a[i]) {
			nrt[i] = nrt[i-1];
			mrt[i] = mrt[i-1];
		}
		else if (a[i]&1) {
			if (a[i]%mod)
				jimul[i] = 1ll*jimul[i]*a[i]%mod;
			else cntmod[i]++;
			nrt[i] = nrt[i-1];
			mrt[i] = mrt[i-1];
		}
		else {
			cntou[i]++;
			seg.update(nrt[i-1], nrt[i], 0, X, a[i]);
			seg.update(mrt[i-1], mrt[i], 0, X, a[i]+1);
		}
	}
	while (q--) {
		int l, r; cin >> l >> r;
		if (sum[r]-sum[l-1] == 0) {
			cout << 0 << endl;
			continue;
		}
		int ans = cntmod[r]-cntmod[l-1] ? 0 : 1ll*jimul[r]*qpow(jimul[l-1], mod-2)%mod;
		int mcnt = min(cnt1[r]-cnt1[l-1], cntou[r]-cntou[l-1]);
		int ncnt = cntou[r]-cntou[l-1]-mcnt;
		auto [ax, ay] = seg.lkmul(mrt[r], mrt[l-1], 0, X, mcnt);
		auto [bx, by] = seg.rkmul(nrt[r], nrt[l-1], 0, X, ncnt);
		ans = 1ll*ans*ax%mod*bx%mod*qpow(ay, mod-2)%mod*qpow(by, mod-2)%mod;
		cout << ans << '\n';
	}
	return 0;
}
```

:::
