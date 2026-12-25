### 题目大意
有 $n$ 栋摩天大楼，第 $i$ 栋高度为 $a_i$。进行 $q$ 次单点修改，每次修改后需要计算：

$$ \sum_{i = 1}^n \sum_{j = i+1}^n f(i,j)  $$

其中 $f(i,j)$ 表示是否存在分割点 $k$ ($i \le k < j$) 使得区间 $[i,k]$ 和 $[k+1,j]$ 的 mex 值不同。

### 题目转化
通过手算发现，$f(i,j) = 1$ 当且仅当区间 $[i,j]$ 满足以下两个条件之一：

1. 存在端点不为1（即 $a_i \neq 1$ 或 $a_j \neq 1$）。

2. 两边都是1且中间有2（即 $a_i = a_j = 1$ 且在 $(i,j)$ 范围内至少有一个 $2$）。

因此，我们可以计算：

总区间数：$S = \frac{n \times (n-1)}{2}$。

非法区间数 = 不含 $1$ 的区间数 + 双端 $1$ 的区间数（两端为 $1$ 且中间无 $2$）。

答案 = $S$ - 非法区间数。

区间合并维护答案并且有修改，我们自然会想到**线段树**。
### 详说线段树
我们要统计满足条件的区间。

我们要维护以下信息：

`pre0 suf0`：前缀/后缀连续非 $1$ 的长度。

`cnt0`：整个区间是否都不含 $1$。

`ans0`：区间内不含 $1$ 子区间数（即第一种区间）。

`pre1 suf1`：前缀/后缀连续无 $2$ 段中 $1$ 的个数。

`cnt1`：整个区间是否都没有 $2$。

`ans1`：区间内双端 $1$ 子区间数（即第二种区间）。

我们就可以~~十分容易地~~写出以下答案合并代码：
::::info[code：]
```cpp
node operator+(const node &B)const {
	node C;
	C.len = len + B.len;
	
	C.pre0 = pre0;
	C.suf0 = B.suf0;
	C.cnt0 = cnt0 && B.cnt0;
	if (cnt0) C.pre0 += B.pre0;
	if (B.cnt0) C.suf0 += suf0;
	C.ans0 = ans0 + B.ans0 - suf0*(suf0 - 1ll) / 2 - B.pre0*(B.pre0 - 1ll) / 2 + (suf0 + B.pre0) * (suf0 + B.pre0 - 1ll) / 2;
	
	C.pre1 = pre1;
	C.suf1 = B.suf1;
	C.cnt1 = cnt1 && B.cnt1;
	if (cnt1) C.pre1 += B.pre1;
	if (B.cnt1) C.suf1 += suf1;
	C.ans1 = ans1 + B.ans1 - suf1*(suf1 - 1ll) / 2 - B.pre1*(B.pre1 - 1ll) / 2 + (suf1 + B.pre1) * (suf1 + B.pre1 - 1ll) / 2;
	
	return C;
}
```
::::

这里我们用容斥将重复的部分减去了。

### 话说修改
直接单点修改即可。

::::success[AC code:]
```cpp
#include<bits/stdc++.h>
#define ls ((fa<<1))
#define rs ((fa<<1)|1)
#define mid ((l+r>>1))
using namespace std;
const int N = 1e6+5;
int n, q, a[N];
long long s;

struct node {
	int pre0, suf0, cnt0, pre1, suf1, cnt2, len;
	long long ans0, ans1;

	node operator+(const node &B)const {
		node C;
		C.len = len + B.len;

		C.pre0 = pre0;
		C.suf0 = B.suf0;
		C.cnt0 = cnt0 && B.cnt0;
		if (cnt0) C.pre0 += B.pre0;
		if (B.cnt0) C.suf0 += suf0;
		C.ans0 = ans0 + B.ans0 - suf0*(suf0 - 1ll) / 2 - B.pre0*(B.pre0 - 1ll) / 2 + (suf0 + B.pre0) * (suf0 + B.pre0 - 1ll) / 2;

		C.pre1 = pre1;
		C.suf1 = B.suf1;
		C.cnt2 = cnt2 && B.cnt2;
		if (cnt2) C.pre1 += B.pre1;
		if (B.cnt2) C.suf1 += suf1;
		C.ans1 = ans1 + B.ans1 - suf1*(suf1 - 1ll) / 2 - B.pre1*(B.pre1 - 1ll) / 2 + (suf1 + B.pre1) * (suf1 + B.pre1 - 1ll) / 2;

		return C;
	}
} t[N << 2];

void build(int fa, int l, int r) {
	if (l == r) {
		int v = a[l];
		t[fa] = {v != 1, v != 1, v != 1, v != 2 ? v == 1 : 0, v != 2 ? v == 1 : 0, v != 2, 1, 0, 0};
		return;
	}
	build(ls, l, mid);
	build(rs, mid + 1, r);
	t[fa] = t[ls] + t[rs];
}

void change(int fa, int l, int r, int c, int x) {
	if (l == r) {
		a[l] = x;
		t[fa] = {x != 1, x != 1, x != 1, x != 2 ? x == 1 : 0, x != 2 ? x == 1 : 0, x != 2, 1, 0, 0};
		return;
	}
	if (c <= mid) change(ls, l, mid, c, x);
	else change(rs, mid + 1, r, c, x);
	t[fa] = t[ls] + t[rs];
}

int main() {
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	s = 1ll * n * (n - 1) / 2;
	build(1, 1, n);
	while (q--) {
		int x, v;
		cin >> x >> v;
		change(1, 1, n, x, v);
		cout << s - t[1].ans0 - t[1].ans1 << "\n";
	}
	return 0;
}
```
::::
