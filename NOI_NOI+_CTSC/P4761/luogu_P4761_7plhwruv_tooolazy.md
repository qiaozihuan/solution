**能不能再给力点？能不能再给力点？能不能再给力点？**

下面尝试把 $3$ 个串换成 $n$ 个串，来看看我们能够做到什么复杂度。

> 参考数据范围：$T\le 100,n\le 100$，字符串总长 $L\le 2\times 10^3$。

---

串的数量增加的时候直接讨论本位的相对大小关系将会变得成本高昂（小于或等于，$O(2^n)$）且不可接受。

实际上发现小于号最多只有 $26$ 个，换句话说我们可以枚举每个段是什么字符，做一个区间 dp。

设 $f(p,l,r)$ 表示只考虑区间 $[l,r]$ 的串，并且不考虑其前 $p$ 位字符（钦定其相同），后面有多少种填法。

转移的时候借助一个中转数组 $g(l,r,c)$ 表示区间 $[l,r]$ 并且最后一个串的 $p+1$ 位字符 $\le c$（即已经考虑了 $c$ 个小于号/已经分了 $c$ 段），枚举新增段的长度：

$$
g(l,r,c)=\sum_t g(l,r-t,c-1)\cdot f_p(r-t+1,t)\cdot\prod_{i=r-t+1}^r\Big[s_i[p+1]=c\lor s_i[p+1]=\texttt{?}\Big]
$$

后面那个艾弗森括号的乘积就是判定区间内的字符串第 $p+1$ 位能否都填入 $c$。

区间 dp 复杂度目测 $O(n^3\cdot|\Sigma|)$，所以复杂度是 $O(n^3L\cdot|\Sigma|)$，很爆炸？？

非也。确定了 $p$ 之后有效状态只必须满足区间内字符串长度全都 $\ge p$，这支持我们得到更紧的上界分析。

设有 $a_p$ 个字符串长度 $\ge p$，则处理单点 $p$ 的时间复杂度最劣不超过 $O(a_p^3\cdot|\Sigma|)$，于是可以写出：

$$
O\left(|\Sigma|\sum_{p}a_p^3\right)\le O\left(|\Sigma|\sum_pn^2a_p\right)=O(n^2L\cdot|\Sigma|)
$$

上面使用到的放缩为 $a_p\le n$ 和 $\sum a_p=L$，这都是显然的。

---

然后你就可以拿着这个算法水掉 qoj3220 和 abc292g。至于本题其实也是可以的，但是比起其它解法我们可能会需要一些循环展开，毕竟 $9\times 26$ 在常数这一方面可能会比较突出（艹

这也给了我们一些思路的启发，比如说分界点这种东西既可以从串数量小的角度考虑也可以从字符集小的角度考虑。然后粘一个我改了半天的代码：

```c++
#include <iostream>
#include <cstring>
using namespace std;

typedef long long ll;
const int mod = 1e9 + 9;
int T, mxl;
#define reset(x) memset(x, 0, sizeof(x))
string s1, s2, s3;
ll f1, f2, f3, f12, f23, f13;
ll g1[27], g2[27], g3[27];
ll g12[27], g23[27], g13[27];
int l1, l2, l3, l12, l23, l13;
#define cch(i, p, c) (l##i >= p && (s##i[p] == 'a' + c - 1 || s##i[p] == '?'))

void input() {
	cin >> s1 >> s2 >> s3;
	l1 = s1.size(), s1 = ' ' + s1;
	l2 = s2.size(), s2 = ' ' + s2;
	l3 = s3.size(), s3 = ' ' + s3;
	l12 = min(l1, l2);
	l23 = min(l2, l3);
	l13 = min(l1, l23);
	f1 = f2 = f3 = 0;
	f12 = f23 = f13 = 0;
	mxl = max(max(l1, l2), l3);
}

int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	for (cin >> T; T --; ) {
		input();
		for (int p = mxl; p >= 0; p --) {
			reset(g1); g1[0] = l1 == p;
			reset(g2); g2[0] = l2 == p;
			reset(g3); g3[0] = l3 == p;
			reset(g12); reset(g23); reset(g13);
			for (int c = 1; c <= 26; c ++) {
				bool c1 = cch(1, p + 1, c);
				bool c2 = cch(2, p + 1, c);
				bool c3 = cch(3, p + 1, c);
				g1[c] = (g1[c - 1] + c1 * f1) % mod;
				g2[c] = (g2[c - 1] + c2 * f2) % mod;
				g3[c] = (g3[c - 1] + c3 * f3) % mod;
				g12[c] = (g12[c - 1] + c2 * g1[c - 1] * f2 + c1 * c2 * f12) % mod;
				g23[c] = (g23[c - 1] + c3 * g2[c - 1] * f3 + c2 * c3 * f23) % mod;
				g13[c] = (g13[c - 1] + c3 * g12[c - 1] * f3 + c2 * c3 * g1[c - 1] * f23 + c1 * c2 * c3 * f13) % mod;
			} f1 = g1[26], f2 = g2[26], f3 = g3[26];
			f12 = g12[26], f23 = g23[26], f13 = g13[26];
		} cout << f13 << '\n';
	} return 0;
}
```

它会在第一个点以 1.8s 的时间非常极限地跑过去...

> 其实这个数据范围本身就很迷吧，既没有说多测组数也没有说字符串总长，差评。
