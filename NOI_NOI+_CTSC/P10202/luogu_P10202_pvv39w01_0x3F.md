~~省选考后写题解补 rp~~

~~怎么是原神题~~

记 $dp_{l,r,k}$ 表示将 $[l,r]$ 使用 $k$ 次操作删空，**且最后一次操作同时删了点** $l$ **和点** $r$ 的方案数。

显然 $dp_{i,i,1} = 1$，$l\ne r$ 时，必须 $a_l=a_r=A$，此时可以将 $[l+1,r-1]$ 拆成若干个子区间以及若干个 $A$。需要另开一个 $dp$ 数组，用组合数合并即可，转移是平凡的，此处不再赘述，具体见代码。

最后需要对所有的 $dp$ 再合并一次。

时间复杂度 $\mathcal{O}(n^6)$。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int _ = 100;
const int p = 1e9 + 7;
int n, a[_], c[_][_], dp[_][_][_], tmp[_][_], ans;
int main() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
    }
    c[0][0] = 1;
    for (int i = 0; i <= n; i++) {
        for (int j = 0; j <= i; j++) {
            c[i+1][j] = (c[i+1][j] + c[i][j]) % p;
            c[i+1][j+1] = (c[i+1][j+1] + c[i][j]) % p;
        }
    }
    for (int i = 1; i <= n; i++) {
        dp[i][i][1] = 1;
    }
    for (int d = 2; d <= n; d++) {
        for (int l = 1, r = d; r <= n; l++, r++) {
            if (a[l] == a[r]) {
                int A = a[l];
                int B = r - l;
                tmp[l][0] = 1;
                for (int i = l+1; i <= r-1; i++) {
                    if (a[i] == A) {
                        for (int t = 0; t <= B; t++) {
                            tmp[i][t] = tmp[i-1][t];
                        }
                    }
                    for (int j = l; j <= i-1; j++) {
                        for (int s = 0; s <= B; s++) {
                            for (int t = 0; t <= B - s; t++) {
                                tmp[i][s+t] = (tmp[i][s+t] + (long long) tmp[j][s] * dp[j+1][i][t] % p * c[s+t][s]) % p;
                            }
                        }
                    }
                }
                for (int t = 0; t <= B; t++) {
                    dp[l][r][t+1] = tmp[r-1][t];
                }
                for (int i = l; i <= r-1; i++) {
                    for (int t = 0; t <= B; t++) {
                        tmp[i][t] = 0;
                    }
                }
            }
        }
    }
    for (int i = 1; i <= n; i++) {
        for (int t = 1; t <= i; t++) {
            tmp[i][t] = dp[1][i][t];
        }
        for (int j = 1; j < i; j++) {
            for (int s = 1; s <= j; s++) {
                for (int t = 1; t <= i-j; t++) {
                    tmp[i][s+t] = (tmp[i][s+t] + (long long) tmp[j][s] * dp[j+1][i][t] % p * c[s+t][s]) % p;
                }
            }
        }
    }
    for (int t = 1; t <= n; t++) {
        ans = (ans + tmp[n][t]) % p;
    }
    cout << ans << endl;
}

```
