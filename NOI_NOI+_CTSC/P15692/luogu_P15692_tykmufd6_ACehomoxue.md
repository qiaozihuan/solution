限制显然是选一个亦或和为 $0$ 的集合再选一个子集，写成多项式就应为 $\prod_{i = 1} ^ n (1 + 2 \times x ^ {a_i})$ 的常数项，其中卷积为异或卷积。这个直接 FWT 做显然不行，我们考虑 $a$ 进行了 FWT 的数组 $f$，有定义 $f_i = \sum_j (-1) ^ {\operatorname{popcount}(i \land j)} a_j$，那么对于原式贡献就只会有 $-1$ 和 $3$ 两种。我们设 $FWT(\prod_{i = 1} ^ n (1 + 2 \times x ^ {a_i}))_i$ 有 $x$ 个 $-1$ 和 $n - x$ 个 $3$ 贡献那么值就应为 $(-1) ^ x \times 3 ^ {n - x}$，我们只需算出这个值然后 FWT 转回去即可。现在考虑怎么算贡献，对于 $(\sum FWT(1 + 2 \times 2 ^ {a_i}))_i = -x + 3 (n - x)$，前面那个是好求的，解出 $x$ 之后算即可。

:::success[code]

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int ll
#define ll long long
#define usd unsigned
#define el putchar('\n')
#define lowbit(x) (x & (-x))
#define AC return 
#define AK return 0
#define YS cout << "YES"
#define NO cout << "NO"
#define Ys cout << "Yes"
#define No cout << "No"
#define ys cout << "yes"
#define no cout << "no"
#define ls(i) ch[i][0]
#define rs(i) ch[i][1]
#define debug(num) cerr << #num << ' ' << num << '\n'
#define void inline void
#define il inline
#define Mod(x) (((x) % mod + mod) % mod)
#define pii pair <int, int>
#define pll pair <ll, ll>
il char gc() { char c; while((c = getchar()) <= ' ') ; return c; }
il int rd() {
	char c; int x, f = 1;
	while(!isdigit(c = getchar())) if(c == '-') f *= -1;
	x = c ^ 48;
	while(isdigit(c = getchar())) x = (x << 3) + (x << 1) + (c ^ 48);
	return x * f;
}
void ACehomoxue();
signed main() {
	srand(time(0));
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	int t = 1;
	// t = rd();
	while(t--) ACehomoxue();
	AK;
}
const int mod = 998244353, maxn = (1 << 20) + 6;

il int ksm(int a, int k = mod - 2) { int res = 1; for(a = Mod(a); k; k >>= 1, a = a * a % mod) if(k & 1) res = res * a % mod; return res; }

void Xor(int *a, int n, int type) {
    for(int k = 2, iv = ksm(2); k <= n; k *= 2) {
        for(int j = 0; j < n; j += k) {
            for(int i = j; i < j + k / 2; i++) {
                int u = a[i], v = a[i + k / 2];
                a[i] = (u + v) % mod; 
                a[i + k / 2] = Mod(u - v);
                if(type == -1) a[i] = 1ll * a[i] * iv % mod, a[i + k / 2] = 1ll * a[i + k / 2] * iv % mod;
            }
        }
    }
}

int n = rd(), a[maxn], m = (1 << 20), b[maxn];

void ACehomoxue() {
	for(int i = 1; i <= n; i++) a[i] = rd(), b[0]++, b[a[i]] += 2;
    Xor(b, m, 1);
    for(int i = 0; i < m; i++) {
        b[i] = Mod(3 * n - b[i]) * ksm(4) % mod;
        b[i] = ksm(-1, b[i]) * ksm(3, n - b[i]) % mod;
    }
    Xor(b, m, -1);
    cout << b[0];
    el;
}

```

:::
