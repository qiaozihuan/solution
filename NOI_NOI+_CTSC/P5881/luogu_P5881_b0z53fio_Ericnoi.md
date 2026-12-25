# P5881 题解

## 解法


使用线性筛预处理每个数的最小质因数，以便快速分解 $b_i$ 计算 $c_i$。

对于每个 $a_i$，枚举 $k$（$1$ 到 $200$），如果 $k^2$ 能整除 $a_i$，则将试管索引加入 $L[k]$。


将查询离线，按 $x$ 降序排序，便于从大到小处理 $k$。

对于每个查询 $x$，合并所有 $k > x$ 对应的列表 $L[k]$ 中的试管，确保满足 $\operatorname{gcsd}$ 条件。合并用并查集实现。

显然，将必须合并的合并后，其它的分开是最优的。所以合并过程中维护所有集合最大值的和即可。

## 代码实现

```cpp
#include <bits/stdc++.h>
using namespace std;
template <typename T>
inline void read(T &x) {
    x = 0; T f = 1; char ch = getchar();
    while (!isdigit(ch)) {if (ch == '-') f = -1; ch = getchar();}
    while (isdigit(ch)) {x = x * 10 + (ch - '0'); ch = getchar();}
    x *= f;
}
template <typename T>
inline void print(T x, char suf = 0) {
    if (x < 0) {putchar('-'); x = -x;}
    if (x > 9) print(x / 10, 0);
    putchar(x % 10 + '0');
    if(suf) putchar(suf);
}
const int N = 200005;
const int M = 200005;
const int K = 205;
const int B = 20000005;
int n, m;
int a[N], b[N], c[N], x[M];
int minf[B];
int fa[N], max_c[N], tot;
long long sum_score;
vector<int> L[K];
struct Query {
    int x, id;
} q[M];
void euler_sieve(int n) {
    vector<int> primes;
    for (int i = 2; i <= n; i++) {
        if (minf[i] == 0) {
            minf[i] = i;
            primes.push_back(i);
        }
        for (size_t j = 0; j < primes.size() && i * primes[j] <= n; j++) {
            int p = primes[j];
            minf[i * p] = p;
            if (i % p == 0) break;
        }
    }
}
int mx_exp(int x) {
    int res = 0;
    while (x > 1) {
        int p = minf[x];
        int cnt = 0;
        while (minf[x] == p) {
            cnt++;
            x /= p;
        }
        res = max(res, cnt);
    }
    return res;
}
int find(int x) {
    return fa[x] == x ? x : fa[x] = find(fa[x]);
}
void merge(int x, int y) {
    int fx = find(x), fy = find(y);
    if (fx == fy) return;
    tot--;
    sum_score -= max_c[fx] + max_c[fy];
    max_c[fy] = max(max_c[fx], max_c[fy]);
    sum_score += max_c[fy];
    fa[fx] = fy;
}
int main() {
    read(n); read(m);
    for (int i = 1; i <= n; i++) read(a[i]);
    for (int i = 1; i <= n; i++) read(b[i]);
    for (int i = 1; i <= m; i++) read(x[i]);
    euler_sieve(B - 1);
    for (int i = 1; i <= n; i++) {
        c[i] = mx_exp(b[i]);
    }
    for (int i = 1; i <= n; i++) {
        for (int k = 1; k <= 200 && k * k <= a[i]; k++) {
            if (a[i] % (k * k) == 0) {
                L[k].push_back(i);
            }
        }
    }
    for (int i = 1; i <= m; i++) {
        q[i].x = x[i];
        q[i].id = i;
    }
    sort(q + 1, q + m + 1, [](Query a, Query b) {
        return a.x > b.x;
    });
    for (int i = 1; i <= n; i++) {
        fa[i] = i;
        max_c[i] = c[i];
    }
    tot = n;
    sum_score = accumulate(c + 1, c + n + 1, 0LL);
    int k_ptr = 200;
    pair<int, long long> ans[M];
    for (int i = 1; i <= m; i++) {
        int x_val = q[i].x;
        while (k_ptr > x_val) {
            if (L[k_ptr].size() >= 2) {
                int root = L[k_ptr][0];
                for (int j = 1; j < L[k_ptr].size(); j++) {
                    merge(root, L[k_ptr][j]);
                }
            }
            k_ptr--;
        }
        ans[q[i].id] = {tot, sum_score};
    }
    for (int i = 1; i <= m; i++) {
        print(ans[i].first, ' ');
        print(ans[i].second, '\n');
    }
    return 0;
}
```
