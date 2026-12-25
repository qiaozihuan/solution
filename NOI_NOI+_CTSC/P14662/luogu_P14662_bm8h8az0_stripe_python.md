# 1. 题意

对于**无向简单连通图** $G=(V,E)$，设

$$
f(u)=\bigoplus_{(u,v) \in E} v
$$

给定正整数 $n$，要求构造一个**无向简单连通图** $G=(V,E)$，使得 $V=\{1,2,3,\cdots,n\}$ 且 $f(u)$ 全相等。给出方案或报告无解。

# 2. 分析

首先特判 $n=1$。

::::info[定理 1]{open}
设 $k \in \mathbb{N}^+$，则 $n=2^k$ 时无解。

:::success[证明]
考虑节点 $n$ 的最高二进制位为 $1$，且仅有节点 $n$ 的该位为 $1$。

则对于 $f(n)$，该位必然为 $0$。又因为图为连通图，所以总存在一个节点 $u \in [1,n)$，$(u,n) \in E$，此时 $f(u)$ 的该位必然为 $1$，则 $f(u ) \ne f(n)$。
:::
::::

接下来的构造需要注意到 [P3908](https://www.luogu.com.cn/problem/P3908) 的结论：

::::info[定理 2]{open}
$$
S(n)=\bigoplus_{i=1}^n i=\left\{\begin{matrix}
 n &  n \equiv 0 \pmod 4 \\
 1 &  n \equiv 1 \pmod 4 \\
 n+1 &  n \equiv 2 \pmod 4 \\
 0 &n \equiv 3 \pmod 4 
\end{matrix}\right.
$$

:::success[证明]
设 $k \in \mathbb{N^+}$。显然 $n=1,2,3,4$ 时 $S(n)$ 符合规律，用数学归纳法证明：

- 当 $n=4k$ 时，$S(n)=S(4k)=S(4k-1) \oplus 4k= 0 \oplus 4k=4k=n$。
- 当 $n=4k+1$ 时，$S(n)=S(4k+1)=S(4k) \oplus (4k+1)=4k \oplus (4k+1)=1$。
- 当 $n=4k+2$ 时，$S(n)=S(4k+2)=S(4k+1) \oplus (4k+2)=1 \oplus (4k+2)=1+4k+2=4k+3=n+1$。
- 当 $n=4k+3$ 时，$S(n)=S(4k+3)=S(4k+2)\oplus(4k+3)=(4k+3)\oplus(4k+3)=0$。

证毕。
:::
::::

判掉 $n=2^k$ 后，接下来按 $n \bmod 4$ 分类讨论。

## 2.1 $n \equiv 3 \pmod 4$

构造一个以 $n$ 为根的菊花图。

::::success[正确性]{open}
- $f(n)=S(n-1)=n-1+1=n$。
- $\forall i \in [1,n),f(i)=n$。
::::

边数为 $n-1$。最优性显然。

## 2.2 $n \equiv 2 \pmod 4$

分为三组 $A=\{1,n\},B=\{2,n-1\},C=\{3,4,\cdots,n-2\}$。组内的点相互之间不连边，组与组之间两两连边。

::::success[正确性]{open}
- $A$ 集合的编号异或和 $a=1 \oplus n=n+1$。
- $B$ 集合的编号异或和 $a=2 \oplus (n-1)=n+1$。
- $C$ 集合的编号异或和 $c=S(n-2) \oplus 1 \oplus 2=(n-2) \oplus 1 \oplus 2 = n+1$。
- 因此 $a=b=c$。取补图显然成立。
::::

边数为 $2 \times 2 +2(n-4)+2(n-4)=4n-12$。

## 2.3 $n \equiv 1 \pmod 4$

依旧存在分组做法 $A=\{1\},B=\{2,3\},C=\{4,5,\cdots,n\}$，边数 $1\times 2+1 \times (n-3)+2\times (n-3)=3n-7$，不是最优解。

更优构造来自[这篇题解](https://www.luogu.com.cn/article/qdzgapy0)。取若干段区间 $A_i=[4i-6,4i-3]$，约定 $A_1=\{1\}$。对于区间 $A_i=\{4i-6,4i-5,4i-4,4i-3\}$ 内部连边 $(4i-6,4i-4),(4i-6,4i-3),(4i-5,4i-4),(4i-5,4i-3)$。

对于 $A_1$，将 $i=2,3,\cdots,n$ 都连边 $(i,1)$。

::::success[正确性]{open}
- $f(1)=S(n) \oplus 1=1 \oplus 1 =0$。
- $f(4i-5)=f(4i-6)=(4i-4) \oplus (4i-3) \oplus 1=(4i-4) \oplus (4i-4)=0$。
- $f(4i-3)=f(4i-4)=(4i-6) \oplus (4i-5) \oplus 1=(4i-6) \oplus (4i-6)=0$。
::::

边数为 $n-1+4 \times \dfrac{n-1}{4}=2n-2$。

## 2.4 $n \equiv 0 \pmod 4$

分为三组 $A=\{n\},B=\{\operatorname{lowbit}(n),n-\operatorname{lowbit}(n)\},C=V \backslash A \backslash B$。组内的点相互之间不连边，组与组之间两两连边。

::::success[正确性]{open}
- $A$ 集合的编号异或和 $a=1$。
- $B$ 集合的编号异或和 $a=\operatorname{lowbit}(n) \oplus (n-\operatorname{lowbit}(n))=1$。
- $C$ 集合的编号异或和 $c=S(n) \oplus a \oplus b=S(n)=1$。
- 因此 $a=b=c$。取补图显然成立。
::::

边数为 $1\times 2+1 \times (n-3)+2\times (n-3)=3n-7$。

# 3. 代码

```cpp
const int N = 105;
int n;
vector<pair<int, int>> vec;
void A(int u, int v) {vec.emplace_back(u, v);}
void E() {
	cout << vec.size() << '\n';
	for (const auto& e : vec) cout << e << '\n';
}
void P(vector<int> a, vector<int> b, vector<int> c) {
	for (int i : a) for (int j : b) A(i, j);
	for (int i : b) for (int j : c) A(i, j);
	for (int i : a) for (int j : c) A(i, j);
}

void _main() {
	cin >> n;
	if (n == 1) return cout << 0 << '\n', void();
	if ((1 << lg(n)) == n) return cout << -1 << '\n', void();
	vec.clear();
	switch (n & 3) {
	case 0: {
		vector<int> c;
		for (int i = 1; i < n; i++) {
			if (i != lowbit(n) && i != n - lowbit(n)) c.emplace_back(i);
		}
		P({n}, {lowbit(n), n - lowbit(n)}, c);
		break;
	}
	case 1: {
//		vector<int> c;
//		for (int i = 4; i <= n; i++) c.emplace_back(i);
//		P({1}, {2, 3}, c);
		for (int i = 2; i <= n; i += 4) A(i, i + 2), A(i, i + 3), A(i + 1, i + 2), A(i + 1, i + 3);
		for (int i = 2; i <= n; i++) A(1, i);
		break;
	}
	case 2: {
		vector<int> c;
		for (int i = 3; i < n - 1; i++) c.emplace_back(i);
		P({1, n}, {2, n - 1}, c);
		break;
	}
	case 3: 
		for (int i = 1; i < n; i++) A(i, n);
		break;
	} E();
}
```

# 4. 关于最优性

我尝试证明以上构造使得边数最小化，或者给出更优构造，但都没有思路。

求助各位大手子如何证明，或者给出更优方案。
