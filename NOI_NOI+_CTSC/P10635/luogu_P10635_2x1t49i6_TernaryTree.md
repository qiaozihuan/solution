深刻的构造题。01 翻转有一种套路是先构造方案，操作贡献对 $2$ 取模之后得到一种优的解。

我们发现对所有 $x=i,y=j$ 的点操作一次，恰好其他点不动，$(i,j)$ 翻转。假如我们要让最后全是 $0$，这相当于对那些一开始是 $1$ 的点所在行列操作次数 $+1$，最后对整个矩阵取模 $2$。

记录每行每列有多少个 $1$，计算即可，记得把最终为 $0$ 和 $1$ 的情况都算一遍。

```cpp
#define gc getchar

int n, ans;
int a[maxn][maxn], x[maxn], y[maxn];

void fake_main() {
	n = read(); 
	rep(i, 1, n) {
		rep(j, 1, n) if (a[i][j] = gc() - '0') ++x[i], ++y[j];
		gc();
	}
	rep(i, 1, n) rep(j, 1, n) ans += (a[i][j] + x[i] + y[j]) & 1;
	write(min(ans, n * n - ans));
}
```
