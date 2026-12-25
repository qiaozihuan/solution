- 题意：拓扑图的每条边有一个权重。对每个点，求其拓扑图上最深路径，若有多个最深路径，求路径上权值序列字典序最小的一个。

考虑对出度为 $0$ 的点优先做拓扑排序。对一个点 $u$ 考虑其后继 $v_i$，若 $v_i$ 深度大于 $v_j$ 则显然前者更优，若深度一致，则所连边的权重较小者更优。若权重一样，则需考虑 $v_i$ 和 $v_j$ 分别的后继为多少。

这种情况下不可按照后继依次比较，否则会超时。考虑对那些深度为 $k$ 的点进行排名。排名依据依次为 $(\text{最优后继边权重}, \text{最优后继边排名})$（也就是说，深度为 $k$ 的所有点的排名依赖于深度为 $k - 1$ 的点的排名）。那么深度一致的后继点，可以直接选择排名靠前的点。 

复杂度 $O(M + N\log(N))$。



```cpp
#include <bits/stdc++.h>
#include <cstdio>
using namespace std;

typedef long long ll;
const int N = 2e5 + 10;
const int M = 4e5 + 10;
vector<int> e[N];
vector<int> own[N];
vector<int> w[N];

int dep[N];
int out[N];
int nxt[N], ansl[N], rnk[N];
ll sum[N];
int ids[N];

int main() {
    int n, m;
    scanf("%d%d", &n, &m);
    for (int i = 1; i <= m; i++) {
        int u, v, l;
        scanf("%d%d%d", &u, &v, &l);
        e[u].push_back(v);
        w[u].push_back(l);
        own[v].push_back(u);
        out[u]++;
    }
    vector<int> cur_len_nodes;
    vector<int> nxt_len_nodes;
    for (int i = 1; i <= n; i++) {
        if (!out[i]) {
            dep[i] = 1;
            cur_len_nodes.push_back(i);
            sum[i] = 0;
        }
    }
    int cur_len = 1;
    while (!cur_len_nodes.empty()) {
        // 获取长度为 1 的路径...
        ++cur_len;
        for (int v: cur_len_nodes) {
            for (int u: own[v]) {
                if (--out[u] == 0) {
                    nxt_len_nodes.push_back(u);
                    dep[u] = cur_len;
                    ansl[u] = 1e9 + 7;
                }
            }
        }
        for (int u: nxt_len_nodes) {
            for (int i = 0; i < e[u].size(); i++) {
                int v = e[u][i];
                int l = w[u][i];
                if (dep[v] == cur_len - 1) {
                    if (l < ansl[u]) {
                        ansl[u] = l;
                        nxt[u] = v;
                        sum[u] = sum[v] + l;
                    } else if (l == ansl[u] && rnk[v] < rnk[nxt[u]]) {
                        // rnk 针对同级
                        nxt[u] = v;
                        sum[u] = sum[v] + l;
                    }
                }
            }
        }
        int cnt = 0;
        for (int u: nxt_len_nodes) {
            ids[++cnt] = u;
        }
        sort(ids + 1, ids + cnt + 1, [&](const int& a, const int& b) {
            if (ansl[a] != ansl[b])
                return ansl[a] < ansl[b];
            return rnk[nxt[a]] < rnk[nxt[b]];
        });
        for (int i = 1; i <= cnt; i++) {
            rnk[ids[i]] = i;
        }
        swap(cur_len_nodes, nxt_len_nodes);
        nxt_len_nodes.clear();
        // 稍后计算 rnk
    }
    for (int i = 1; i <= n; i++) {
        printf("%d %lld\n", dep[i] - 1, sum[i]);
    }
    return 0;
}


```
