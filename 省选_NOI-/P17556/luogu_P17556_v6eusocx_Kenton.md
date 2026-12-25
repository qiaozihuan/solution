## 题解

？！串位 DP！？

这很明显是数位 DP，分两类讨论：$ |X| \lt |k| $，$ |X| = |k| $。

第一类：

背包 DP，把 $ A_i $ 看作大小为 $ |A_i| $ 的物品，求出凑出总长为 $ i $ 的方案数 $ f_i $，然后枚举 $ A_i \neq 0 $，答案加上 $ \sum_{i = 0} ^ {|k| - |A_i| - 1} f_i $。

最后 $ A $ 中有多少 $ 0 $，答案再加几。

第二类：

令 $ g_{i, lim} $ 作为数位 $ dp $ 状态。

显然，$ g_{i, false} = f_{|k| - i + 1} $。

考虑 $ g_{i, true} $。

枚举新加数 $ A_i $，与 $ k_{i ... i + |A_i| - 1} $ 进行字典序比较。

若 $ A_i \lt k_{i ... i + |A_i| - 1} $ 则 $ g_{i, true} \gets g_{i, true} + g_{i + |A_i|, false} $，否则 $ g_{i, true} \gets g_{i, true} + g_{i + |A_i|, true} $。

注意特判 $ k = 0 $ 时答案为 $ 0 $（赛时被这个卡了一会 $ 70 $ pts 哈哈），就做完了。

字典序比较可以哈希 + 二分。

## 代码

```cpp
#include <bits/stdc++.h>
#define int unsigned long long
#define len(S) ((S).length() - 1)
using namespace std;
constexpr int bs = 131, mod = 998244353;
int fir = 1, N, K_hs[10010], pw[10010], A_hs[2010][1010];
string K, A[2010];
int qhash(int L, int R) { return K_hs[R] - K_hs[L - 1] * pw[R - L + 1]; }
int cmp_with_K(int i, int LL) { // 0 => "=", 1 => ">", 2 => "<"
    if (len(A[i]) > len(K) - LL + 1) return 1; // 长度过大，肯定无法继续
    int L = 0, R = len(A[i]), mid;
    while (L < R) {
        mid = (L + R + 1) >> 1;
        if (A_hs[i][mid] != qhash(LL, LL + mid - 1)) R = mid - 1;
        else L = mid;
    }
    if (L == len(A[i])) return 0;
    else return A[i][L + 1] > K[L + LL] ? 1 : 2;
}
namespace AA { // 长度 < |K| 的方案
    int dp[10010], dp_s[10010];
    int solve() {
        dp[0] = 1;
        for (int i = 1; i <= len(K); i++) for (int j = 1; j <= N; j++) if (len(A[j]) <= i) dp[i] = (dp[i] + dp[i - len(A[j])]) % mod;
        for (int i = 0; i <= len(K); i++) dp_s[i] = (dp[i] + dp_s[i - 1]) % mod;
        int ans = 0;
        for (int i = 1; i <= N; i++) if (len(A[i]) < len(K) && A[i] != " 0")  ans = (ans + dp_s[len(K) - len(A[i]) - 1]) % mod;
        return ans;
    }
}
namespace BB { // 长度为 |K| 的方案
    int dp[10010][3], vis[10010][3]; // K[i ... |K|]，是否有数位限制...
    void dfs(int dep = 1, int rst = 1) {
        if (vis[dep][rst]) return;
        vis[dep][rst] = 1;
        if (!rst) { 
            if (dep == len(K) + 1 && rst) dp[dep][rst] = 0;
            else dp[dep][rst] = AA::dp[len(K) - dep + 1];
        }
        else if (dep > len(K)) { dp[dep][rst] = 0; return; }
        else for (int i = 1; i <= N; i++) {
            if (dep == 1 && A[i][1] == '0') continue;
            switch (cmp_with_K(i, dep)) {
                case 0:
                    dfs(dep + len(A[i]), rst);
                    dp[dep][rst] = (dp[dep][rst] + dp[dep + len(A[i])][rst]) % mod;
                    break;
                case 2:
                    dfs(dep + len(A[i]), 0);
                    dp[dep][rst] = (dp[dep][rst] + dp[dep + len(A[i])][0]) % mod;
                    break;
            }
        }
    }
    int qans() {
        dfs();
        return dp[1][1];
    }
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin >> N >> K;
    K = " " + K;
    if (K == " 0") { cout << 0; return 0; }
    pw[0] = 1;
    for (int i = 1; i <= len(K); i++) pw[i] = pw[i - 1] * bs, K_hs[i] = K_hs[i - 1] * bs + K[i];
    for (int i = 1; i <= N; i++) {
        cin >> A[i];
        A[i] = " " + A[i];
        for (int j = 1; j <= len(A[i]); j++) A_hs[i][j] = A_hs[i][j - 1] * bs + A[i][j];
    }
    int ans = AA::solve();
    ans = (ans + BB::qans()) % mod;
    for (int i = 1; i <= N; i++) if (A[i][1] == '0') ans++;
    cout << ans;
    return 0;
}
```
