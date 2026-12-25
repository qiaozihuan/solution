矩阵加速见过，这么离谱的矩阵加速没见过。

先打个暴力就有 $40$ pts 了。

显然这题要矩阵加速，但 $\Delta(n)$ 不好办。注意到这玩意跟 $n \bmod 3$ 有关，所以可以一次矩阵乘法转三个 $f_n$。

那么已知 $f_{3n-2}, f_{3n-1}, f_{3n}$ 要推 $f_{3n+1}, f_{3n+2}, f_{3n+3}$。

先暴力算出 $f_{3n+1}, f_{3n+2}, f_{3n+3}$。

$$
\begin{aligned}
f_{3n+1} &= p\cdot f_{3n} + (3n+1)^2+(3n+1)+q\cdot f_{3n-2} \\
&= p\cdot f_{3n}+ q\cdot f_{3n-2}+ 9n^2+9n+2
\end{aligned}
$$

$$
\begin{aligned}
f_{3n+2} &= p \cdot f_{3n+1}+(3n+2)^2+(3n+2)+q \cdot f_{3n} \\
&= p^2\cdot f_{3n}+ pq\cdot f_{3n-2}+ 9p\cdot n^2+9p\cdot n+2p+(3n+2)^n+(3n+2)+q \cdot f_{3n} \\
&= (p^2+q)\cdot f_{3n}+pq\cdot f_{3n-2} + (9p+9)n^2 + (9p + 15)n +(2p+6)
\end{aligned}
$$

$$
\begin{aligned}
f_{3n+3} &= p \cdot f_{3n+2}+(3n+3)^2+(3n+3)+q \cdot f_{3n-1} \\
&= (p^3+pq)\cdot f_{3n}+p^2q\cdot f_{3n-2} + (9p^2+9p)n^2 + (9p^2 + 15p)n +(2p^2+6p)+(3n+3)^2+(3n+3)+q \cdot f_{3n-1} \\
&= (p^3+pq)\cdot f_{3n} + q \cdot f_{3n-1} + p^2q\cdot f_{3n-2} + (9p^2+9p+9)n^2 + (9p^2+15p+21)n + (2p^2+6p+12)
\end{aligned}
$$

于是可以构造转移矩阵:

$$
F =
\begin{bmatrix}
f_{3n}&f_{3n-1}&f_{3n-2}&n^2&n&1&\sum_{i=1}^{3n-3}f_i
\end{bmatrix}
$$

初值为 $F=\begin{bmatrix} c&b&a&1&1&1&0 \end{bmatrix}$，转移 $\lfloor\frac {n-1} 3\rfloor$ 次，最后加上剩余项即可。

根据上面又可以列出转移 $F$ 的矩阵 $W$：

$$
W=\begin{bmatrix}
	p^3+pq & p^2+q & p & 0 & 0 & 0 & 1\\
	q & 0 & 0&0&0&0&1\\
	p^2q & pq&q&0&0&0&1\\
	9p^p+9p+9&9p+9&9&1&0&0&0\\
	9p^2+15p+21&9p+15&9&2&1&0&0\\
	2p^2+6p+12&2p+6&2&1&1&1&0\\
	0&0&0&0&0&0&1
\end{bmatrix}
$$

时间复杂度 $O(T\cdot k^3 \log n)$，其中 $k=7$ 为矩阵边长。然后~~做完了~~你发现只有 $70$ 分，显然要开始卡常了。

对于卡常，你可以：

- 减小矩阵大小。
  - 你可能打的是 1-Base，所以矩阵大小会变成 $8\times 8$。如果打 0-Base 会变成 $7\times 7$，记住当数组足够小时，减小一维都会对速度产生大的贡献。
- 加快取模。
  - 延迟取模。算矩阵时不要急着取模，可以用 `__int128` 把答案记下来，算完后统一取模。
  - 加快取模速度。可以使用 [Barrett Reduction](https://www.luogu.me/article/fnl7gmwb) 黑科技，这里给个官解介绍链接，当然要是你看不了我也没办法。

于是速度快了至少 $8$ 倍，直接过了。

:::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

typedef unsigned __int128 i128;
typedef unsigned long long ull;
namespace MOD {
    ull m, b, y;
    i128 inf = (i128)1 << 64;
    void init(ull M) {m = M, b = inf / m, y = inf % m;}
    
    inline ull R(ull a) {
        ull c = ((i128)a * b) >> 64, s = a - c * m;
        if (s >= m) s -= m;
        return s;
    }
    inline ull mod(i128 a) {return R(R(a >> 64) * y + (ull)a);}
}
using MOD::mod;

const int N = 7;

int T;
int a, b, c;
ll p, q, n, m;
ll f[7], w[7][7];

void init() {
    MOD::init(m);

    ll P = mod(p * p);
	w[0][0] = mod(P * p + p * q);
	w[0][1] = mod(P + q);
	w[0][2] = p;
	w[0][6] = w[1][6] = w[2][6] = 1;
	w[1][0] = q;
	w[1][1] = w[1][2] = 0;
	w[2][0] = mod(P * q);
	w[2][1] = mod(p * q);
	w[2][2] = q;
	w[3][0] = mod(P * 9 + p * 9 + 9);
	w[3][1] = mod(9 * p + 9);
	w[3][2] = 9;
	w[3][3] = w[4][4] = w[5][5] = w[6][6] = 1;
	w[4][0] = mod(P * 9 + p * 15 + 21);
	w[4][1] = mod(p * 9 + 15);
	w[4][2] = 9;
	w[4][3] = 2;
	w[5][0] = mod(2 * P + 6 * p + 12);
	w[5][1] = mod(2 * p + 6);
	w[5][2] = 2;
	w[5][3] = w[5][4] = 1;
	w[3][6] = w[4][6] = w[5][6] = 0; 
	
	f[0] = c, f[1] = b, f[2] = a;
	f[3] = f[4] = f[5] = 1, f[6] = 0;
}

inline void fw() {
	i128 c[7];
	memset(c, 0, sizeof(c));
	for (int i = 0 ; i < N ; i++)
		for (int j = 0 ; j < N ; j++)
			c[j] += f[i] * w[i][j];
    for (int i = 0 ; i < N ; i++) f[i] = mod(c[i]);
}

inline void ww() {
	i128 c[7][7];
	memset(c, 0, sizeof(c));
	for (int i = 0 ; i < N ; i++)
		for (int j = 0 ; j < N ; j++)
			for (int k = 0 ; k < N ; k++)
				c[i][j] += w[i][k] * w[k][j];
    for (int i = 0 ; i < N ; i++)
        for (int j = 0 ; j < N ; j++)
            w[i][j] = mod(c[i][j]);
}

inline void Pow(ll k) {
	for ( ; k ; k >>= 1) {
		if (k & 1) fw();
		ww();
	}
}

int main() {
	cin >> T;
	for ( ; T-- ; ) {
		scanf("%d%d%d%lld%lld%lld%lld", &a, &b, &c, &p, &q, &n, &m);
		init();
		Pow((n - 1) / 3); 
		f[6] += f[2];
		if (n % 3 != 1) f[6] += f[1];
		if (n % 3 == 0) f[6] += f[0];
		printf("%lld\n", f[6] % m); 
	}
	return 0;
}
```
:::
