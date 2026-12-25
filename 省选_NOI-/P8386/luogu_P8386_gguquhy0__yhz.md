双倍经验：[P10375](https://www.luogu.com.cn/problem/P10375)

考虑若给定一个序列 $a$，如何判断它是否满足条件：

显然删除的区间不会有交，若有交则可以只删去更大的区间。

考虑 DP。$f_i$ 表示区间 $[1,i]$ 的数是否可以删除，且$f_0=1$。则 $f_i=1$ 当且仅当存在 $j$ 满足 $1\le j<i$ 且 $f_{j-1}=1,a_j=a_i$。

对于计数的部分，也考虑 DP。设 $g_{i,j,0/1}$ 代表已经放了 $i$ 个数，后面可以放 $j$ 种数使得序列合法，$f_i=0/1$。

初始状态 $g_{1,1,0}=m$。

考虑放第 $i+1$ 个位置：
- 放一个能与前面匹配的数：$(g_{i,j,0}+g_{i,j,1})\times j\rightarrow g_{i+1,j,1}$

- 放一个不能与前面匹配的数：$g_{i,j,0}\times (m-j)\rightarrow g_{i+1,j,0},\quad g_{i,j,1}\times (m-j)\rightarrow g_{i+1,\red{j+1},0}$（这里 $j+1$ 是因为增加了一个 $f$ 的可以转移的位置）

答案是 $\sum\limits_{i=1}^n g_{n,i,1}$。

因为 $j\le i\le n$，时间复杂度 $O(n^2)$。
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
const ll _ = 1e9 + 7;//模数
ll n, m, g[3005][3005][2], ans;
int main() {
    cin >> n >> m;
    g[1][1][0] = m;
    F(i, 1, n)F(j, 1, i) {
        (g[i + 1][j][1] += (g[i][j][0] + g[i][j][1]) * j) %= _;
        (g[i + 1][j][0] += g[i][j][0] * (m - j)) %= _;
        (g[i + 1][j + 1][0] += g[i][j][1] * (m - j)) %= _;
    }
    F(i, 1, n)(ans += g[n][i][1]) %= _;
    cout << ans;
    return 0;
}
```
