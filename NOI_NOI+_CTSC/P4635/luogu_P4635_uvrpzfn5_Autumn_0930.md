很人类智慧的 DS 题。

孩子太懒了不想写 SGT，但是多数题解都没讲清楚”溢出次数“和询问之间的关系，读起来就挺需要一些高阶灵长能力的。

~~显然我没有。~~

---

尝试用**差分思想**将区修改为单修。

考虑到取模操作破坏线性，**把取模放到差分数组的定义里**。我们定义差分数组 $d[i]$ 满足：
$a[i] - a[i-1] \equiv d[i] \pmod{p}$，并且 $d[i] \in [0, p-1]$。
这等价于 $d[i] = (a[i] - a[i - 1] + p) \bmod p$。

通过递推可得，$a[i] \equiv \sum_{j=1}^i d[j] \pmod{p}$。由于 $a[i]$ 本身就在 $[0, p-1]$ 范围内，所以 $a[i] = \left( \sum_{j=1}^i d[j] \right) \bmod p$。

:::info[证明]
取模差分数组 $d[]$ 就是普通差分数组 $D[]$ 加减若干倍的 $p$。

由于 $a[]$ 也是取模的，这若干个 $p$ 在差分前加还是差分后加没有区别，反正最后都会被取模消去。
:::

---

处理 `operator1` (区间 $[l, r]$ 加 $c$)。

根据差分思想，这等价于：
$(d[l] + c) \bmod p \to d[l]$，
$(d[r + 1] - c + p) \bmod p \to d[r + 1]$。

---

处理 `operator2` (查询区间 $[l, r]$ 的相邻逆序对数量)。

考察 $a[i] > a[i + 1]$ 的等价条件。设 $S[i] = \sum_{j=1}^i d[j]$（不做取模），那么：
$a[i] = S[i] \bmod p$，
$a[i + 1] = (S[i] + d[i + 1]) \bmod p$。

不妨直接猜测其等价于 $a[i]$ 到 $a[i+1]$ 经历了取模的“溢出”。

:::info[证明]
必要性：**由于 $d[i + 1] \in [0, p - 1]$，唯一能让 $a[i + 1] < a[i]$ 的情况**是：
$S[i] \bmod p + d[i + 1] \ge p$。

充分性：若上述不等式成立，则 $a[i + 1] = S[i] \bmod p + d[i + 1] - p < a[i]$，显然成立。
:::

考虑设 $q_i = \lfloor \frac{S[i]}{p} \rfloor$，即 $S[i] = p \times q_i + a[i]$。

则有 $S[i + 1] = S[i] + d[i + 1] = p \times q_i + a[i] + d[i + 1]$。

若 $a[i] + d[i + 1] \ge p$，则：
$q_{i+1} = q_i + 1$ 且 $a[i + 1] = a[i] + d[i + 1] - p < a[i]$。

这恰好就是相邻逆序对的情况。所以有：
$[a[i] > a[i + 1]] = [q_{i+1} - q_i = 1]$。

---

到这里基本上就做完了，区间相邻逆序对数量（裂项相消）：
$\sum_{i=l}^{r-1} [a[i] > a[i + 1]] = \sum_{i=l}^{r-1} (q_{i+1} - q_i) = q_r - q_l$。

具体实现上，可以用树状数组维护 $d[i]$ 的不取模前缀和 $S[i]$。查询 $q_i$ 时，直接用 $S[i] / p$（整数除法）即可。

:::success[Code]
```
// noip2025 & ngoi 2026 rp++!!!
#include <bits/stdc++.h>
using namespace std;
#define LL long long // 不开longlong实测过1个点 \jk 
const int N = 1e5 + 5;
int n, m, p, d[N];
LL tr[N];
int lowbit(int x) {
	return x & (-x);
}
void modify(int x, int v) {
	if(d[x] + v >= p) v -= p;
	d[x] += v;
	while(x <= n) {
		tr[x] += v; //这里维护的是无取模的前缀和！！！ 
		x += lowbit(x);
	} 
}
LL query(int x) {
	LL res = 0;
	while(x) {
		res += tr[x];
		x -= lowbit(x);
	}
	return res;
}
int main() {
	scanf("%d %d %d", &n, &m, &p);
	int pre = 0;
	for(int i = 1; i <= n; i++) {
		int x;
		scanf("%d", &x);
		modify(i, (x - pre + p) % p);
		pre = x;
	}
	while(m--) {
		int op, l, r, c;
		scanf("%d %d %d", &op, &l, &r);
		if(op == 1) {
			scanf("%d", &c);
			c %= p;
			modify(l, c);
			modify(r + 1, p - c);
		}else printf("%d\n", query(r) / p - query(l) / p);
	}
	return 0;
}
```
:::

**NOIP 2025 (& NGOI 2026) rp++!!!**
