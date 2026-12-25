可以简单地做到 $\mathcal O(N^\varepsilon+T)$。下文均使用 0-index。

如果 $f_{11}=1$ 显然全为 $1$，有 $A_{x,y}=1$，$C_n=\dfrac{n(n+1)}2$。

对于 $0000$，只有左右两侧为 $1$，有 $A_{x,y}=[y=0\vee y=x]$，$C_n=2n-1$。

对于 $0010$，生成的塔长这样：
$$
1\\1\quad1\\1\quad0\quad1\\1\quad1\quad0\quad1\\1\quad0\quad1\quad0\quad1\\1\quad1\quad0\quad1\quad0\quad1\\1\quad0\quad1\quad0\quad1\quad0\quad1\\1\quad1\quad0\quad1\quad0\quad1\quad0\quad1
$$
有 $A_{x,y}=[y=0\vee2\mid(x-y)]$，$C_n=n+\displaystyle\sum_{k=1}^n\left\lfloor\dfrac k2\right\rfloor=n+\dfrac12\left(\dfrac{n(n+1)}{2}-\left\lceil\dfrac n2\right\rceil\right)$。

$0100$ 与其恰好对称；同时 $1010$ 与其完全一致，因为虽然两个 $0$ 碰一起可以变出一个 $1$ 但是这个世界根本不给他们机会。$1100$ 同理。

对于 $1000$，生成的塔长这样：
$$
1\\1\quad1\\1\quad0\quad1\\1\quad0\quad0\quad1\\1\quad0\quad1\quad0\quad1\\1\quad0\quad0\quad0\quad0\quad1\\1\quad0\quad1\quad1\quad1\quad0\quad1\\1\quad0\quad0\quad0\quad0\quad0\quad0\quad1
$$
有 $A_{x,y}=[y=0\vee y=x\vee(2\mid x\land y>1\land y<x-1)]$，$C_n=2n-1+[n>4]\displaystyle\sum_{k=1}^{\lfloor(n-3)/2\rfloor}(2k-1)=2n-1+[n>4]\left\lfloor\dfrac{n-3}2\right\rfloor^2$。

对于 $1110$，生成的塔长这样：
$$
1\\1\quad1\\1\quad0\quad1\\1\quad1\quad1\quad1\\1\quad0\quad0\quad0\quad1\\1\quad1\quad1\quad1\quad1\quad1\\1\quad0\quad0\quad0\quad0\quad0\quad1\\1\quad1\quad1\quad1\quad1\quad1\quad1\quad1
$$
有 $A_{x,y}=[y=0\vee y=x\vee 2\nmid x]$，$C_n=2n-1+[n>3]\displaystyle\sum_{k=1}^{\lfloor(n-2)/2\rfloor}2k=2n-1+[n>3]\left\lfloor\dfrac n2\right\rfloor\left(\left\lfloor\dfrac n2\right\rfloor-1\right)$。

最后就剩 $0110$，这是我们熟知的 Sierpinski 三角形，有 $A_{x,y}=[y\subseteq x]$，$C_n=\displaystyle\sum_{k=0}^{n-1}2^{|k|}$。

由于本题 $n$ 的范围很小，直接前缀和即可做到 $\mathcal O(N+T)$；采用类似数位 DP 的方式也可以做到 $\mathcal O(T\log N)$。

然后因为我不会数位 DP，对这种东西的理解基本上就是，把 $\le n$ 的数拆成 $\mathcal O(\text{len}\cdot|\Sigma|)$ 个形如“固定前缀 + 自由后缀”的形式，然后统计答案，在这个题上是一样的。

现在可以高低位分治，比如说设 $n=A2^L+B$，其中 $A,B\in[0,2^L)$，那么有：
$$
C_n=\sum_{k=0}^{A-1}2^{|k|}\sum_{i=0}^{2^L-1}2^{|i|}+2^{|A|}\sum_{i=0}^{B-1}2^{|i|}=3^LC_A+2^{|A|}C_B
$$
再分更多层也是可以的，也就能做到 $\mathcal O(N^\varepsilon+T)$。感觉其它的一些数位 DP 题也可能可以通过这个来优化多次询问的复杂度。

比如说完全独立（直接 $+$ 或 $\times$）的很容易搞，不完全独立（比如模式串出现次数）的大概也可以让预处理带一些 $\log$ 来让单次询问少一些 $\log$。

代码实现分了高贵的一层块。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 1e6 + 1;
int main() {
	ios::sync_with_stdio(0), cin.tie(0);
	array<int, N> c; array<long long, N> s;
	for (int i = 1; i < N; i++) c[i] = c[i >> 1] + (i & 1), s[i] = s[i - 1] + (1 << c[i - 1]);
	int T; cin >> T; while (T--) {
		string f; char o; cin >> f >> o;
		if (o == 'B') {
			int x, y; cin >> x >> y, x--, y--;
			if (f[3] == '1') cout << 1;
			else if (f == "0000") cout << (y == 0 || y == x);
			else if (f == "0010" || f == "1010") cout << (y == 0 || !(x - y & 1));
			else if (f == "0100" || f == "1100") cout << (y == x || !(y & 1));
			else if (f == "1000") cout << (y == 0 || y == x || !(x & 1) && y > 1 && y < x - 1);
			else if (f == "1110") cout << (y == 0 || y == x || (x & 1));
			else cout << ((x | y) == x);
		} else {
			long long n; cin >> n;
			if (f[3] == '1') cout << n * (n + 1) / 2;
			else if (f == "0000") cout << n * 2 - 1;
			else if (f == "0010" || f == "1010" || f == "0100" || f == "1100")
				cout << n + (n * (n + 1) / 2 - (n + 1) / 2) / 2;
			else if (f == "1000") cout << n * 2 - 1 + (n > 4 ? ((n - 3) / 2) * ((n - 3) / 2) : 0);
			else if (f == "1110") cout << n * 2 - 1 + (n > 3 ? (n / 2) * (n / 2 - 1) : 0);
			else cout << s[n];
		}
		cout << '\n';
	}
}
```
