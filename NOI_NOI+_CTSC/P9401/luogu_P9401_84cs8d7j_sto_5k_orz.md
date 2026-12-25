我们可以先全选 $b_i$，然后只能选 $a_i$，这样答案一定不大于 $a_i$。

如果两个 $(a_i,b_i)$ 和 $(a_j,b_j)$，当 $a_i=a_j$ 时，可以将两个数对合并为 $(a_i,\gcd(b_i,b_j))$，因为选一 $a$ 一 $b$ 肯定不如两个 $a$。

然后枚举答案 $ans$，当 $ans\mid a_i$ 时，一定可行，然后我们记 $B_{a_i}=b_i$，对 $B$ 数组建立 ST 表，然后看 $[k\times ans+1,(k+1)\times ans-1]$  的 $\gcd$  能不能被 $ans$ 整除即可。

复杂度 $\mathcal{O(a\log^2a)}$，过不了，所以考虑使用超快 $\gcd$。

$$
\gcd(a,b) = 
\left \{
\begin{aligned}
&\gcd(b,a-b)\ && a\bmod 2=1\ b\bmod 2=1 \\
&\gcd(\dfrac{a}{2},b)\ && a\bmod 2=0\ b\bmod 2=1 \\
&\gcd(a,\dfrac{b}{2})\ && a\bmod 2=1\ b\bmod 2=0 \\
&\gcd(\dfrac{a}{2},\dfrac{b}{2})\times 2\ && a\bmod 2=0\ b\bmod 2=0 \\
\end{aligned}
\right.
$$

这样快速递归虽然理论上也是 $\mathcal{O}(\log a)$，但是实际上常数极小且很容易一次就完事了，所以可以当成 $\mathcal{O}(1)$ 的。

注意有些地方要开 `long long`，加超快读。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define I inline
const int N = 1000010, M = 500010;
int n, a[N], maxa; ll b[N], G;
ll B[M], g[M][19];
#define ctz __builtin_ctzll
ll gcd(ll a, ll b) {
	if(!a || !b) return a + b;
    ll az = ctz(a);
    ll bz = ctz(b);
    ll z = min(az, bz);
    b >>= bz;
    while(a) {
        a >>= az;
        ll det = a - b;
        az = ctz(det);
        b = min(a, b);
		a = labs(det);
    }
    return b << z;
}
#define gc getchar
I ll read() {
	ll x = 0; char ch = gc();
	while(ch < '0' || ch > '9') ch = gc();
	while(ch >= '0' && ch <= '9') x = x * 10 + (ch ^ 48), ch = gc();
	return x;
}
void ST() {
	for(int i = 1; i <= maxa; i++) g[i][0] = B[i];
	for(int i = 1; i < 19; i++)
		for(int j = 1; j + (1 << i) <= maxa + 1; j++)
			g[j][i] = gcd(g[j][i - 1], g[j + (1 << i - 1)][i - 1]);
}
ll ask(int l, int r) {
	int k = __lg(r - l + 1);
	return gcd(g[l][k], g[r - (1 << k) + 1][k]);
}
signed main() {
	n = read();
	for(int i = 1; i <= n; i++) {
		a[i] = read(); b[i] = read();
		maxa = max(maxa, a[i]);
		if(i == 1) G = b[i];
		else G = gcd(G, b[i]);
	}
	if(G >= maxa) {cout << G; return 0;}
	for(int i = 1; i <= n; i++) {
		if(!B[a[i]]) B[a[i]] = b[i];
		else B[a[i]] = gcd(B[a[i]], b[i]);
	}
	ST();
	for(int i = maxa; i > G; i--) {
		bool flag = 1;
		for(int j = 1; j <= maxa; j += i) {
			int l = j, r = min(j + i - 2, maxa);
			if(ask(l, r) % i) {
				flag = 0;
				break;
			}
		}
		if(flag) cout << i, exit(0);
	}
	cout << G;
	return 0;
}
```
