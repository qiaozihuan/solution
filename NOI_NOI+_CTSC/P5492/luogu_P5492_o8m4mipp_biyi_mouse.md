诡异做法。

首先最大独立集大小可以高维前缀和 $\Theta(n2^n)$ 求。 

然后考虑三进制状压，$0$ 为没考虑，$1$ 为选进独立集，$2$ 为被独立集中的点排斥，设 $F_S$ 表示取到 $S$ 的概率。那么答案就是 $1$ 的个数与最大独立集大小相等的 $S$ 的概率相加。

直接做是 $\Theta(3^n)$ 的烂完了，但注意到合法的状态很少，于是全部搜出来后再 DP 即可。

代码比较困难。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i, a, b) for (int i = (a); i <= (b); i ++)
#define fro(i, a, b) for (int i = (a); i >= b; i --)
#define INF 0x3f3f3f3f
#define eps 1e-6
#define lowbit(x) (x & (-x))
#define reg register
#define IL inline
typedef long long LL;
typedef std::pair<int, int> PII;
inline int read() {
    int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9') { if (ch == '-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 1) + (x << 3) + (ch ^ 48); ch = getchar(); }
    return x * f;
}

const int N = 21, Mod = 998244353;
int n, m, k;
int a[N][N], pw3[N], g[1 << N];
unordered_set<int> h;
vector<int> states, f, p, cnt;

IL int qmi(int a, int b = Mod - 2, int p = Mod) {
    int res = 1;
    while (b) {
        if (b & 1) res = res * a % p;
        b >>= 1; a = a * a % p;
    }
    return res;
}

void dfs(int S) {
    if (h.count(S)) return;
    h.insert(S); states.push_back(S);
    for (int i = 1; i <= n; i ++) {
        int T = S; 
        if (S / pw3[i - 1] % 3) continue;
        S += pw3[i - 1]; bool f = true;
        for (int j = 1; j <= n; j ++)
            if (a[i][j]) {
                if (S / pw3[j - 1] % 3 == 1) { f = false; break; }
                if (S / pw3[j - 1] % 3 != 2) S += pw3[j - 1] * 2;
            }
        if (f) dfs(S); 
        S = T;   
    }
}   

void calc(int S) {
    for (int i = 1; i <= n; i ++) {
        int T = S; 
        if (S / pw3[i - 1] % 3) continue;
        S += pw3[i - 1]; bool f = true;
        for (int j = 1; j <= n; j ++)
            if (a[i][j]) {
                if (S / pw3[j - 1] % 3 == 1) { f = false; break; }
                if (S / pw3[j - 1] % 3 != 2) S += pw3[j - 1] * 2;
            }
        if (f && h.count(S)) p.push_back(S);
        S = T;   
    }
}

signed main() {
    n = read(), m = read();
    while (m --) {
        int x = read(), y = read();
        a[x][y] = a[y][x] = 1; 
    } 
    pw3[0] = 1;
    for (int i = 1; i <= 20; i ++) pw3[i] = pw3[i - 1] * 3; 

    dfs(0); sort(states.begin(), states.end());
    k = states.size(); f.resize(k + 5), cnt.resize(k + 5);
    for (int i = 0; i < states.size(); i ++)
        for (int j = 0; j < n; j ++) 
            if (!(states[i] / pw3[j] % 3)) cnt[i] ++;
    f[0] = 1;
    for (int i = 0; i < states.size(); i ++) {
        int S = states[i]; p.clear(); calc(S);
        for (auto T : p) {
            int j = lower_bound(states.begin(), states.end(), T) - states.begin();
            f[j] += f[i] * qmi(cnt[i]) % Mod, f[j] %= Mod; 
        } 
    }

    for (int i = 1; i <= n; i ++)
        for (int j = i + 1; j <= n; j ++)
            if (a[i][j]) g[(1 << (i - 1)) | (1 << (j - 1))] = 1;
    for (int i = 1; i <= n; i ++)
        for (int j = 0; j < (1 << n); j ++) 
            if (!(j >> (i - 1) & 1)) g[j | (1 << (i - 1))] |= g[j];
    int res = 0;
    for (int i = 0; i < (1 << n); i ++)
        if (!g[i]) res = max(res, (LL)__builtin_popcount(i));

    // for (int i = 0; i < states.size(); i ++)
    //     cout << states[i] << ' ' << f[i] << endl;
    int ans = 0;
    for (int i = 0; i < states.size(); i ++) {
        int s = 0;
        for (int j = 0; j < n; j ++)
            if (states[i] / pw3[j] % 3 == 1) s ++;
        if (s == res) ans = (ans + f[i]) % Mod;
    }
    printf("%lld\n", ans);
    return 0;
}
```
