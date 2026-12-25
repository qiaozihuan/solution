## 思路

对于一个确定的排列 $b$，记：

$$
L_i=\gcd(b_1,b_2,\ldots,b_i)
$$

$$
R_i=\gcd(b_{i+1},b_{i+2},\ldots,b_n)
$$

题目要求不存在 $1\le i<n$，使得 $L_i=R_i$。

设整个序列的最大公约数为：

$$
G=\gcd(a_1,a_2,\ldots,a_n)
$$

考虑到每个数都相同的情况，可以先把每个 $a_i$ 都除以 $G$。

处理以后可以认为对于任意划分位置，都有：

$$
\gcd(L_i,R_i)=\gcd(a_1,a_2,\ldots,a_n)=1
$$

因此，如果 $L_i=R_i$，那么只能有：

$$
L_i=R_i=1
$$

所以题目实际上是在要求：

> 对于每个划分位置，左边和右边至少有一边的 $\gcd$ 大于 $1$。


随着划分位置向右移动：

* 左侧不断加入新元素，前缀 $\gcd$ 单调不增；
* 右侧不断删除元素，后缀 $\gcd$ 单调不减。

假设前缀 $\gcd$ 第一次变成 $1$ 的位置是 $i$。

那么：

* $b_1,\ldots,b_{i-1}$ 的 $\gcd$ 大于 $1$；
* 为了保证在位置 $i$ 不出现左右两侧同时为 $1$，$b_{i+1},\ldots,b_n$ 的 $\gcd$ 也必须大于 $1$；
* $b_i$ 是唯一可能不属于两边公共因子的元素。

因此，一个合法排列可以理解为：

$$
\text{左边公共因子为 }p
\quad+\quad
\text{至多一个中间元素}
\quad+\quad
\text{右边公共因子为 }q
$$

这里的 $p,q$ 可以取两侧 $\gcd$ 的任意质因子。

也就是说，需要找到两个质因子 $p,q$，使得：

> 除了至多一个元素以外，每个数都能被 $p$ 或 $q$ 整除。

能被 $p$ 整除的数放在左边，剩下能被 $q$ 整除的数放在右边（注意右边可以为空集），唯一可能都不能整除的数放在中间。

因此，原序列中的 $a_1,a_2$ 不可能同时是中间元素，其中至少有一个会被放在左边或者右边。

假设它被放在公共质因子为 $p$ 的一边，那么 $p$ 一定是这个数的质因子。

所以合法方案中的两个公共质因子，至少有一个是 $a_1$ 或 $a_2$ 的质因子。

因此只需要：

1. 分解 $a_1$ 和 $a_2$；
2. 枚举它们的每个质因子 $p$；
3. 把所有能被 $p$ 整除的数看成一边；
4. 检查剩下的数能否删除至多一个后，使其 $\gcd$ 大于 $1$。

笨人在实现过程中没有考虑到两两 $\gcd$ 和公共 $\gcd$ 的差异出现过两种错误：
- 误以为 $a_1$ 不互质的数可以放在同一边
- 误以为$a_1$ 和所有数都两两不不互质就只能放中间


## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define For(i,n) for(int i = 1;i <= n; i++)
void solve() {
    int n; cin >> n;
    vector<int>a(n + 1);
    For(i, n) cin >> a[i];
    auto getp = [&](int x) -> vector<int> {
        vector<int> res;
        for(int p = 2; p <= x / p; p++) {
            if(x % p == 0) {
                res.emplace_back(p);
                while(x % p == 0) x /= p;
            }
        }
        if(x > 1) res.emplace_back(x);
        return res;
    };
    auto can = [&](vector<int>&arr) {
        int m = arr.size() - 1;
        if(m < 2) return true;
        vector<int>pre(m + 1), suf(m + 1);
        pre[1] = arr[1];
        suf[m] = arr[m];
        For(i, m - 1) {
            pre[i + 1] = gcd(arr[i + 1], pre[i]);
            suf[m - i] = gcd(arr[m - i], suf[m - i + 1]);
        }
        if(suf[2] > 1 || pre[m - 1] > 1) return true;
        For(i, m - 2) {
            if(gcd(pre[i], suf[i + 2]) > 1) return true;
        }
        return false;
    };
    int G = a[1];
    For(i, n - 1) G = gcd(G, a[i + 1]);
    For(i, n) a[i] /= G;
    string ans = "NO";
    if(can(a)) ans = "YES";
    // a[1]、a[2]不能同时放在中间
    // 所以至少有一侧的公共质因子是a[1]或a[2]的质因子
    vector<vector<int>>pss = {getp(a[1]), getp(a[2])};
    for(auto ps: pss) {
        for(auto p: ps) {
            // 能被p整除的放一边
            // 另一边可以去掉至多一个中间元素
            vector<int>arr = {0};
            For(i, n) {
                if(a[i] % p) arr.emplace_back(a[i]);
            }
            if(can(arr)) ans = "YES";
        }
    }
    cout << ans << "\n";
}
signed main () {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T; cin >> T;
    while(T--) solve();
}
```
