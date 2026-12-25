**这是由 AI 翻译的官方题解**

#### 1）一个“足够多操作”的直接结论

先看：要保证一定能把所有公寓里的所有邻居都赶走，最少需要放多少只青蛙（或进行多少次“放蛙”操作）才能“肯定成功”。

做法是：**每隔 $m$ 间公寓放一次青蛙**（即在每个第 $m$ 间公寓放蛙）。这样一定足够，因为：每次放蛙后，接下来连续的 $m-1$ 间公寓里的所有邻居都会迁移到下一间第 $m$ 的公寓，而我们下一次正好在那里再放蛙。

因此，如果 $k > \left\lceil \dfrac{n}{m} \right\rceil$，那么本题答案就直接等于“所有公寓中邻居总数”（因为你有足够多次放蛙把所有人都赶走）。

同时从这个现象我们还能注意到：**两次放蛙之间的距离至少为 $m$ 是划算的**。

#### 2）把“放蛙操作”分成互不影响的段

再观察一些有用的性质。正如前面所说，两次放蛙之间保持至少 $m$ 的间隔是划算的，因为一次放蛙之后，接下来和前面相邻的 $m-1$ 间公寓中就不会再有邻居。

如果我们在某一间“第 $m$ 间公寓”放蛙，就会赶走所有搬到这里的人；而紧接着后面的 $m-1$ 间公寓里的邻居又会搬到下一间第 $m$ 的公寓。  
如果我们把下一次放蛙放在“第 $m+1$ 间或更远”的下一间公寓，那么我们相当于开启了一个新的“放蛙段”：这个段里放蛙的位置之间相隔正好为 $m$。

也就是说：每一段“相隔正好为 $m$ 的放蛙序列”可以独立考虑，因为当两段之间的距离至少为 $m+1$ 时，它们互不影响。

到这里我们就能构造出有效解法了。

#### 3）动态规划状态与圆环处理

设动态规划：

$dp[i][k][last]$ —— 表示我们已经处理完前 $i$ 间公寓，进行了 $k$ 次放蛙，并且最近一次放蛙发生在编号为 $i-last$ 的公寓。

显然只需要保存 $0 \le last \le m$ 的情况：因为距离当前位置 $i$ 超过 $m$ 的放蛙操作，不会影响我们在第 $i$ 间公寓还能做什么决策。

但要注意：公寓是 **环形排列** 的，所以在前 $m$ 间公寓的放蛙可能会影响到最后 $m$ 间公寓。这个问题可以用多种方式处理，例如：

- 增加一个额外参数：记录我们在前 $m$ 间公寓中的哪一间开过枪/放过蛙；
- 或者固定“总是在第一间开枪”，然后把数组做前 $m$ 种循环位移（旋转），分别求解并取最优；
- 还要考虑一种情况：我们在前 $m$ 间公寓里可能完全不放蛙。

#### 4）DP 转移（原文给出的三条）

动态规划的转移如下（保持原意与结构）：

1.  
$dp[i][k][0] = \max\Big(dp[i-1][j-1][m-1] + a[i-m+1] + a[i-m+2] + \dots + a[i-1] + a[i],\; dp[i-1][j-1][m] + a[i]\Big)$

2. 对于 $1 \le j < m$：  
$dp[i][k][j] = dp[i-1][k][j-1]$

3.  
$dp[i][k][m] = \max\big(dp[i-1][k][m-1],\; dp[i-1][k][m]\big)$ 

另外，取决于你具体如何处理“环形”的影响，有时需要在 $dp[i][k][0]$ 上额外加上类似  
$ a[i+1] + a[i+2] + \dots + a[i+t] $  
这样的值——这取决于在前 $m$ 间公寓里是否进行过放蛙。

#### 5）复杂度

该 DP 有 $O(n \cdot k \cdot m)$ 个状态，并且每个状态的转移是 $O(1)$，因此总复杂度为：

$O(n \cdot k \cdot m)$。

**这是由 AI 根据官方题解编写的可以通过本题测试数据的代码，仅用作学习交流。**

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
static const ll NEG = -(1LL<<60);

ll solveLinearDP(const vector<ll>& a, int n, int K, int M) {
    // a is 1-indexed length n
    // dp[j][last]
    vector<vector<ll>> dp(K + 1, vector<ll>(M + 1, NEG));
    vector<vector<ll>> ndp(K + 1, vector<ll>(M + 1, NEG));

    // prefix sum for block sums
    vector<ll> pref(n + 1, 0);
    for (int i = 1; i <= n; i++) pref[i] = pref[i - 1] + a[i];
    auto sumBlock = [&](int l, int r) -> ll {
        if (l > r) return 0;
        return pref[r] - pref[l - 1];
    };

    dp[0][M] = 0; // initially, no recent shot within M steps

    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= K; j++)
            for (int last = 0; last <= M; last++)
                ndp[j][last] = NEG;

        for (int j = 0; j <= K; j++) {
            // 1) do not shoot at i: shift last forward
            // last=0..M-1 -> last+1, last=M stays M
            for (int last = 0; last < M; last++) {
                if (dp[j][last] > NEG/2) {
                    ndp[j][last + 1] = max(ndp[j][last + 1], dp[j][last]);
                }
            }
            if (dp[j][M] > NEG/2) {
                ndp[j][M] = max(ndp[j][M], dp[j][M]);
            }

            // 2) shoot at i: only worthwhile when last == M or last == M-1
            if (j + 1 <= K) {
                // start a new segment: previous last == M
                if (dp[j][M] > NEG/2) {
                    ndp[j + 1][0] = max(ndp[j + 1][0], dp[j][M] + a[i]);
                }
                // continue a segment with exact gap M: previous last == M-1
                if (dp[j][M - 1] > NEG/2) {
                    int L = i - M + 1;
                    if (L >= 1) {
                        ll gain = sumBlock(L, i); // a[i-M+1..i]
                        ndp[j + 1][0] = max(ndp[j + 1][0], dp[j][M - 1] + gain);
                    }
                }
            }
        }

        dp.swap(ndp);
    }

    ll best = 0;
    for (int j = 0; j <= K; j++) {
        for (int last = 0; last <= M; last++) {
            best = max(best, dp[j][last]);
        }
    }
    return best;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k, m0;
    cin >> n >> k >> m0;
    vector<ll> a0(n + 1);
    for (int i = 1; i <= n; i++) cin >> a0[i];
    int g;
    cin >> g; // useless for solution

    int M = m0 + 1; // as the editorial says: m = m + 1

    // 如果 k 太大，直接能全清
    // 每隔 M 间放一次即可保证全部清掉 -> ceil(n/M) 次足够
    int needAll = (n + M - 1) / M;
    ll total = 0;
    for (int i = 1; i <= n; i++) total += a0[i];
    if (k > needAll) {
        cout << total << "\n";
        return 0;
    }

    ll ans = 0;

    // Case A: 不在“前 M 间”强制放蛙（按线性 DP 直接求）
    // 这对应“环上前 M 间不发生跨界影响”的一种枚举分支
    ans = max(ans, solveLinearDP(a0, n, k, M));

    // Case B: 枚举在前 M 间某个位置放第一次蛙（旋转 + 做一次初始修正）
    // 由于 M<=5，枚举极小。
    for (int start = 1; start <= M; start++) {
        // 旋转：把 start 变成 1
        vector<ll> a(n + 1);
        for (int i = 1; i <= n; i++) {
            int idx = start + i - 1;
            if (idx > n) idx -= n;
            a[i] = a0[idx];
        }

        if (k == 0) continue;

        ll removed = 0;

        // 在 1 号放第一次蛙（强制）
        removed += a[1];
        a[1] = 0;

        // 顺时针方向：2..M 搬到 M+1
        // 注意 m0 = M-1，因此影响长度是 M-1 个点
        // 即 a[2..M] -> a[M+1]
        if (M + 1 <= n) {
            ll add = 0;
            for (int i = 2; i <= M; i++) {
                add += a[i];
                a[i] = 0;
            }
            a[M + 1] += add;
        }

        // 逆时针方向：n, n-1, ..., n-(M-2) 搬到 n-(M-1)
        // 即 a[n-M+2 .. n] -> a[n-M+1]
        if (n - M + 1 >= 1) {
            ll add = 0;
            for (int i = n - M + 2; i <= n; i++) {
                add += a[i];
                a[i] = 0;
            }
            a[n - M + 1] += add;
        }

        // 剩余 k-1 次按线性 DP
        removed += solveLinearDP(a, n, k - 1, M);
        ans = max(ans, removed);
    }

    cout << ans << "\n";
    return 0;
}
```
