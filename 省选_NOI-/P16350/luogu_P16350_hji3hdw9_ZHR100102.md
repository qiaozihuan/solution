[Blog](https://www.cnblogs.com/zhr0102/p/19749909)

这题太牛了，拜谢 zmr。

$O(n^3)$ 的 DP 怎么设都能过，就不讲了。

从部分分入手，观察这个删除操作的性质。发现如果没有连续的两个 $0$ 时，如果选择删尾，我们总是会删除前一个数。而对于多个 $0$ 的连续段，这个观察就有可能不成立了，因为后一段足够长的 $0$ 可能会删到前一段 $0$ 的前面，例如 $[1, 2, 3, 0, 1, 0, 0, 0]$。


我们考虑能不能将目前的问题转化为部分分的问题，建立每个 $0$ 到删除位置的单射 $f$（因为可能有部分元素永远无法被删除）：位置为 $i$ 的 $0$，对应删除的位置为 $f(i) = \max_{1\le j < i}\{j \in \mathbb{Z}\setminus S \mid \forall x\in S, \nexists f(x) = j \}$，其中 $S = \{x\in [1, i-1]\cap \mathbb{Z} \mid a_x = 0 \}$。

举个例子：假设当前的序列为 $A = [1, 2, 3, 4, 0, 1, 2, 0, 0, 0]$。第 $5$ 个位置的 $0$，对应的删除位置为 $f(5) = 4$；第 $8$ 个位置的 $0$，对应的删除位置为 $f(8) = 7$；第 $9$ 个位置的 $0$，对应的删除位置为 $f(9) = 6$。而第 $10$ 个位置的 $0$，由于前一个非 $0$ 段已经被删完了，就得跨段删除，对应的删除位置为 $f(10) = 3$。

这种单射的正确性在于，同一个 $0$ 的连续段中，我们 **钦定选择删尾的一定是一段前缀**，这是显然正确的。同时，如果位置 $i$ 的 $0$ 是跨段删除的，那么我们 **钦定跨越的 $\bm 0$ 连续段全部选择删尾**。因为如果有一个 $0$ 选择删头，就会让当前的 $0$ 删除的位置后移一位，而这可以通过让当前的 $0$ 选择删头，前一段中的 $0$ 选择删尾来调整的。

因此，如果位置 $i$ 的 $0$ 选择删尾，那么会让前面若干个 $0$ 一起进行删尾，最终的结果是 $[f(i), i]$ 中所有的非零数被全部删除。

如果将决策在 $i$ 处去做，是不好 DP 的，原因在于我们还要多加一维表示当前删头的个数。而如果将决策在 $f(i)$ 处去做，就要从后往前 DP，此时被删头的个数可以直接得到，状态数就是 $O(n^2)$ 的了。具体而言，定义 $\mathrm{dp}_{i, j}$ 表示 $i$ 的后缀中，选择了 $j$ 个元素的最大答案，转移为：
- 不删除：$\mathrm{dp}_{i, j+1}\gets \mathrm{dp}_{i + 1, j} + a_i$。
- 删除：$\mathrm{dp}_{i, j}\gets \mathrm{dp}_{f^{-1}(i) + 1, j}$。

这是个 2D / 1D 的 DP，时间复杂度为 $O(n^2)$。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 1e3 + 5;
ll n, a[N], to[N], c[N], m, b[N], bn, id[N], ans, dp[N][N];

inline void upd(ll &x, ll val) {
    x = max(x, val);
}

int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    a[0] = a[n + 1] = 1;
    for(int i = 1; i <= n; i++) {
        cin >> a[i];
        m++;

        if(!a[i]) {
            int u = i - 1;
            while(!a[u]) {
                u = to[u] - 1;
            }
            to[i] = u;
            u = id[u];
            c[u] = bn;
            m -= 2;
        }
        else {
            b[++bn] = a[i];
            id[i] = bn;
        }
    }    

    memset(dp, -0x3f, sizeof(dp));
    dp[bn + 1][0] = 0;
    for(int i = bn; i >= 1; i--) {
        // No Delete
        for(int j = 0; j <= m; j++) {
            upd(dp[i][j + 1], dp[i + 1][j] + b[i]);
        }

        // Delete
        if(c[i]) {
            for(int j = 0; j <= m; j++) {
                upd(dp[i][j], dp[c[i] + 1][j]);
            }            
        }

        // Total
        ans = max(ans, dp[i][m]);
    }
    cout << ans;
    return 0;
}
```
