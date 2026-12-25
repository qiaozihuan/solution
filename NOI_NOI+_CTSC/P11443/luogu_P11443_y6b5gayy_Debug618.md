## 思路

对于数据不算很大（虽然这题数据并非不是很大）的 RMQ 问题，~~再根据观察题目标签~~可以想到莫队解决，于是就要考虑如何计算新加入一个点对答案的贡献。

显然无法使用 $O(n)$ 的暴力更新方式。由于是求 $\gcd$ 的积，可以将每个数质因数分解，然后求新加入的数每个质因子指数和已经加入每个数的这个质因子指数最小值，把它放在质因子的指数上乘起来。

形式化地，令 $p_i$ 表示第 $i$ 个质数，设 $h_i=\prod\limits_{j}p_j^{\alpha_{i,j}}$，若新加入的数为 $h_w$，当前维护了区间 $[l,r]$，则对答案的贡献为：
$$
\prod_{i=l}^r\prod_{j}p_j^{\min(\alpha_{w,j},\alpha_{i,j})}
$$

注意到每个质因子的贡献是独立的，于是可以对于每个质因子单独考虑。这时有一个简单的想法：假设当前在处理第 $i$ 个质数，记录 $p_i$ 的每个幂次在区间每个数质因数分解中出现的次数，假设枚举的幂次为 $j$，每次将出现次数乘上 $j$ 累加到 $\mathrm{sum}$，最终贡献为 $p_i^{\mathrm{sum}}$。

这样写看上去复杂度和常数都很大，事实确实如此。我们考虑最劣情况，即每个数都是 $2$ 的幂，那么最大都是 $2^{\lfloor\log\max h_i\rfloor}$，每次枚举都要 $\log$ 次，最后算贡献时每个质因子还需要一次快速幂，复杂度为 $O(kn\sqrt n\log n)$ 级别，其中 $k$ 为一个数的质因子个数，这里最大为 $6$。而即使不带常数也很容易超时。那么就没有办法了吗？

## 优化

~~注意到~~在对第 $i$ 个质数算贡献时，对于指数大于等于 $\alpha_{w,i}$ 的数贡献是一样的，于是可以利用 $p_i$ 的所有幂次出现次数减去指数小于 $\alpha_{w,i}$ 的出现次数，然后乘上 $\alpha_{w,i}$ 累加进从 $1$ 枚举到 $\alpha_{w,i}-1$ 算出的 $\mathrm{sum}$ 中，$p_i^{\mathrm{sum}}$ 即为最终贡献。

然而这样优化的效果微乎其微，如果你提交的话大概能荣获 45 pts 的好成绩。

::::info[如果你没有开 inline]

由于洛谷评测机给 g++ 开了一个神秘的编译选项 -fPIC，这导致即使开了 O2，编译器也不能自动内联函数，而是需要手动加上 inline。根据测试，把除主函数外的所有函数开上 inline，效率提升有 $-0.2$ 到 $3$ 倍左右。少量数据点会更慢可能是因为这些点函数调用次数太少。

::::

我尝试了许多优化方法，例如将枚举幂次的循环展开、加入快读快写等，但是这都无法解决问题。

实际上这种解法的效率瓶颈在每次更新时使用的快速幂上，这使得算法强制带上了 $k$ 的常数。如果将快速幂运算次数优化到很低，效率可能有些许提升？不管怎么样，先试试。

如何优化呢？经过搜索得到（或者也可以跑一遍质数筛），小于等于 $10^5$ 的质数有 $9592$ 个。于是可以尝试预处理出所有质数的 $1$ 到 $M$ 次幂，在指数小于等于 $M$ 时直接使用预处理的结果，$M$ 需要根据实际情况调整。然而，我无论怎么调还是会 TLE。

事实上，现在的优化对于快速幂的效率没有本质提升，如果数据稍大，几乎每次更新都能够造数据让指数大于能够接受的 $M$。

这时，~~又注意到~~对于 $p_i^j$，相当于 $(p_i^M)^{\lfloor\frac{j}{M}\rfloor}\cdot p_i^{j\bmod M}$，这样我们可以实打实优化每次快速幂。

具体地，依旧考虑最劣情况，当前区间最多有 $(10^5-1)\times 16$ 个质因子 $2$，忽略掉减一，即最多有 $1.6\times10^6$ 个 $2$，朴素快速幂需要 $21$ 次运算。而优化后，大约需要 $21-\log M$ 次运算。根据实际情况调整 $M$，可以做到大约 $1$ 到 $3$ 倍的效率提升。这里我取了 $M=2500$，已经能够通过此题，平均耗时 $15~\mathrm{s}$ 左右。

当然，这题还能卡。通过不断调整块长可以发现，块长取到 $\frac{6n}{5\sqrt{m}}$ 较优（当然也可能有更优的取法），对于较大的几个数据点能够优化 $10\%\sim20\%$。

::::info[题外话]

一开始想着把每个质数的 $2$ 的幂次方给预处理出来，来加速快速幂，确实有点用，连最后几个点都 $2.7~\mathrm{s}$ 多过了，然而神秘的 #6 一直 $>3.2~\mathrm{s}$，很怀疑测试点是否真的按 Subtask 顺序放，卡了三个多小时，战绩可查。

::::

这里给出仅带有快速幂优化的代码以供参考。

::::info[AC Code]

```cpp
#include <bits/stdc++.h>
using namespace std; 

const int N = 1e5 + 5, M = 2005, MOD = 998244353; 

struct Point { int x, y; }; 
struct Query { int l, r, id; } qs[N]; 

int a[N], mnp[N], prs[N], bars[N], cnts[N][20], ans[N], cntps[N]; 
long long pows[N][M], ipows[N][M]; 
bool isp[N]; 
vector<Point> b[N]; 

int pnum; 
long long ansv = 1; 

inline long long qpow (long long x, int y, int p = MOD) {
	long long res = 1; 
	while (y) {
		if (y & 1) (res *= x) %= p; 
		(x *= x) %= p; 
		y >>= 1; 
	}
	return res; 
}

inline void euler (int n) {
	for (int i = 2; i <= n; i++) isp[i] = true; 
    for (int i = 2; i <= n; i++) {
        if (isp[i]) prs[mnp[i] = ++pnum] = i; 
        for (int j = 1; j <= pnum; j++) {
			int x = prs[j]; 
            if (i * x > n) break; 
			mnp[i * x] = j; 
            isp[i * x] = false; 
            if (!(i % x)) break; 
        }
    }
	for (int i = 1; i <= pnum; i++) {
		int prime = prs[i], invp = qpow(prime, MOD - 2); 
		long long tmp = prime, inv = invp; 
		tmp = inv = pows[i][0] = ipows[i][0] = 1; 
		for (int j = 1; j < M; j++) {
			tmp = pows[i][j] = tmp * prime % MOD; 
			inv = ipows[i][j] = inv * invp % MOD; 
		}
	}
}

bool cmpf (const Query &x, const Query &y) {
	return bars[x.l] ^ bars[y.l] ? x.l < y.l : 
			bars[x.l] & 1 ? x.r < y.r : x.r > y.r; 
}

inline void add (int i) {
	for (auto [x, y] : b[i]) {
		int cnt = 0, sum = 0; 
		for (int j = 1; j < y; j++) {
			cnt += cnts[x][j]; 
			sum += cnts[x][j] * j; 
		}
		int tmp = sum + (cntps[x]++ - cnt) * y; 
		(ansv *= qpow(pows[x][M - 1], tmp / (M - 1)) * pows[x][tmp % (M - 1)] % MOD) %= MOD; 
		cnts[x][y]++; 
	}
}

inline void sub (int i) {
	for (auto [x, y] : b[i]) {
		cnts[x][y]--; 
		int cnt = 0, sum = 0; 
		for (int j = 1; j < y; j++) {
			cnt += cnts[x][j]; 
			sum += cnts[x][j] * j; 
		}
		int tmp = sum + (--cntps[x] - cnt) * y; 
		(ansv *= qpow(ipows[x][M - 1], tmp / (M - 1)) * ipows[x][tmp % (M - 1)] % MOD) %= MOD; 
	}
}

int main () {
	
	// freopen("std.in", "r", stdin); 
	// freopen("std.out", "w", stdout); 
	
	ios::sync_with_stdio(false); 
	cin.tie(nullptr); 
	
	int n, q, lenb, mx = 0; 
	cin >> n >> q; 
	lenb = max(1., n / sqrt(q)); 
	for (int i = 1, j = 0; i <= n; i++) {
		cin >> a[i]; 
		mx = max(mx, a[i]); 
		bars[i] = bars[i - 1]; 
		if (++j == lenb) j = 0, bars[i]++; 
	}
	euler(mx); 
	for (int i = 1; i <= n; i++) {
		int x = a[i]; 
		while (x > 1) {
			int ttmp = mnp[x], tmp = prs[ttmp], cnt = 0; 
			while (!(x % tmp)) cnt++, x /= tmp; 
			b[i].emplace_back(ttmp, cnt); 
		}
	}
	for (int i = 1; i <= q; i++) {
		cin >> qs[i].l >> qs[i].r; 
		qs[i].id = i; 
	}
	sort(qs + 1, qs + q + 1, cmpf); 
	for (int i = 1, l = 1, r = 0; i <= q; i++) {
		while (l > qs[i].l) add(--l); 
		while (r < qs[i].r) add(++r); 
		while (l < qs[i].l) sub(l++); 
		while (r > qs[i].r) sub(r--); 
		ans[qs[i].id] = ansv; 
	}
	for (int i = 1; i <= q; i++) cout << ans[i] << '\n'; 
	return 0; 
}

```

::::

结语：*为何此题数据如此之强？*~~！？强强？！~~
