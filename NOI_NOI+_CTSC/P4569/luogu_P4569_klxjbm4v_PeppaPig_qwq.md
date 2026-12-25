AC 自动机 + 概率 dp + 矩阵加速

首先，将所有禁忌串插入 AC 自动机。可以列出 dp 方程。定义 $f_{i,j}$ 表示一个长为 $i$ 的字符串匹配到了 $j$ 点禁忌伤害的期望值。思考转移方程。定义 $ch_{i,j}$ 表示自动机上 $i$ 点向 $j$ 字符的儿子，$end_i$ 表示自动机上以 $i$ 节点结尾的字符串个数，则转移方程应该是 $\frac{f_{i,j}+end_{ch_{j,k}}}{alphabet}\xrightarrow{+} f_{i+1,ch_{j,k}}$

可是，如果到了一个单词的末尾，会跳到 $fail$，而这种情况不合法，并且答案也统计不了。所以对于自动机上字符串结尾的点，转移方程为 $\frac{f_{i,j}}{alphabet}\xrightarrow{+} f_{i+1,ch_{0}}$ 并且  $f_{i,j}\xrightarrow{+}ans$

最后，用矩阵快速幂优化，即可。

还有，可以把矩阵开大一点，最外面存答案，就可以顺带统计答案了。

code：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int Pig = 1e2 + 10;
typedef long double d;
typedef long long ll;
ll n, l;
d alpha;
struct matrix {
    d da[Pig][Pig];
    ll n, m;
    matrix() = default;
    matrix(ll n, ll m, bool flag = 0) {
        this->n = n;
        this->m = m;
        for (int i = 0; i < n; i++) {
             for (int j = 0; j < m; j++) {
                 da[i][j] = 0;
             }
        }
        if (flag) {
            for (ll i = 0; i < n; i++)
                da[i][i] = 1;
        }
    }
    d *operator[](ll i) {
        return da[i];
    }
    matrix operator*(matrix a) {
        matrix res(n, a.m);
        for (ll i = 0; i < n; i++) {
            for (ll k = 0; k < m; k++) {
                d cur = da[i][k];
                for (ll j = 0; j < a.m; j++) {
                    res[i][j] += cur * a[k][j];
                }
            }
        }
        return res;
    }
};
ostream &operator<<(ostream &out, matrix a) {
    for (ll i = 0; i < a.n; i++) {
        for (ll j = 0; j < a.m; j++) {
            out << setw(5) << a[i][j] << ' ';
        }
        out << '\n';
    }
    return out;
}
matrix operator^(matrix a, ll n) {
    matrix res(a.n, a.n, 1);
    while (n) {
        if (n & 1)
            res = res * a;
        a = a * a;
        n >>= 1;
    }
    return res;
}
struct ac_automaton {
    ll tr[Pig][26], end_[Pig], fail[Pig], cnt = 0, val[Pig];
    ac_automaton() {
        memset(tr, 0, sizeof(tr));
        memset(end_, 0, sizeof(end_));
        memset(val, 0, sizeof(val));
        memset(fail, 0, sizeof(fail));
    }
    void insert(string n) {
        ll p = 0;
        for (auto v : n) {
            if (!tr[p][v - 'a'])
                tr[p][v - 'a'] = ++cnt;
            p = tr[p][v - 'a'];
        }
        end_[p] = 1;
    }
    void build() {
        queue<ll> q;
        for (ll i = 0; i < 26; i++) {
            if (tr[0][i])
                q.emplace(tr[0][i]);
        }
        while (!q.empty()) {
            ll p = q.front();
            q.pop();
            for (ll i = 0; i < 26; i++) {
                if (tr[p][i]) {
                    fail[tr[p][i]] = tr[fail[p]][i];
                    q.push(tr[p][i]);
                } else {
                    tr[p][i] = tr[fail[p]][i];
                }
            }
            end_[p] |= end_[fail[p]];
        }
    }
};
ac_automaton ac;
matrix graph, init(1, 0);
int main() {
    cin >> n >> l >> alpha;
    for (ll i = 0; i < n; i++) {
        string s;
        cin >> s;
        ac.insert(s);
    }
    ac.build();
    init.m = graph.n = graph.m = ac.cnt + 2;
    d cur = d(1.0) / alpha;
    for (ll i = 0; i < ac.cnt; i++) {
        for (ll j = 0; j < alpha; j++) {
            if (ac.end_[ac.tr[i][j]]) {
                graph[i][0] += cur;
                graph[i][ac.cnt + 1] += cur;
            } else {
                graph[i][ac.tr[i][j]] += cur;
            }
        }
    }
    init[0][0] = graph[ac.cnt + 1][ac.cnt + 1] = d(1.0);
    graph = graph ^ l;
    init = init * graph;
    printf("%.10Lf", init[0][ac.cnt + 1]);
    return 0;
}
```
