## 分析
题目大意：给你一些单词，用这些单词拼出一个长为 $L$ 的大串，要求大串中不能出现一些另外给定的单词（禁忌词汇），问有多少种拼法，相同大串若由不同单词拼成算不同拼法。

观察数据，发现后 $4$ 组数据有特殊性质，而前面的数据 $L$ 不大，考虑这两类数据点分别处理。

## Subtask 1

对禁忌词汇建出 AC 自动机，然后设 $f_{i,j}$ 表示当前拼成的串 长度为 $i$，在 trie 图上节点编号为 $j$ 的节点上时的方案数。

我们暴力枚举后面拼的单词 $k$，然后检验在 trie 图上从 $j$ 号节点沿着单词 $k$ 走到达的节点 $to_{j,k}$ 是否为非法节点（禁忌词汇）。如果不是，则 $f_{i+len{k},to_{j,k}} += f_{i,j}$。

而 $to_{i,j}$ 可以预处理。总时间复杂度 $O(NL\sum{\lvert S\rvert})$。

```cpp
int DP() {
    f[0][0] = 1;
    for(int i = 0; i < l; i++) {
        for(int j = 0; j <= tot; j++) {
            for(int k = 1; k <= n; k++) {
                if(i + len[k] > l || to[j][k] == -1) continue ;
                (f[i+len[k]][to[j][k]] += f[i][j]) %= mod;
            }
        }
    }
    int ans = 0;
    for(int i = 0; i <= tot; i++) (ans += f[l][i]) %= mod;
    return ans;
}
```

`tot` 为字典树上节点数。

## Subtask 2

这一部分的基本单词长度不大于 $2$，也就是上述式子中的 $len_k\leq2$。此时我们可以使用矩阵加速递推。

我们将 $f_{i,0\sim tot}$ 和 $f_{i-1,0\sim tot}$ 全都塞到列向量里一起转移。如下图所示，矩阵大小应为 $2(tot+1)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/su1mm9e6.png)

直接计算 $T^L$ 并乘上初始的列向量（$T$ 为转移矩阵）。时间复杂度 $O(tot^3\log L)$。

```cpp
int Sub2() {
    Matrix ans; ans.n = 2 * (tot + 1), ans.m = 2 * (tot + 1);
    memset(ans.a, 0, sizeof(ans.a));
    for(int i = 1; i <= tot + 1; i++) ans.a[i+tot+1][i] = 1;
    for(int i = 1; i <= tot + 1; i++) {
        for(int j = 1; j <= n; j++) {
            if(len[j] == 1) {
                int x = to[i-1][j];
                if(x != -1) ans.a[x+1][i]++;
            }
            else {
                int x = to[i-1][j];
                if(x != -1) ans.a[x+1][i+tot+1]++;
            }
        }
    }
    ans = qpow(ans, l); int ret = 0;
    for(int i = 1; i <= tot + 1; i++) (ret += ans.a[i][1]) %= mod;
    return ret;
}
```

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod = 1e9 + 7, N = 215;
struct Node { int ch[26], cnt, fail, ans, in; bool vis; } tr[N]; int tot; queue <int> q;
void Insert(string s) {
    int p = 0, n = s.size(); s = '@' + s;
    for(int i = 1; i <= n; i++) {
        int c = s[i] - 'a';
        if(!tr[p].ch[c]) tr[p].ch[c] = ++tot;
        p = tr[p].ch[c];
    }
    tr[p].vis = true;
}
void Build() {
    for(int c = 0; c < 26; c++) if(tr[0].ch[c]) q.push(tr[0].ch[c]);
    while(!q.empty()) {
        int u = q.front(); q.pop(); tr[u].vis |= tr[tr[u].fail].vis;
        for(int c = 0; c < 26; c++) {
            if(tr[u].ch[c]) {
                tr[tr[u].ch[c]].fail = tr[tr[u].fail].ch[c];
                tr[tr[tr[u].fail].ch[c]].in++;
                q.push(tr[u].ch[c]);
            }
            else tr[u].ch[c] = tr[tr[u].fail].ch[c];
        }
    }
}
string s[N]; int to[N][N], n, m, l, len[N], f[N][N];
void Init() {
    for(int i = 0; i <= tot; i++) {
        for(int j = 1; j <= n; j++) {
            int p = i;
            if(tr[i].vis) to[i][j] = -1;
            for(int k = 1; k <= len[j]; k++) {
                int c = s[j][k] - 'a'; p = tr[p].ch[c];
                if(tr[p].vis) to[i][j] = -1;
            }
            if(to[i][j] != -1) to[i][j] = p;
        }
    }
}
struct Matrix {
    int n, m, a[N][N];
    Matrix operator * (const Matrix &r) const {
        Matrix ret; ret.n = n, ret.m = r.m; memset(ret.a, 0, sizeof(ret.a));
        for(int i = 1; i <= n; i++)
            for(int j = 1; j <= r.m; j++)
                for(int k = 1; k <= m; k++)
                    (ret.a[i][j] += a[i][k] * 1ll * r.a[k][j] % mod) %= mod;
        return ret;
    }
} ;
Matrix qpow(Matrix a, int b) {
    Matrix ret; ret.n = a.n, ret.m = a.n; memset(ret.a, 0, sizeof(ret.a));
    for(int i = 1; i <= ret.n; i++) ret.a[i][i] = 1;
    while(b) {
        if(b&1) ret = ret * a;
        a = a * a; b >>= 1;
    }
    return ret;
}
int DP() {
    f[0][0] = 1;
    for(int i = 0; i < l; i++) {
        for(int j = 0; j <= tot; j++) {
            for(int k = 1; k <= n; k++) {
                if(i + len[k] > l || to[j][k] == -1) continue ;
                (f[i+len[k]][to[j][k]] += f[i][j]) %= mod;
            }
        }
    }
    int ans = 0;
    for(int i = 0; i <= tot; i++) (ans += f[l][i]) %= mod;
    return ans;
}
int Sub2() {
    Matrix ans; ans.n = 2 * (tot + 1), ans.m = 2 * (tot + 1);
    memset(ans.a, 0, sizeof(ans.a));
    for(int i = 1; i <= tot + 1; i++) ans.a[i+tot+1][i] = 1;
    for(int i = 1; i <= tot + 1; i++) {
        for(int j = 1; j <= n; j++) {
            if(len[j] == 1) {
                int x = to[i-1][j];
                if(x != -1) ans.a[x+1][i]++;
            }
            else {
                int x = to[i-1][j];
                if(x != -1) ans.a[x+1][i+tot+1]++;
            }
        }
    }
    ans = qpow(ans, l); int ret = 0;
    for(int i = 1; i <= tot + 1; i++) (ret += ans.a[i][1]) %= mod;
    return ret;
}
int main() {
    scanf("%d%d%d", &n, &m, &l);
    for(int i = 1; i <= n; i++) {
        cin >> s[i]; len[i] = s[i].size();
        s[i] = '@' + s[i];
    }
    for(int i = 1; i <= m; i++) { string t; cin >> t; Insert(t); }
    Build(); Init();
    if(l <= 100) printf("%d\n", DP());
    else printf("%d\n", Sub2());
    return 0;
}
```
