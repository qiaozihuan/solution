判断一个字符串是否合法是简单的，[左转 AC 自动机模板](https://www.luogu.com.cn/problem/P5357)。但要让我们对这样的长度为 $n$ 的字符串计数。这相当于在 AC 自动机把所有不合法的结点（即这个结点所代表的字符串的后缀中有禁忌字符串）标记，然后从根节点上开始游走 $n$ 步且不经过不合法结点的方案数。

把整个 AC 自动机看作一个图，我们定义一个邻接矩阵 $A$，且 $A_{i,j}$ 表示从点 $i$ 走到点 $j$ 的方案数，每次枚举 AC 自动机上一个点 $i$，枚举它下一个填哪个字母，对应结点为 $j$，若 $i$ 与 $j$ 都合法则 $A_{i,j}$ 加一。

根据邻接矩阵的幂的意义，$A^n$ 记录图上任意两点 $u$ 到 $v$ 恰好经过 $n$ 条边的路径数，做 $B \leftarrow A^n$，输出所有 $B_{0,i}$ 的和即可。

时间复杂度 $O(k^3 \log n)$，其中 $k$ 表示 AC 自动机结点数。

:::success[CODE]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 105, mod = 1e+9 + 7;
int tot, n, ZJG;
int ch[maxn][26], fail[maxn];
bool a[maxn];
queue<int> q;
inline void insert(string s) {
    int cur = 0;
    for (char i : s) {
        int j = i - 'a';
        if (!ch[cur][j]) ch[cur][j] = ++tot;
        cur = ch[cur][j];
    }
    a[cur] = 1;
}
inline void build() {
    for (int i = 0; i < 26; i++) {
        if (ch[0][i]) q.push(ch[0][i]);
    }
    while (!q.empty()) {
        int p = q.front();
        q.pop();
        for (int i = 0; i < 26; i++) {
            int j = ch[p][i];
            if (j) {
                fail[j] = ch[fail[p]][i];
                a[j] |= a[fail[j]];
                q.push(j);
            } else ch[p][i] = ch[fail[p]][i];
        }
    }
}
struct M {
    int a[maxn][maxn];
    M () {
        memset(a, 0, sizeof(a));
    }
    inline void reset() {
        for (int i = 0; i <= tot; i++) a[i][i] = 1;
    }
};
inline M operator * (const M &x, const M &y) {
    M res;
    for (int i = 0; i <= tot; i++) {
        for (int k = 0; k <= tot; k++) {
            for (int j = 0; j <= tot; j++) {
                res.a[i][j] = (res.a[i][j] + x.a[i][k] * y.a[k][j] % mod) % mod;
            }
        }
    }
    return res;
}
inline M qpow(M x, int y) {
    M res;
    res.reset();
    while (y) {
        if (y & 1) res = res * x;
        x = x * x;
        y >>= 1;
    }
    return res;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> ZJG;
    while (ZJG--) {
        int zjG;
        cin >> zjG;
        string zjg;
        cin >> zjg;
        insert(zjg);
    }
    build();
    M ZjG;
    for (int i = 0; i <= tot; i++) {
        if (!a[i]) {
            for (int j = 0; j < 26; j++) {
                int zJg = ch[i][j];
                if (!a[zJg]) {
                    ZjG.a[i][zJg]++;
                }
            }
        }
    }
    ZjG = qpow(ZjG, n);
    int ans = 0;
    for (int i = 0; i <= tot; i++) ans = (ans + ZjG.a[0][i]) % mod;
    cout << ans;
    return 0;
}
```

:::
