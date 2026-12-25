> 给出一个序列，支持区间加、区间取 $\max/\min$，求区间最大值。

由于有三种修改，考虑构造成三元组信息 $(a,b,c)$。现在来看看需要支持怎样的运算。

我们发现所有修改都是这样的形式：将一个数 $k$ 变成 $\min\{\max\{k+a,b\},c\}$。将加法放在内层的原因是它对 $\max$ 和 $\min$ 有分配律。

那么一个数 $k$ 先后运算上 $(a,b,c)$ 和 $(x,y,z)$ 两个信息之后，其得到的结果为 $\min\{\max\{\min\{\max\{k+a,b\},c\}+x,y\},z\}$。我们希望能够合并两个信息。

$\max$ 对 $\min$ 也是有分配律的，即 $\max\{\min\{A,B\},C\}=\min\{\max\{A,C\},\max\{B,C\}\}$。

::::info[证明]

分类讨论。

若 $\min\{A,B\}\ge C$，则有 $A\ge C$ 且 $B\ge C$。那么 $\operatorname{LHS}=\operatorname{RHS}=\min\{A,B\}$。

否则，不妨 $A<C$，则 $\operatorname{LHS}=C$，$\operatorname{RHS}=\min\{C,\max\{B,C\}\}=C$。

::::

运用分配律，有：

$$\begin{aligned}原式&=\min\{\max\{\min\{\max\{k+a,b\},c\}+x,y\},z\}\\&=\min\{\max\{k+a+x,b+x,y\},\max\{c+x,y\},z\}\\&=\min\{\max\{k+a+x,\max\{b+x,y\}\},\min\{\max\{c+x,y\},z\}\}\end{aligned}$$

我们发现，这相当于将 $k$ 与 $(a+x,\max\{b+x,y\},\min\{\max\{c+x,y\},z\})$ 这个三元组运算。因此考虑定义一种三元组运算：

$$(a,b,c)\otimes (x,y,z)=(a+x,\max\{b+x,y\},\min\{\max\{c+x,y\},z\})$$

观察第三元，如果我们令 $H_i=(*,*,h_i)$，那么一个修改 $(a,b,c)$ 就相当于 $H_i\leftarrow H_i\otimes (a,b,c)$。其中 $*$ 可以填任意数，因为只关心第三元。

接下来我们证明这样的三元组运算具有结合律，即：

$$(a,b,c)\otimes(x,y,z)\otimes(u,v,w)=(a,b,c)\otimes((x,y,z)\otimes(u,v,w))$$

::::info[证明]

先算出一些中间步骤：

$$(a,b,c)\otimes (x,y,z)=(a+x,\max\{b+x,y\},\min\{\max\{c+x,y\},z\})$$

$$(x,y,z)\otimes (u,v,w)=(x+u,\max\{y+u,v\},\min\{\max\{z+u,v\},w\})$$

$(a,b,c)\otimes (x,y,z)\otimes (u,v,w)$ 与 $(a,b,c)\otimes ((x,y,z)\otimes (u,v,w))$ 的第一维都是 $a+x+u$。

再来看第二维，分别是 $\max\{\max\{b+x,y\}+u,v\}$ 和 $\max\{b+x+u,\max\{y+u,v\}\}$。容易发现两个都等于 $\max\{b+x+u,y+u,v\}$。

最后看第三维。$(a,b,c)\otimes (x,y,z)\otimes (u,v,w)$ 的第三维是：

$$A=\min\{\max\{\min\{\max\{c+x,y\},z\}+u,v\},w\}$$

$(a,b,c)\otimes ((x,y,z)\otimes (u,v,w))$ 的第三维是：

$$\begin{aligned}B&=\min\{\max\{c+x+u,\max\{y+u,v\}\},\min\{\max\{z+u,v\},w\}\}\\&=\min\{\max\{c+x+u,y+u,v\},\max\{z+u,v\},w\}\end{aligned}$$

对 $A$ 使用加法对 $\max$ 和 $\min$ 的分配律以及 $\max$ 对 $\min$ 的分配律：

$$\begin{aligned}A&= \min\{\max\{\min\{\max\{c+x+u,y+u\},z+u\},v\},w\}\\&=\min\{\min\{\max\{c+x+u,y+u,v\},\max\{z+u,v\}\},w\}\\&=\min\{\max\{c+x+u,y+u,v\},\max\{z+u,v\},w\}\end{aligned}$$

可以发现 $A=B$。因此可以得到：

$$(a,b,c)\otimes(x,y,z)\otimes(u,v,w)=(a,b,c)\otimes((x,y,z)\otimes(u,v,w))$$

结合律证明完毕。

::::

有了结合律就可以处理信息与标记之间的合并。还要解决信息与信息之间的合并，于是再定义一种运算：

$$(a,b,c)\oplus (x,y,z)=(*,*,\max\{c,z\})$$

填 $*$ 的位置表示还未确定。

先从已经确定的那一维入手，我们希望 $\otimes$ 对 $\oplus$ 有分配律，即：

$$((a,b,c)\oplus (x,y,z))\otimes (u,v,w)=((a,b,c)\otimes (u,v,w))\oplus((x,y,z)\otimes (u,v,w))$$

左边的第三维是 $C=\min\{\max\{\max\{c,z\}+u,v\},w\}$。右边的第三维是：

$$D=\max\{\min\{\max\{c+u,v\},w\},\min\{\max\{z+u,v\},w\}\}$$

对 $D$ 使用运算之间的分配律：

$$\begin{aligned}D &= \max\{\min\{\max\{c+u,v\},w\},\min\{\max\{z+u,v\},w\}\}\\&=\min\{\max\{c+u,v,\min\{\max\{z+u,v\},w\}\},\max\{w,\min\{\max\{z+u,v\},w\}\}\}\\&=\min\{\min\{\max\{z+u,v,\max\{c+u,v\}\},\max\{c+u,v,w\}\},w\}\\&=\min\{\min\{\max\{c+u,z+u,v\},\max\{c+u,v,w\}\},w\}\\&=\min\{\max\{\max\{c,z\}+u,v\},\max\{c+u,v,w\},w\}\\&=\min\{\max\{\max\{c,z\}+u,v\},w\}\end{aligned}$$

所以第三维是有分配律的。

考虑第一维和第二维怎么构造。不妨第一维的运算是 $a\boxplus x$，那么要满足 $(a\boxplus x)+u=(a+u)\boxplus (x+u)$，就是要求一个运算使得 $+$ 对其有分配律，所以取 $a\boxplus x = \max\{a,x\}$ 即可。

同理，记第二维的运算是 $b\circ y$，要满足 $\max\{(b\circ y)+u,v\}=\max\{b+u,v\}\circ \max\{y+u,v\}$，也就是要求一个运算使得 $\max$ 对其有分配律，所以取 $b\circ y=\max\{b,y\}$ 即可。

因此，我们构造的信息之间的合并运算就是：

$$(a,b,c)\oplus (x,y,z)=(\max\{a,x\},\max\{b,y\},\max\{c,z\})$$

然后直接上线段树维护就好了。认为 $n,q$ 同阶，时间复杂度 $\mathcal{O}(n\log n)$，空间复杂度 $\mathcal{O}(n)$。

::::success[简洁的代码]
```cpp
#include <bits/stdc++.h>
using namespace std; const int N = 500005, I = 1.3e9;
int n, q, h[N];
struct D {
	int a, b, c; D(int d = 0, int e = -I, int f = I) { a = d; b = e; c = f; }
	D operator+(const D &_) const {
		return D(max(a, _.a), max(b, _.b), max(c, _.c));
	}
	D operator*(const D &_) const {
		return D(a + _.a, max(b + _.a, _.b), min(max(c + _.a, _.b), _.c));
	}
};
struct SEG {
	D s[N << 2], t[N << 2];
	int ls(int x) { return x << 1; } int rs(int x) { return x << 1 | 1; }
	void C(int x, D v) { s[x] = s[x] * v; t[x] = t[x] * v; }
	void P(int x) { C(ls(x), t[x]); C(rs(x), t[x]); t[x] = D(); }
	void B(int x, int l, int r) {
		if (l == r) return void(s[x] = D(0, 0, h[l])); int m = l + r >> 1;
		B(ls(x), l, m); B(rs(x), m + 1, r); s[x] = s[ls(x)] + s[rs(x)];
	}
	void U(int x, int l, int r, int ql, int qr, D v) {
		if (ql <= l && r <= qr) return C(x, v); int m = l + r >> 1; P(x);
		if (ql <= m) U(ls(x), l, m, ql, qr, v);
		if (qr > m) U(rs(x), m + 1, r, ql, qr, v); s[x] = s[ls(x)] + s[rs(x)];
	}
	D Q(int x, int l, int r, int ql, int qr) {
		if (ql <= l && r <= qr) return s[x]; int m = l + r >> 1; P(x);
		if (qr <= m) return Q(ls(x), l, m, ql, qr);
		if (ql > m) return Q(rs(x), m + 1, r, ql, qr);
		return Q(ls(x), l, m, ql, qr) + Q(rs(x), m + 1, r, ql, qr);
	}
} t;
int main() {
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0); cin >> n >> q;
	for (int i = 1; i <= n; ++i) cin >> h[i]; t.B(1, 1, n);
	for (int o, l, r, c; q--;) {
		cin >> o >> l >> r;
		if (o == 1) cin >> c, t.U(1, 1, n, l, r, D(c));
		else if (o == 2) cin >> c, t.U(1, 1, n, l, r, D(0, -I, c));
		else if (o == 3) cin >> c, t.U(1, 1, n, l, r, D(0, c));
		else cout << t.Q(1, 1, n, l, r).c << '\n';
	}
	return 0;
}
```
::::

事实上，**我们并不需要关心第一维和第二维信息与标记的运算是否有分配律**。不妨有一个信息 $(*,*,c)$ 与标记 $(x,y,z)$ 运算，由于 $*$ 取任意数，所以无论怎样构造第一维和第二维的运算，其得到的结果都是 $*$。

更进一步地，信息和标记也可以是不同种数据。本题中可以直接令信息为整数，标记为三元组。信息 $x$ 和标记 $(a,b,c)$ 的合并为 $x\leftarrow \min\{\max\{x+a,b\},c\}$。记信息与标记之间的运算为 $\circ$，上文已经证明过 $x\circ (a,b,c)\circ (u,v,w)=x\circ((a,b,c)\otimes (u,v,w))$，也就是结合律。同样也证明过信息和标记的运算对信息之间的运算有分配律。满足这两个条件，其实就可以上线段树维护了。

双半群理论还是，太深刻。
