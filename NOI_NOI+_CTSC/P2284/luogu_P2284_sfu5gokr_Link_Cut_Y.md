## Content

判断方程

$$\begin{cases}
x + a_1 \equiv 0\pmod{p_1}\\
x + a_2 \equiv 0\pmod{p_2}\\
\cdots \\
x + a_k \equiv 0\pmod{p_k}
\end{cases}
$$

是否有解。

## Anylise

将 $a$ 移到右面可以得到一组同余方程组，直接扩展中国剩余定理带走。

```cpp
#include <algorithm>
#include <iostream>
#include <cstring>
#include <cstdio>
#define gc getchar
#define pc putchar
#define int __int128
#define rep(i, a, b) for (int i = (a); i <= (b); i ++ )

using namespace std;

const int N = 1010;
int a[N], b[N], T, n;
int exgcd(int &x, int &y, int a, int b) {
	if (!b) { x = 1, y = 0; return a; }
	int d = exgcd(y, x, b, a % b);
	y -= (a / b) * x; return d;
}
pair<int, int> merge(int a, int A, int b, int B) {
	int k1, k2; if ((b - a) % (__gcd(A, B))) return make_pair(0, 0);
    int d = exgcd(k1, k2, A, B); k1 = k1 * (b - a) / d;
	int p = A / d * B; return {(A * k1 + a) % p, p};
}
signed main() {
    read(T); while (T -- ) {
        read(n); rep(i, 1, n) read(b[i], a[i]);
        rep(i, 1, n) a[i] = ((-a[i]) % b[i] + b[i]) % b[i];
        int nowa = a[1], nowb = b[1]; bool flg = 1;
        rep(i, 2, n) {
            auto t = merge(nowa, nowb, a[i], b[i]);
            if (t.first == 0 and t.second == 0) { flg = 0; break; }
            nowa = t.first, nowb = t.second;
        } puts(flg ? "possible" : "impossible");
    }
}
```

然后你发现你只有 $20$ 分。你发现数据范围没有给，可以猜测模数的 $\operatorname{lcm}$ 爆了 long long。

这道题只需要判断有解而不用求出解。所以可以对于任意两个盘子，判断一下能不能转到一块（也就是能不能用 excrt 合并）。不能就不合法。如果都能就合法。复杂度就是 $O(\sum (a^2) \log n)$。

```cpp
#include <algorithm>
#include <iostream>
#include <cstring>
#include <cstdio>
#define gc getchar
#define pc putchar
#define int __int128
#define rep(i, a, b) for (int i = (a); i <= (b); i ++ )

using namespace std;

const int N = 1010;
int a[N], b[N], T, n;
int exgcd(int &x, int &y, int a, int b) {
	if (!b) { x = 1, y = 0; return a; }
	int d = exgcd(y, x, b, a % b);
	y -= (a / b) * x; return d;
}
pair<int, int> merge(int a, int A, int b, int B) {
	int k1, k2; if ((b - a) % (__gcd(A, B))) return make_pair(0, 0);
    int d = exgcd(k1, k2, A, B); k1 = k1 * (b - a) / d;
	int p = A / d * B; return {(A * k1 + a) % p, p};
}
signed main() {
    read(T); while (T -- ) {
        read(n); rep(i, 1, n) read(b[i], a[i]);
        rep(i, 1, n) a[i] = ((-a[i]) % b[i] + b[i]) % b[i];
        int nowa = a[1], nowb = b[1]; bool flg = 1;
        rep(i, 1, n) rep(j, i + 1, n) {
            auto t = merge(a[i], b[i], a[j], b[j]);
            if (t.first == 0 and t.second == 0) { flg = 0; }
        } puts(flg ? "possible" : "impossible");
    }
}
```

代码已省略快读。
