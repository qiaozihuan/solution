首先想断环为链，最后一次操作时一定是连续的 $n-1$ 个位置被占了，剩一个位置，期望花费 $\frac{n+1}{2}$。

枚举最后位置后，其他人一定不会经过这个点，否则就会被使用，因此在这个位置断环为链。

考虑在区间 DP 中继续应用这种思路，$F_{l,r}$ 表示区间 $[l,r]$ 内全部被使用了，并且没有向 $>r$ 的位置溢出的概率，$G_{l,r}$ 为满足上述条件下的期望花费。

依旧找到最后一个使用的位置 $k,l \leq k \leq r$，在此之前一定不会有人跨过了 $k$。

设 $[l,k)$ 中有 $a$ 个空位，$(k,r]$ 中有 $b$ 个空位，$len=r-l+1$，可以有方程：

$$F_{l,r} \leftarrow F_{l,k-1} \times F_{k+1,r} \times {a+b \choose a} \times \left( \frac{k-l}{len} \right) ^a \times \left( \frac{r-k}{len} \right) ^b \times \frac{k-l+1}{len}$$

即左右两侧各自选的概率，乘上把区间长度扩展到 $len$ 的概率，乘上最后一次操作的概率。

期望的转移是自然的，各个期望乘条件概率的总和即可。

这个方程对精度很不好啊，需要用 $\log$ 把乘法转化成加法。

另外要特判区间内全为 `X`。

时间复杂度 $\mathcal{O}(n^3)$，空间复杂度 $\mathcal{O}(n^2)$，$\log,\exp$ 的复杂度按 $\mathcal{O}(1)$ 算。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef double db;
const int MAXN = 200;
const db eps = 1e-10;
const int BUFSIZE = 1 << 20;
char ibuf[BUFSIZE], *p1 = ibuf, *p2 = ibuf;
char obuf[BUFSIZE], *p3 = obuf;

#define getc() (p1 == p2 && (p2 = (p1 = ibuf) + fread(ibuf, 1, BUFSIZE, stdin), p1 == p2) ? EOF : *p1++)
#define putc(x) (p3 - obuf < BUFSIZE ? (*p3++ = (x)) : (fwrite(obuf, 1, p3 - obuf, stdout), p3 = obuf, *p3++ = (x)))

inline void flush() {
    if (p3 != obuf) fwrite(obuf, 1, p3 - obuf, stdout);
}

inline int read() {
    int x = 0, w = 1;
    char c = getc();
    while (c < '0' || c > '9') {
        if (c == '-') w = -1;
        c = getc();
    }
    while (c >= '0' && c <= '9') {
        x = (x << 3) + (x << 1) + (c ^ 48);
        c = getc();
    }
    return x * w;
}

inline void write(int x) {
    if (x < 0) {
        putc('-');
        x = -x;
    }
    char stk[20];
    int top = 0;
    do {
        stk[top++] = x % 10 + '0';
        x /= 10;
    } while (x);
    while (top--) putc(stk[top]);
}

inline void read(char *s) {
    char c;
    while ((c = getc()) != EOF && (c == ' ' || c == '\n' || c == '\r'));
    if (c == EOF)
		return ;
    int cnt = 0;
    s[cnt++] = c;
    while ((c = getc()) != EOF && c != ' ' && c != '\n' && c != '\r')
        s[cnt++] = c;
    s[cnt] = '\0';
}

inline void write(const char *s) {
	for (int i = 0; s[i]; i++)
		putc(s[i]);
	putc('\n');
}

int n;
int m;
char s[MAXN * 2 + 1];
int sum[MAXN * 2 + 1];
db lg[MAXN + 1];
db fac[MAXN + 1];
db F[MAXN * 2 + 1][MAXN * 2 + 1];
db G[MAXN * 2 + 1][MAXN * 2 + 1];
db t[MAXN * 2 + 1];
db f, ans;

void slv(int tid) {
	read(s + 1);
	n = strlen(s + 1);
	for (int i = 1; i <= n; i++) {
		s[i] = s[i] == '.' ? 1 : 0;
		s[i + n] = s[i];
	}
	m = n << 1;
	for (int i = 1; i <= m; i++) {
		if (s[i]) {
			sum[i] = sum[i - 1] + 1;
			G[i][i] = n;
		} else {
			sum[i] = sum[i - 1];
			G[i][i] = 0;
		}
	}
	for (int l = m; l; l--) {
		for (int r = l + 1; r <= min(l + n - 2, m); r++) {
			F[l][r] = G[l][r] = 0;
			if (!(sum[r] - sum[l - 1]))
				continue;
			for (int k = l, a, b; k <= r; k++) {
				if (!s[k])
					continue;
				a = sum[k - 1] - sum[l - 1];
				b = sum[r] - sum[k];
				t[k] = exp(F[l][k - 1] + F[k + 1][r] + fac[a + b] - fac[a] - fac[b] + lg[k - l] * a + lg[r - k] * b + lg[k - l + 1] - lg[r - l + 1] * (a + b + 1));
				F[l][r] += t[k];
			}
			for (int k = l; k <= r; k++) {
				if (!s[k])
					continue;
				G[l][r] += (G[l][k - 1] + G[k + 1][r] + n - (k - l) / 2.) * t[k] / F[l][r];
			}
			F[l][r] = log(F[l][r]);
		}
	}
	ans = f = 0;
	for (int i = 1; i <= n; i++) {
		if (!s[i])
			continue;
		double g = exp(F[i + 1][i + n - 1]);
		ans += g * G[i + 1][i + n - 1];
		f += g;
	}
	if (f < eps)
		printf("Case #%d: 0.000000000000\n", tid);
	else
		printf("Case #%d: %.12lf\n", tid, ans / f + (n + 1) / 2.);
}

int main() {
	for (int i = 1; i <= MAXN; i++) {
		lg[i] = log(i);
		fac[i] = fac[i - 1] + lg[i];
	}
	
	int t = read();

	for (int i = 1; i <= t; i++)
		slv(i);
	
	flush();
	return 0;
}

```
