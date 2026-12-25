[题目链接](https://www.luogu.com.cn/problem/P9258)

PA 题还是太优秀了

# 做法思路

我们考虑刻画本质不同的子序列。

先考虑我们如何判定一个字符串 $T$ 是否是 $S$ 的子序列，这个我们可以通过贪心的一位一位配对来解决，也就是说将 $T$ 尽量往前放。

所以我们有一种方法可以不重不漏的刻画这个子序列，也就是将其尽量往前放。我们令 $f_{i,j,k}$ 表示当前是第 $i$ 个字符串，此时已经放到了第 $j$ 位，子序列中 $L$ 的个数减去 $P$ 的个数为 $k$ 有多少种方案。

转移就可以表示成 $f_{i,j,k} = \sum_{j=i-1}^{j\ge0} f_{i,j-1,k\pm1} [j+1\,\texttt{到}\,i-1\,\texttt{中没有跟}\,s_{i,j}\,\texttt{相同的字符}]$。 

其中 $k$ 的加减一取决于 $s_{i,j}$ 是什么，中括号为艾弗森约定。

这时这个题就基本做完了，拼接就需要前一个串剩下的后缀中没有出现后一个串最前面的一个字符，也就是说我们先正着做一遍，存下答案，再反着做一遍，同时计算答案就好了。

此时要注意空串等细节。

# 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(x,y,z) for(int x=(y);x<=(z);x++)
using namespace std;
const int N = 610, mod = 1e9 + 7;
bool st;
int n, len[N], pre[N];
ll f[N][N], sum[N][N], bef[N][N][2], ans[N][N];
ll bac[N][2];
char s[N][N];
bool ed;
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n;

    for (int i = 1; i <= n; i++) {
        cin >> (s[i] + 1);
        len[i] = strlen(s[i] + 1);
    }

    for (int i = 1; i <= n; i++) {
        int lstP = 0, lstL = 0;

        for (int j = 1; j <= len[i]; j++) {
            if (s[i][j] == 'P') {
                pre[j] = lstP;
                lstP = j;
            } else {
                pre[j] = lstL;
                lstL = j;
            }
        }

        f[0][0] = 1;
        sum[0][0] = 1;

        for (int j = 1; j <= len[i]; j++) {
            for (int k = 0 + (s[i][j] == 'L'); k <= len[i] - (s[i][j] == 'P'); k++) {
                if (pre[j] == 0) {
                    if (s[i][j] == 'L')
                        f[j][k] = sum[j - 1][k - 1];
                    else
                        f[j][k] = sum[j - 1][k + 1];
                } else {
                    if (s[i][j] == 'L')
                        f[j][k] = (sum[j - 1][k - 1] - sum[pre[j] - 1][k - 1] + mod) % mod;
                    else
                        f[j][k] = (sum[j - 1][k + 1] - sum[pre[j] - 1][k + 1] + mod) % mod;
                }

                sum[j][k] = (sum[j - 1][k] + f[j][k]) % mod;
            }

            if (s[i][j] == 'L')
                sum[j][0] = sum[j - 1][0];
            else
                sum[j][len[i]] = sum[j - 1][len[i]];
        }

        for (int k = 0; k <= len[i]; k++) {
            bef[i][k][0] = (sum[len[i]][k] - ((lstL) ? sum[lstL - 1][k] : 0) + mod) % mod;
            bef[i][k][1] = (sum[len[i]][k] - ((lstP) ? sum[lstP - 1][k] : 0) + mod) % mod;
        }

        for (int j = 1; j <= n; j++)
            ans[i][j] = sum[len[i]][0] - 1;
    }

    for (int i = 1; i <= n; i++) {
        reverse(s[i] + 1, s[i] + 1 + len[i]);
        int lstP = 0, lstL = 0;
        bac[0][0] = bac[0][1] = 0;

        for (int j = 1; j <= len[i]; j++) {
            bac[j][0] = bac[j][1] = 0;

            if (s[i][j] == 'P') {
                pre[j] = lstP;
                lstP = j;
            } else {
                pre[j] = lstL;
                lstL = j;
            }
        }

        f[0][0] = 1;
        sum[0][0] = 1;

        for (int j = 1; j <= len[i]; j++) {
            for (int k = 0 + (s[i][j] == 'P'); k <= len[i] - (s[i][j] == 'L'); k++) {
                if (pre[j] == 0) {
                    if (s[i][j] == 'P')
                        f[j][k] = sum[j - 1][k - 1];
                    else
                        f[j][k] = sum[j - 1][k + 1];
                } else {
                    if (s[i][j] == 'P')
                        f[j][k] = (sum[j - 1][k - 1] - sum[pre[j] - 1][k - 1] + mod) % mod;
                    else
                        f[j][k] = (sum[j - 1][k + 1] - sum[pre[j] - 1][k + 1] + mod) % mod;
                }

                if (s[i][j] == 'L')
                    bac[k][0] = (bac[k][0] + f[j][k]) % mod;
                else
                    bac[k][1] = (bac[k][1] + f[j][k]) % mod;

                sum[j][k] = (sum[j - 1][k] + f[j][k]) % mod;
            }

            if (s[i][j] == 'L')
                sum[j][len[i]] = sum[j - 1][len[i]];
            else
                sum[j][0] = sum[j - 1][0];
        }

        for (int j = 1; j <= n; j++)
            for (int k = 0; k <= min(len[i], len[j]); k++) {
                ans[j][i] = (ans[j][i] + bef[j][k][0] * bac[k][0] % mod + bef[j][k][1] * bac[k][1] % mod) % mod;
            }
    }

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++)
            cout << ans[i][j] << ' ';

        cout << '\n';
    }

    return 0;
}
```
###### 代码经过了 loj 美化，不然~~太丑了~~
