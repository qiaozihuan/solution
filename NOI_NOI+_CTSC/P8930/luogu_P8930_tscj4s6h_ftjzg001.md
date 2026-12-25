# [P8930 「TERRA - OI R1」神，不惧死亡](https://www.luogu.com.cn/problem/P8930)

~~退役前的最后一篇题解，选在这个压迫感强烈的题目吧。~~

---

### 题目描述

我们定义 $cnt_p (p \in [x, y])$ 数组为数字 $p$ 在 $[l,r]$ 中出现的次数，其中 $l$ 和 $r$ 为数列 $a$ 的位置，$x$ 和 $y$ 为值域的下界与上界。

你可以选择在序列 $a$ 的 $[l,r]$ 中选择值域为 $[x,y]$ 的数进行消除，其中消除仅在同个数字间消除，即对于 $cnt_p \ge 2$ 的数可让其减少 $2$ 个，**若 $cnt_p$ 被减少至 $0$**，则将 $< p$ 的数的 $cnt$ 值减 $1$，游戏结束。（并不是每次消除都让 $cnt$ 值减 $1$）

你的目标是输出最优情况下序列最小值的最大值，若无法停止游戏或全部消除，则输出 $-1$。

---

### 解题思路

乍一看，题面有些晦涩难懂，那我们手推一组样例。

```
11 1
1 1 1 2 2 2 3 3 3 3 5
2 1 11 1 4
```

显然，若 $cnt_p \ge 3$，则将 $cnt_p$ 消至 $1$ 到 $2$ 的过程中是没有任何影响的。（由于 $cnt_p - 2 > 0$，不会触发结束条件）

所以原序列就被消成了这样：

```
1 2 3 3 5
```

此时仅能对 $3$ 进行消除，并同时对于 $1$ 和 $2$ 的个数减 $1$。

序列就变为：

```
5
```

因此答案输出 $5$。

通过归纳发现：

- 任何 $cnt > 2$ 的数都能被消成 $cnt = 1$ 或 $2$ 的数。（具体来说，若 $cnt \mod 2 = 1$， 则 $cnt$ 可消至 $1$，否则，$cnt$ 可消至 $2$）
- 在进行完第一步后，数列中仅剩下了 $cnt = 1$ 或 $2$ 的数，此时最优解是消除从小到大第一个 $cnt = 2$ 的数。

> 第二步的证明：
> 假设消除的不是最小的 $cnt_{x_1} = 2$ 的数 $x_1$，则最小的 $cnt_{x_2} = 2$ 的数 $x_2$ 变成了 $cnt_{x_2} = 1$，答案为 $x_2$，但消除的是最小的数的话，则 $x_2$ 也被消掉，答案一定大于 $x_2$，证毕。

因此，我们可以用[带修莫队](https://www.luogu.com.cn/problem/P1903)来实现区间的 $cnt$ 统计，然后套一个值域分块，统计 $[l,r]$ 区间内第一个 $cnt \mod 2 = 0$ 的数，并输出其后一个 $cnt > 0$ 的数。**（注意不是直接 $+1$！）**

然后，你就成功的水道了一道紫。

---

### AC code

[提交记录](https://www.luogu.com.cn/record/261223850)

```
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 1e5 + 10;
int n, m, a[N], op, l, r, p, q, block, bh, ti, cntb, ans[N];
int cnt[N], ls[N], rs[N];
int blockchecker[N], blockchecker2[N];
int pos[N];
int numblock;
struct ques {
	int l, r, bh, ti, fl, fr;
} f[N], c[N];
bool cmp(ques x, ques y) {
	if((x.l - 1) / block + 1 != (y.l - 1) / block + 1)
		return x.l < y.l;
	if((x.r - 1) / block + 1 != (y.r - 1) / block + 1)
		return x.r < y.r;
	return x.ti < y.ti;
}
void del(int x) {
	if(cnt[x] % 2 == 1 && cnt[x] != 1)
		blockchecker[pos[x]]++;
	if(cnt[x] % 2 == 0)
		blockchecker[pos[x]]--;
	cnt[x]--;
	if(cnt[x] == 0)
		blockchecker2[pos[x]]--;
}
void add(int x) {
	if(cnt[x] % 2 == 1)
		blockchecker[pos[x]]++;
	if(cnt[x] % 2 == 0 && cnt[x] != 0)
		blockchecker[pos[x]]--;
	cnt[x]++;
	if(cnt[x] == 1)
		blockchecker2[pos[x]]++;
}
void update(int x, int ti) {
	if(f[x].l <= c[ti].l && f[x].r >= c[ti].l) {
		del(a[c[ti].l]);
		add(a[c[ti].l] + c[ti].r);
	}
	a[c[ti].l] += c[ti].r;
	c[ti].r = -c[ti].r;
}
int find(int x, int r) {
	x++;
	if(x > n)
		return -1;
	if(pos[x] != pos[r]) {
		for(int i = x; i <= rs[pos[x]]; i++)
			if(cnt[i])
				return i;
		for(int i = pos[x] + 1; i < pos[r]; i++) {
			if(blockchecker2[i]) {
				for(int j = ls[i]; j <= rs[i]; j++)
					if(cnt[j])
						return j;
			}
		}
		for(int i = ls[pos[r]]; i <= r; i++)
			if(cnt[i])
				return i;
	}
	else {
		for(int i = x; i <= r; i++)
			if(cnt[i])
				return i;
	}
	return -1;
}
int solve(int l, int r) {
	if(pos[l] == pos[r]) {
		for(int i = l; i <= r; i++)
			if(cnt[i] % 2 == 0 && cnt[i] != 0)
				return find(i, r);
		return -1;
	}
	else {
		for(int i = l; i <= rs[pos[l]]; i++)
			if(cnt[i] % 2 == 0 && cnt[i] != 0)
				return find(i, r);
		for(int i = pos[l] + 1; i < pos[r]; i++) {
			if(blockchecker[i]) {
				for(int j = ls[i]; j <= rs[i]; j++)
					if(cnt[j] % 2 == 0 && cnt[j] != 0)
						return find(j, r);
			}
		}
		for(int i = ls[pos[r]]; i <= r; i++)
			if(cnt[i] % 2 == 0 && cnt[i] != 0)
				return find(i, r);
		return -1;
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> m;
	numblock = sqrt(n);
	for(int i = 1; i <= n; i++) {
		pos[i] = (i - 1) / numblock + 1;
		if(pos[i] != pos[i - 1])
			ls[++cntb] = i;
		rs[cntb] = i;
	}
	block = pow(n, 2 * 1.0 / 3);
	for(int i = 1; i <= n; i++)
		cin >> a[i];
	for(int i = 1; i <= m; i++) {
		cin >> op;
		if(op == 1) {
			cin >> l >> p;
			c[++ti].l = l;
			c[ti].r = p;
		}
		else {
			cin >> l >> r >> p >> q;
			f[++bh] = {l, r, bh, ti, p, q};
		}
	}
	sort(f + 1, f + bh + 1, cmp);
	int l = 1, r = 0, time = 0;
	for(int i = 1; i <= bh; i++) {
		while(l > f[i].l) add(a[--l]);
		while(r < f[i].r) add(a[++r]);
		while(l < f[i].l) del(a[l++]);
		while(r > f[i].r) del(a[r--]);
		while(time > f[i].ti) update(i, time--);
		while(time < f[i].ti) update(i, ++time);
		ans[f[i].bh] = solve(f[i].fl, f[i].fr);
	}
	for(int i = 1; i <= bh; i++)
		cout << ans[i] << '\n';
	return 0;
//问汝平生功业，黄州惠州儋州。
}
```

再见了，为期 $5$ 年的 OI 生涯。
