观察题目，发现一个消息一定会被所有人转发，而且这个人一定只从一个人那里转发出去一次，这等价于一棵树的结构。

接着，求转发途径，即生成树个数，直接 Matrix-Tree 做完了。

下次还填非常简单。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int mod = 1e4 + 7;
int qpow(int a, int b) {
    int res = 1;
    while (b) {
        if (b & 1) res = res * a % mod;
        a = a * a % mod; b >>= 1;
    }
    return res;
}
int getdet(vector<vector<int>>a) {
    int det = 1, n = a.size();
    // for (int i = 0; i < n; ++i)
    //     for (int j = 0; j < n; ++j)
    //         cerr << a[i][j] << " \n"[j == n - 1];
    for (int i = 0; i < n; ++i) {
        int k = -1;
        for (int j = i; j < n; ++j)
            if (a[j][i]) { k = j; break; }
        if (!a[k][i]) return 0;
        if (k != i) det = (mod - det) % mod, swap(a[i], a[k]);
        int inv = qpow(a[i][i], mod - 2); det = det * a[i][i] % mod;
        for (int j = i + 1; j < n; ++j) {
            int mul = a[j][i] * inv % mod;
            for (int k = i; k < n; ++k)
                a[j][k] = (a[j][k] - mul * a[i][k] % mod + mod) % mod;
        }
        // for (int i = 0; i < n; ++i)
        //     for (int j = 0; j < n; ++j)
        //         cerr << a[i][j] << " \n"[j == n - 1];
    }
    return (det % mod + mod) % mod;
}
int main() {
    cin.tie(0)->sync_with_stdio(false);
    int n, m; cin >> n >> m;
    vector<vector<int>>a(n, vector<int>(n));
    for (int i = 0, u, v; i < m; ++i) {
        cin >> u >> v; u--; v--;
        if (u == v) continue;
        a[u][u]++; a[u][v]--;
    }
    // for (int i = 0; i < n; ++i)
    //     for (int j = 0; j < n; ++j)
    //         cerr << a[i][j] << " \n"[j == n - 1];
    vector<vector<int>>b;
    for (int i = 1; i < n; ++i) {
        b.emplace_back();
        for (int j = 1; j < n; ++j)
            b.back().emplace_back((a[i][j] % mod + mod) % mod);
    }
    cout << getdet(b) << endl;
    return 0;
}
```
