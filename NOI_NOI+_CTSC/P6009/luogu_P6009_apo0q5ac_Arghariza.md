先考虑单次询问，设 $f_{i,j}$ 表示考虑到 $i$，当前子序列末尾的数为 $j$ 的方案数，那么 $f_{i,j}\gets f_{i-1,j}(j\neq a_i),f_{i,a_i}\gets f_{i-1,a_i}+\sum\limits_{x\le a_i}f_{i-1,x}$。

写成矩阵的形式，$a_i=x$ 的转移矩阵 $A(x)$ 为：

$$A(x)_{i,j}=[i=j]+[i\le x \wedge j=x]$$

这个矩阵的乘法可以 $O(k^2)$ 维护出来，而计算答案只需要用一个向量乘矩阵，同样是 $O(k^2)$ 的。

于是使用猫树分治，每次处理经过分治区间中点的询问可以就可以做到 $O(k^2(n\log n+q))$。然而我们需要更优秀的复杂度。

接着考虑对 $A(x)$ 求逆，手玩一下可以得到：

$$A(x)^{-1}_{i,j}=[i=j]-\frac{1}{2}[i\le x\wedge j=x]$$

于是只需要求出 $A(a_i)$ 和 $A^{-1}(a_i)$ 的前缀积即可做到 $O(k^2(n+q))$。

实现时要注意左乘和右乘的区别。

```cpp
#include <bits/stdc++.h>
#define eb emplace_back
#define mt make_tuple
#define mp make_pair
#define fi first
#define se second

using namespace std;
typedef long long ll;
typedef pair<int, int> pi;
typedef tuple<int, int, int> tu;
bool Mbe;

const int P = 1e9 + 7;
const int i2 = (P + 1) / 2;
const int N = 5e4 + 5;
const int K = 25;

int n, k, q;
int a[N], f[K], g[K];

struct M {
    int s[K][K];
    M () { memset(s, 0, sizeof(s)); }
    void init() { for (int i = 0; i <= k; i++) s[i][i] = 1; }
} s[N], is[N];

M operator * (const M &L, const int &R) {
    M res = L;
    for (int i = 0; i <= k; i++)
        for (int x = i; x <= R; x++)
            (res.s[i][R] += L.s[i][x]) %= P;
    return res;
}

M operator * (const int &L, const M &R) {
    M res = R;
    for (int i = 0; i <= L; i++)
        for (int j = 0; j <= k; j++)
            (res.s[i][j] += 1ll * (P - i2) * R.s[L][j] % P) %= P;
    return res;
}

void solve() {
	cin >> n >> k, s[0].init(), is[0].init();
    for (int i = 1; i <= n; i++) 
        cin >> a[i], s[i] = s[i - 1] * a[i], is[i] = a[i] * is[i - 1];
    cin >> q;
    while (q--) {
        int l, r; cin >> l >> r;
        for (int i = 1; i <= k; i++) f[i] = 0; f[0] = 1;
        for (int i = 0; i <= k; i++) g[i] = 0; 
        for (int i = 0; i <= k; i++)
            for (int j = 0; j <= k; j++)
                (g[i] += 1ll * f[j] * is[l - 1].s[j][i] % P) %= P;
        for (int i = 0; i <= k; i++) f[i] = 0; 
        for (int i = 0; i <= k; i++)
            for (int j = 0; j <= k; j++)
                (f[i] += 1ll * g[j] * s[r].s[j][i] % P) %= P;
        int res = 0;
        for (int i = 0; i <= k; i++)
            (res += f[i]) %= P;
        cout << res << '\n';
    }
}

bool Med;
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cerr << (&Mbe - &Med) / 1048576.0 << " MB\n";
	#ifdef FILE
		freopen(".in", "r", stdin);
		freopen(".out", "w", stdout);
	#endif
	int T = 1;
	// cin >> T;
	while (T--) solve();
	cerr << (int)(1e3 * clock() / CLOCKS_PER_SEC) << " ms\n";
	return 0;
}
```
