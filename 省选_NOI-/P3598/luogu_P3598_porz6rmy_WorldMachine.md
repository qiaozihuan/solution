修改 $f$ 的定义，$f(n)=\sum\limits_{i=0}^{n-1}x^i=\dfrac{x^n-1}{x-1}$，只需令所有 $a_i$ 加 $1$ 即可。

现在求 $f$ 的 $\text{lcm}$，先把 $\dfrac{1}{x-1}$ 提出来，现在变成 $\mathop{\text{lcm}}\limits_{i=1}^n(x^{a_i}-1)$，使用 gcd-lcm 反演，所求即为：
$$
\prod_{S\subseteq\{1,\dots,n\}\land S\neq\varnothing}\gcd_{i\in S}(x^{a_i}-1)^{(-1)^{|S|-1}}
$$
经典结论 $\gcd(x^n-1,x^m-1)=x^{\gcd(n,m)}-1$，证明就是注意到 $\gcd(x^{n+m}-1,x^n-1)=\gcd(x^m(x^n-1)+x^m-1,x^n-1)=\gcd(x^n-1,x^m-1)$，意味着可以做辗转相除法，直到 $\gcd(x^{\gcd(n,m)}-1,x^0-1)=x^{\gcd(n,m)}-1$。

因此求 $f$ 的 $\gcd$ 就转成了求 $a$ 的 $\gcd$，现在考虑在一个个加入 $a_i$ 时维护每个 $x^d-1$ 的次数 $t_d$。$S$ 分包含 $a_i$ 和不包含 $a_i$ 的，后者直接继承，而前者枚举之前的每个 $d$，由于新增一个元素后 $|S|$ 的奇偶性反转，直接将 $t_{\gcd(d,a_i)}'$ 减去 $t_d$ 即可。最后还需算上 $\{a_i\}$ 的贡献，将 $t_{a_i}$ 加 $1$ 即可。

$d$ 一定是某个 $a_i$ 的因子，有 $\mathcal O(n\sqrt V)$ 种，使用哈希表维护 $t$，时间复杂度为 $\mathcal O(n^2\sqrt V)$。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
const int p = 1e9 + 7;
int qpow(int a, int b) { if (b < 0) b = ll(-b) * (p - 2) % (p - 1); int c = 1; while (b) { if (b & 1) c = (ll)c * a % p; a = (ll)a * a % p, b >>= 1; } return c; }
int n, ans = 1; gp_hash_table<int, int> mp, tmp; ll x;
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0), cin >> x >> n, x %= p;
	for (int i = 1, a; i <= n; i++) { cin >> a, a++, tmp = mp; for (auto [x, y] : tmp) mp[__gcd(a, x)] -= y; mp[a]++; }
	for (auto [a, b] : mp) ans = (ll)ans * qpow(qpow(x, a) - 1, b) % p; cout << (ll)ans * qpow(x - 1, p - 2) % p;
}
```
