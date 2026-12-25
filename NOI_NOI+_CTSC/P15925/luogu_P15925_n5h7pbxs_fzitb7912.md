## 分析

将颜色分成 $3$ 类，分别是出现过 $0,1,2$ 次。记它们的数量分别为 $A,B,C$。

容斥，记 $G(x,y)$ 为钦定有 $x$ 对相邻位置是第 $1$ 类颜色且颜色相同，有 $y$ 对相邻位置是第 $2$ 类颜色且颜色相同的方案数。

那么答案为：$\sum\limits_{x\ge 0}^{}\sum\limits_{y\ge 0}^{} (-1)^{x+y}G(x,y)\frac{(2A-2x + B-y)!}{2^{A-x}}$。

定义 $g_i(x,y)$ 为考虑完位置 $[1,i]$ 的方案数。转移为：

1. $g_i(x,y)\gets g_{i-1}(x,y)$。
2. 若 $x_i=0,x_{i-1}=0$。$g_i(x+1,y)\gets g_{i-2}(x,y)\times (A - x)$。
3. 若 $x_i = 0,x_{i-1}\ne 0$ 或 $x_{i}\ne 0,x_{i-1}=0$ 且非 $0$ 的那个颜色是第 $2$ 类。$g_i(x,y+1)\gets g_{i-2}(x,y)$。

时间复杂度 $O(Tn^3)$。



## 代码

```cpp
const int N = 205, mod = 1e9 + 7;
int n, A, B, C;
int cnt[N], g[N][N][N];
int x[N];
int fac[N];

il void add(int &x, int y){ x = (x + y) % mod; }

il void solve(){ 
	n = rd;
	A = B = C = 0;
	fac[0] = 1;
	U(i, 1, 2 * n) fac[i] = fac[i - 1] * i % mod;
	U(i, 1, n) cnt[i] = 0;
	U(i, 1, 2 * n){
		x[i] = rd;
		if(x[i]) ++cnt[x[i]];
	}
	U(i, 1, n){
		if(cnt[i] == 0) ++A;
		if(cnt[i] == 1) ++B;
		if(cnt[i] == 2) ++C;
	}
	U(i, 0, 2 * n) U(x, 0, A) U(y, 0, B) g[i][x][y] = 0;
	g[0][0][0] = 1;
	U(i, 1, 2 * n){
		U(x, 0, A) U(y, 0, B) add(g[i][x][y], g[i - 1][x][y]);
		if(x[i] == 0 && x[i - 1] == 0 && i >= 2){
			U(x, 0, A) U(y, 0, B) add(g[i][x + 1][y], g[i - 2][x][y] * (A - x));
		}
		if(min(x[i], x[i - 1]) == 0 && max(x[i], x[i - 1]) > 0 && i >= 2 && cnt[max(x[i], x[i - 1])] == 1){
			U(x, 0, A) U(y, 0, B) add(g[i][x][y + 1], g[i - 2][x][y]);
		}
	}
	int res = 0;
	U(x, 0, A) U(y, 0, B){
		int G = g[2 * n][x][y];
		int D = (((x + y) & 1) ? mod - 1 : 1);
		D = D * qmi(qmi(2, (A - x), mod), mod - 2, mod) % mod;
		D = D * fac[2 * (A - x) + B - y] % mod;
		add(res, G * D % mod);
	}
	cout << res << "\n";
	return ;
}
```
