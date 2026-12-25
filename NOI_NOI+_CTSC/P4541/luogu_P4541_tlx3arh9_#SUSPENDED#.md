退役选手偶尔回来口胡。

---

Sol：

显然，只有分割出来的长度是有用的。

我们可以想到这样一个 dp 解决 $n-1$ 个丝状物的问题，设 $f_{i,2}$ 表示当前考虑到第 $i$ 个丝状物是否有割断，有转移：$f_{i,0}=f_{i-1,1},f_{i,1}=f_{i-1,0}+f_{i-1,1}$。发现其实 $f_{i,1}$ 等价于斐波那契数列 $\text{fib}_i$，所以长度为 $i$ 一共构成的方案数 $c_i=\text{fib}_{i-1}$。

那么现在就相当于求一个序列分成若干段，每一段表示的数字为 $d_i$，求 $\text{fib}_{\sum{d_i}-1}$。首先考虑先套个矩快，求 $\sum{A\times M^{\sum{d_i}-2}}=A\times \sum{M^{\sum d_i}\times M^{-2}}$。观察到 $d_i$ 太大，考虑令 $j$ 表示 $i$ 在 $d$ 中是从低到高的第 $j+1$ 位，从高位到低位拆出 $d_i$ 的每一个位 $a_i$，那么要求的其实就是 $\sum{M^{\sum d_i}}=\sum\sum{M^{d_i}}=\sum\sum{M^{\sum{a_i\times {10^j}}}}=\sum\sum\sum(M^{10^j})^{a_i}$。考虑继续状态优化，设 $C_i$ 表示 $i$ 个细胞已经分好了上述东西的和，改变一下加入和的顺序，设 $g_j=M^{10^j}$，可以转移 $C_i=\sum{C_j}\times \sum {g_j^{a_i}}$，预处理 $10^j$ 和 $M^{10^j}$ 并且倒序枚举就可以做到 $O(n^2)$。

---

Main Code：

```cpp
...
#define int long long
const int N = 1005, P = 1e9 + 7;
int n, a[N];
string s;
struct Mat {
	int a[3][3];
	void clear() { memset(a, 0, sizeof(a)); }
	void init() { clear(); a[1][1] = a[2][2] = 1; }
	friend Mat operator + (Mat a, Mat b) {
		Mat c; c.clear();
		for(int i = 1; i <= 2; i++)
			for(int j = 1; j <= 2; j++)
				c.a[i][j] = (a.a[i][j] + b.a[i][j]) % P;
		return c;
	}
	friend Mat operator * (Mat a, Mat b) {
		Mat c; c.clear();
		for(int i = 1; i <= 2; i++)
			for(int j = 1; j <= 2; j++)
				for(int k = 1; k <= 2; k++)
					c.a[i][j] = (c.a[i][j] + a.a[i][k] * b.a[k][j]) % P;
		return c;
	}
	friend Mat operator ^ (Mat a, int b) {
		Mat c; c.init();
		for(; b; b >>= 1) {
			if(b & 1) c = c * a;
			a = a * a;
		}
		return c;
	}
} m[N], C[N], ff;

signed main() {

//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
	
	ios::sync_with_stdio(false);
	cin.tie(0);
	
	m[0].a[1][1] = 0, m[0].a[1][2] = m[0].a[2][1] = m[0].a[2][2] = 1;
	for(int i = 1; i <= N - 5; i++) m[i] = m[i - 1] ^ 10;
	m[N - 2].a[1][1] = P - 1, m[N - 2].a[1][2] = m[N - 2].a[2][1] = 1, m[N - 2].a[2][2] = 0;
	m[N - 1].a[1][1] = 0, m[N - 1].a[1][2] = 1;
	
	cin >> n >> s;
	for(int i = 0; i < n; i++) a[i + 1] = s[i] - '0';
	C[0].init();
	for(int i = 1; i <= n; i++) {
		ff.init();
		for(int j = i - 1; j >= 0; j--) ff = ff * (m[i - j - 1] ^ a[j + 1]), C[i] = C[i] + C[j] * ff;
	}
	C[n] = m[N - 1] * C[n] * m[N - 2] * m[N - 2];
	cout << C[n].a[1][2] << '\n';
...
```
