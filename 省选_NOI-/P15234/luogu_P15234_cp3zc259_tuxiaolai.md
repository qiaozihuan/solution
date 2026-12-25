谁懂那种赛后 2 分钟发现只错了 1 个字符的感受……

# 动态规划 DP
我们先不考虑 $n$ 的大小，用最朴素的 DP 来做。  
由于在第 $i$ 列放置时最多只能影响到第 $i-1$ 列，所以 $dp_i$ 中我们只要记录 3 种情况，即该列全空、全满和填了一半。  
至于动态转移方程暂时先不推了。
# 矩阵加速
考虑到 $n$ 极大，我们不难想到用矩阵加速。

如果没有“善良的小浣熊”的话，就只要一个矩阵快速幂就行了。  
考虑到阻碍（即已填部分），我们最开始也许会想到将阻碍分段，用矩阵快速幂解决段之间的部分，在直接对段求解。虽然应该能做，但会变得非常复杂。

考虑简化问题。每一列也会有全空、全满和填了一半的阻碍。这三种的动态转移方程是不同的，放到矩阵里就是转移矩阵不同，推出三种矩阵后，先找出有阻碍的列，每两列阻碍之间用矩阵快速幂，有阻碍的列则直接矩阵乘法即可。

# 推矩阵
其实这部分本身并不难，唯一的难点在于需考虑重复情况。这里我对第一种矩阵做详细讲解，其余矩阵给出，大家可以自己推一推。

我们考虑一个 $2\times 2$ 的网格，右边一列是当前要考虑的。
## 目标右边全空
无论左边一列是全空还是有一格，我们都需要用单格的去填满左边一列，但实际上这和左边全满是一样的。
$$
\begin{bmatrix}
0 & 0 & 1 \\
\dots & \dots & \dots \\
\dots & \dots & \dots \\
\end{bmatrix}
$$
## 目标右边填一个
同上，如果我们先用单个的去填左边，那和左边全满再填是一样的。只有当左边全空时，我们可以用一个拐角填入。  
而当左边全满时，可以用单个的填上下两个空。
$$
\begin{bmatrix}
0 & 0 & 1 \\
2 & 0 & 2 \\
\dots & \dots & \dots \\
\end{bmatrix}
$$
## 目标右边全满
注意左边全空时先在左边填一个单个再填拐角和左边本就有一个时一样的。
$$
\begin{bmatrix}
0 & 0 & 1 \\
2 & 0 & 2 \\
2 & 1 & 1 \\
\end{bmatrix}
$$

## 其余两个矩阵
当右边本就有一个时。
$$
\begin{bmatrix}
0 & 0 & 0 \\
0 & 0 & 1 \\
1 & 0 & 1 \\
\end{bmatrix}
$$
当右边本就全满时。
$$
\begin{bmatrix}
0 & 0 & 0 \\
0 & 0 & 0 \\
0 & 0 & 1 \\
\end{bmatrix}
$$


最后，注意 $m=0$ 的时候特判。
# AC CODE
```cpp
// ^_~ Accepted  
// All-Kill Automaton   RP++  
// [AC] WA CE RE TLE MLE...  
  
#include <bits/stdc++.h>  
using namespace std;  
using ll = long long;  
  
const ll M = 2e4 + 10, mod = 1e9 + 7;  
  
ll n, m;  
  
struct Mat {  
    ll a[10][10];  
    ll n, m;  
  
    void init(ll m_n, ll m_m) {  
        n = m_n, m = m_m;  
        for (ll i = 1; i <= m_n; i++) {  
            for (ll j = 1; j <= m_m; j++) {  
                a[i][j] = 0;  
            }  
        }  
    }  
  
    Mat operator*(const Mat &rhs) const {  
        Mat res;  
        res.init(n, rhs.m);  
        for (int i = 1; i <= n; i++) {  
            for (int j = 1; j <= rhs.m; j++) {  
                for (int k = 1; k <= m; k++) {  
                    res.a[i][j] += a[i][k] * rhs.a[k][j];  
                    res.a[i][j] %= mod;  
                }  
            }  
        }  
        return res;  
    }  
};  
  
void ksm(Mat &a, Mat b, ll p) {  
    while (p) {  
        if (p & 1) {  
            a = a * b;  
        }  
        b = b * b;  
        p >>= 1;  
    }  
}  
  
struct Node {  
    ll x, y;  
  
    bool operator<(const Node &rhs) const {  
        return y == rhs.y ? x < rhs.x : y < rhs.y;  
    }  
} t[M];  
  
struct Node2 {  
    ll y, cnt;  
};  
  
vector<Node2> v;  
Mat k0, k1, k2;  
Mat ans;  
  
int main() {  
    ios_base::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
  
    ans.init(1, 3);  
    k0.init(3, 3);  
    k1.init(3, 3);  
    k2.init(3, 3);  
  
    k0.a[1][1] = 0, k0.a[2][1] = 0, k0.a[3][1] = 1;  
    k0.a[1][2] = 2, k0.a[2][2] = 0, k0.a[3][2] = 2;  
    k0.a[1][3] = 2, k0.a[2][3] = 1, k0.a[3][3] = 1;  
  
    k1.a[1][1] = 0, k1.a[2][1] = 0, k1.a[3][1] = 0;  
    k1.a[1][2] = 0, k1.a[2][2] = 0, k1.a[3][2] = 1;  
    k1.a[1][3] = 1, k1.a[2][3] = 0, k1.a[3][3] = 1;  
  
    k2.a[1][1] = 0, k2.a[2][1] = 0, k2.a[3][1] = 0;  
    k2.a[1][2] = 0, k2.a[2][2] = 0, k2.a[3][2] = 0;  
    k2.a[1][3] = 0, k2.a[2][3] = 0, k2.a[3][3] = 1;  
  
    ans.a[1][3] = 1;  
  
    cin >> n >> m;  
  
    if (m == 0) {  
        ksm(ans, k0, n);  
        cout << ans.a[1][3] << endl;  
        return 0;  
    }  
  
    for (ll i = 1; i <= m; i++) {  
        cin >> t[i].x >> t[i].y;  
    }  
    sort(t + 1, t + m + 1);  
  
    for (ll i = 1; i <= m; i++) {  
        if (i == 1 || t[i].y != t[i - 1].y) {  
            v.push_back({t[i].y, 0});  
        }  
        v.back().cnt++;  
    }  
  
    ksm(ans, k0, v[0].y - 1);  
  
    if (v[0].cnt == 1) {  
        ans = ans * k1;  
    } else {  
        ans = ans * k2;  
    }  
  
    for (ll i = 1; i < v.size(); i++) {  
        ksm(ans, k0, v[i].y - v[i - 1].y - 1);  
        if (v[i].cnt == 1) {  
            ans = ans * k1;  
        } else {  
            ans = ans * k2;  
        }  
    }  
  
    ksm(ans, k0, n - v.back().y);  
  
    cout << ans.a[1][3] << endl;  
    return 0;  
}
```
