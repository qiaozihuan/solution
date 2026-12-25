提供一种不用线段树的神秘做法。

## 思路

首先 DFS 预处理，给每个点赋点权 $w_i$ 使之等于从根到该点的边权异或和，这样可以将边上的异或值问题转化为两点之间的异或值问题。

看到二进制下最大/最小值，往往可以考虑先确定答案的最高位。如果答案最高位为 $2^k$，则可以任意选择 $< 2^k$ 的路径。

从而可以枚举每个 $k \in [0, 20]$，将 $\lfloor w_i / 2^k \rfloor$ 相同且**可以相互到达**（**需要至少有一个 $\lfloor w_i / 2^k \rfloor$ 相同的公共祖先**，否则无法满足第一条传送要求）的点合并到一个连通块中，记 $i$ 所在的对应连通块为 $B(i,k)$。

从根向下 DFS 时，用二进制 Trie 维护所有 $w_i$ 并在每个点对每个 $j \in [0,20]$ 求解满足已经在 Trie 中（即 $i$ 的祖先的点权）的点 $u$，满足：

- $\lfloor w_u / 2^{j+1} \rfloor = \lfloor w_i / 2^{j+1} \rfloor $ 且 $\lfloor w_u / 2^{j} \rfloor \ne \lfloor w_i / 2^{j} \rfloor $（即恰好在第 $j$ 位开始不同）；
- 且 $w_u \operatorname{xor} w_i$ 最小。

此时我们得到了一条 $B(i,k)$ 到 $B(u,k)$ 的**双向边**。求对应连通块中最小的边权（记点为 $i$ 对应的连通块对应最小边权为 $C(i,k)$），即为离开或进入该连通块的最小代价。

求从 $U$ 到 $V$ 的答案时，感性地类比 LCA 的求法（理性论证在其它题解中已经很详细了），我们希望对于尽可能大的 $k$，有 $B(U,k+1) = B(V,k+1)$ 但 $B(U,k) \ne B(V,k)$。从而，最优路径为离开 $B(U,k)$ 再进入 $B(V,k)$（在连通块内的移动不影响答案），答案为 $\max(C(U,k),C(V,k))$。

## 实现细节

在 DFS 过程中，可以用一个 map 统计 $B(u,k)$ 的最高点。在每个点用 Trie 计算出答案后，直接更新连通块信息即可，实际上无需线段树。

另外，这题在以下方面容易写炸：

- DFS 离开一个点时，需要移除 Trie 中的对应记录，并判断是否移除 map 中的最高点（否则无法满足第一条传送要求）。
- 不要忘记双向更新。
- ~~不需要写可持久化 Trie（给每个点统计权值即可）~~。
- ~~下标复杂，不要搞混变量~~。
- ~~不需要实现主函数~~（为方便调试，下面的代码还是给出了主函数）。

## 代码

```cpp
#include <iostream>
#include <vector>
#include <map>
#include <cassert>
using namespace std;

#ifdef ONLINE_JUDGE
#define cerr if(0)cout
#endif 

namespace sg {
    constexpr int N = 5e4+3;
    constexpr int MAXBIT = 20;
    constexpr int INF = 1<<22;
    int p[N], w[N], dfn[N], ende[N], parent[MAXBIT + 1][N], cost[MAXBIT + 1][N], dfid = 1;
    vector<int> tree[N];
    int n;

    struct trie {
        static constexpr int TRIEBIT = 20;

        struct node {
            int r0, r1, cnt = 0, seq = -114514;
            node(int r0 = -1, int r1 = -1) : r0(r0), r1(r1) {}
            int& rfz(int x) { return x ? r1 : r0; }
        };

        trie() {
            d.emplace_back();
        }
        // Return exactly the sequence, or -1 for not found.
        int query(int chain, int cpos, int pos = TRIEBIT, int cur = 0) {
            if (pos < 0) return (cur >= 0 && d[cur].cnt > 0) ? d[cur].seq : -1;
            node& cnode = d[cur];
            int gab = chain & (1<<pos);
            int cref = gab ? 1 : 0;
            int sel = cpos ? cnode.rfz(cref) : cnode.rfz(cref^1);
            if (sel == -1 || d[sel].cnt <= 0) {
                if (cpos >= 0) return -1;   // Not found (because this means compulsory)
                sel = cpos ? cnode.rfz(cref^1) : cnode.rfz(cref);
            }
            return sel == -1 ? -1 : query(chain, cpos-1, pos-1, sel);
        }
        void update(int chain, int wt, int pos = TRIEBIT, int cur = 0) {
            if (pos < 0) {
                d[cur].seq = chain;
                d[cur].cnt += wt;
                return;
            }
            node cnode = d[cur];    // Still reliable
            int cref = chain & (1<<pos) ? 1 : 0;
            int &cr = cnode.rfz(cref);
            if (cr == -1) {
                d.emplace_back();
                cr = d.size() - 1;
            }
            d[cur] = cnode; // Data unrealiable when written back
            update(chain, wt, pos-1, cr);
            d[cur].cnt = d[cr].cnt + (cnode.rfz(cref^1) == -1 ? 0 : d[cnode.rfz(cref^1)].cnt);
            assert(cnode.cnt >= 0); // Guarantee non-negative
        }
        void append(int chain) { update(chain, 1); }
        void remove(int chain) { update(chain, -1); }

        vector<node> d;
    };

    struct sdata {
        int loc, val;
        sdata() {}
        sdata(int loc, int val) : loc(loc), val(val) {}
    };

    trie ts;
    // segtree sg;
    // pair: <bit length, bit data>
    // map<pair<int, int>, vector<sdata> > collection;
    map<pair<int, int>, int> highest;

    void dfs0(int cur) {
        ende[cur] = dfn[cur] = (dfid++);
        for (auto i : tree[cur]) {
            w[i] ^= w[cur];
            dfs0(i);
            ende[cur] = max(ende[cur], ende[i]);
        }
    }

    void uploads(int &target, int val) {
        target = min(target, val);
    }

    void dfs1(int cur) {
        for (int i = 0; i <= MAXBIT; i++) {
            pair<int, int> cinfo = make_pair(i, w[cur] >> i);
            auto finder = highest.find(cinfo);
            // Insert only for the first time i.e. ensure the highest
            if (finder == highest.end()) {
                highest[cinfo] = parent[i][cur] = cur;
            } else {
                if (finder->second >= 0) {
                    parent[i][cur] = finder->second;
                }
                else {
                    finder->second = parent[i][cur] = cur;
                }
            }
            if (parent[i][cur]) cerr << "parent[" << i << "][" << cur << "] = " << parent[i][cur] << endl;
            // The highest different bit being (i)-th (insert by default):
            auto tid = ts.query(w[cur], trie::TRIEBIT - i);
            if (tid != -1) {
                auto kostet = w[cur] ^ tid;
                // collection[cinfo].emplace_back(cur, kostet);
                uploads(cost[i][parent[i][cur]], kostet);

                pair<int, int> opposite = make_pair(i, tid >> i);
                assert(highest.count(opposite));
                uploads(cost[i][highest[opposite]], kostet);
                cerr << "escape[" << i << "][" << cur << "] @root: " << parent[i][cur] << " = (with " << tid << ") " << kostet << endl;
            } else {
                // cerr << "no escape[" << i << "][" << cur << "]\n";
            }
        }
        
        ts.append(w[cur]);
        for (auto i : tree[cur]) {
            dfs1(i);
        }
        ts.remove(w[cur]);

        for (int i = 0; i <= MAXBIT; i++) {
            // Eject
            pair<int, int> cinfo = make_pair(i, w[cur] >> i);
            auto finder = highest.lower_bound(cinfo);
            // Insert only for the first time i.e. ensure the highest
            assert(finder->first == cinfo);
            if (finder->second == cur) {
                finder->second = -1;
            }
        }
    }

    void init() {
        for (int i = 0; i <= MAXBIT; i++) {
            for (int j = 0; j < n; j++) {
                cost[i][j] = INF;
            }
        }

        dfs0(0);
        dfs1(0);
        cerr << "w[] = ";
        for (int i = 0; i < n; i++) cerr << w[i] << ' ';
        cerr << endl;
        
    }

    int query(int u, int v) {
        int k, pu, pv;
        for (k = MAXBIT; k >= 0; k--) {
            if ((pu = parent[k][u]) != (pv = parent[k][v])) break;
        }
        cerr << "kid = " << k << endl;
        if (k < 0) return 0;
        else {
            cerr << "resp. par: " << pu << ";" << pv << endl;
            cerr << "jump. par: " << cost[k][pu] << ";" << cost[k][pv] << endl;
            return max(cost[k][pu], cost[k][pv]);
            // if ((w[u] >> k) != (w[v] >> k)) return min(cost[k][pu], cost[k][pv]);
            // else return max(cost[k][pu], cost[k][pv]);
        }
    }
}

void init(int N, std::vector<int> P, std::vector<int> W) {
    sg::n = N;
    for (int i = 1; i < N; i++) {
        sg::tree[P[i]].emplace_back(i);
        sg::w[i] = W[i];
    }
    sg::init();
}

int minimum_energy(int U, int V) {
    return sg::query(U, V);
}

#ifndef ONLINE_JUDGE
int main() {
    int N,x,Q;
    vector<int> P, W;
    cin>>N;
    P.emplace_back(-1); W.emplace_back(-1);
    for (int i = 1; i < N; i++) {
        cin>>x; P.emplace_back(x);
    }
    for (int i = 1; i < N; i++) {
        cin>>x; W.emplace_back(x);
    }
    init(N, P, W);
    cin>>Q;
    for (int i = 0; i < Q; i++) {
        int u,v;
        cin>>u>>v;
        cout<<minimum_energy(u,v)<<endl;
    }
    return 0;
}
#endif
```
