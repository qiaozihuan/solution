枚举 $i$，钦定 $a_i=\min_{x=l}^r a_x$。再枚举 $j=\lfloor \dfrac{\max_{x=l}^r a_x}{\min_{x=l}^r a_x} \rfloor$。我们要统计最小值为 $a_i$，最大值在一个范围 $[a_ij, a_i(j+1)-1]$ 内的区间的个数。

对原序列建立 ST 表以快速查询区间最值。最小值为 $a_i$ 的限制，可以二分出最大的可行区间。最大值在一个范围内的限制，差分转化为最大值 $\le k$，同样可以二分出一个区间。两个区间的交即为满足条件的极大区间。设其为 $[L,R]$，则满足条件的区间的个数为 $(i-L+1)(R-i+1)$。

示例代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 300005, M = 20;

template <class T, T (*op)(T, T)>
struct RMQ {
    T a[N][M];
    void build(int* w, int n) {
        for (int i = 1; i <= n; i++)
            a[i][0] = w[i];
        for (int j = 1; j <= 19; j++)
            for (int i = 1; i + (1 << j) - 1 <= n; i++)
                a[i][j] = op(a[i][j - 1], a[i + (1 << (j - 1))][j - 1]);
    }
    int query(int l, int r) {
        int k = __lg(r - l + 1);
        return op(a[l][k], a[r - (1 << k) + 1][k]);
    }
};

int n, ans, a[N], L[N], R[N];

int Max(int x, int y) { return max(x, y); }
int Min(int x, int y) { return min(x, y); }
RMQ<int, Max> mx;
RMQ<int, Min> mn;

signed main() {
    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> a[i];
    mx.build(a, n);
    mn.build(a, n);
    for (int i = 1; i <= n; i++) {
        int lb = 1, rb = i - 1, L = 0;
        while (lb <= rb) {
            int m = (lb + rb) / 2;
            if (mn.query(m, i) < a[i]) L = m, lb = m + 1;
            else rb = m - 1;
        }
        lb = i + 1, rb = n;
        int R = n + 1;
        while (lb <= rb) {
            int m = (lb + rb) / 2;
            if (mn.query(i, m) < a[i]) R = m, rb = m - 1;
            else lb = m + 1;
        }

        for (int j = 1; j <= mx.query(1, n) / a[i]; j++) {
            auto f = [&](int up) {
                int lb = 1, rb = i - 1, LL = i;
                while (lb <= rb) {
                    int m = (lb + rb) / 2;
                    if (mx.query(m, i) <= up) LL = m, rb = m - 1;
                    else lb = m + 1;
                }
                lb = i + 1, rb = n;
                int RR = i;
                while (lb <= rb) {
                    int m = (lb + rb) / 2;
                    if (mx.query(i, m) <= up) RR = m, lb = m + 1;
                    else rb = m - 1;
                }
                return (min(RR, R - 1) - i + 1) * (i - max(LL, L + 1) + 1);
            };

            ans += j * (f(a[i] * (j + 1) - 1) - f(a[i] * j - 1));
        }
    }
    cout << ans + n << endl;
    return 0;
}
```
