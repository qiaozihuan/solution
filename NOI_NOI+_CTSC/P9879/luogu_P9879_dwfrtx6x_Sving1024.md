继续加训网络流。

一看就是非常典型的集合划分模型，考虑转化成最小割模型。

但是你注意到直接做可能并不是很好做，因为对颜色的要求和方位有关。

我们先考虑最优情况是什么，显然就是黑白染色，这样每个 $2 \times 2$ 的方格都是合法的。

此时如果改变一个格子的颜色，就会使答案减少 $1$。因此我们先黑白染色，然后将格子分成改变颜色和不改变颜色两个集合。这样产生贡献的条件就变成了简单的划分到一个集合了。

因此我们用这种方式建图：
- 对于每个格子建出一个点 $gird_{i,j}$，对于每个 $2 \times 2$ 的方格建出一个点 $pattern_{i, j, 0/1}$ 表示是否都划分到不改变/改变的集合。
- 对于那些已经钦定了颜色的格子，根据其指定的颜色是否和黑白染色后的颜色相同，如果相同则从 $S$ 到 $gird_{i,j}$ 连一条 $+\infty$ 的边表示一定不能改变颜色。不同则连一条到 $T$ 容量为 $+\infty$ 的边表示一定要改变颜色。
- $S$ 向每个 $pattern_{i, j, 0}$ 连一跳容量为 $1$ 的边，并且 $pattern_{i ,j,0}$ 向 $grid_{i ,j},grid_{i ,j+1},grid_{i +1 ,j},grid_{i +1  ,j +1}$ 连一条容量为 $+\infty$ 的边。这样如果四个格子中的任意一个被划分到了改变的集合，$S$ 到 $pattern_{i, j, 0}$ 的边就会成为正向割边，产生 $1$ 的代价。
- $pattern_{i, j, 1}$ 向 $T$ 连一条容量为 $1$ 的边，并且 $grid_{i ,j},grid_{i ,j+1},grid_{i +1 ,j},grid_{i +1  ,j +1}$ 向 $pattern_{i ,j, 1}$ 连一条容量为 $+\infty$ 的边。这样如果四个格子中的任意一个被划分到不变的集合，$pattern_{i, j, 1}$ 到 $T$ 的边就会成为正向割边并产生 $1$ 的代价。

最后算出来最小割之后用 $2(n-1)(m-1)$ 减去最小割即可。

考虑分析复杂度。显然流量最多 $2(n-1)(m-1)$，使用 $O(mf)$ 去分析会发现复杂度是 $O(Tn^2m^2)$ 的。对于开满的情况即使是 $10$ 秒可以都难以通过。因此我们考虑优化。

注意到，所有 $grid_{i, j}$ 的点的边全部都是 $+\infty$，实际上只是充当了一个中继节点的用处。因此我们直接把这部分节点删掉，改成 $pattern_{i, j, 0}$ 直接向 $pattern_{i, j, 1}$ 连边即可，不难发现需要连边的节点是右部点中八连通相邻的节点加上自己。对于钦定了颜色的节点，我们直接把和那条边相连的点和源点或者会先相连的边割掉然后删掉这些节点就行了。这样复杂度就变成了二分图匹配的复杂度。也就是 $O(Tnm\sqrt{nm})$。此时仍然需要注意常数，否则可能通过不了。

输出方案可以直接先把确定的都填上，然后从 $S$ 开始再次 BFS，对于和源点相连的 $pattern$ 节点，填上对应的颜色，剩下的 `?` 位置填上和黑白染色时相反的颜色即可。

参考代码：
```cpp
#include <array>
#include <cassert>
#include <iostream>
#include <queue>
#include <vector>

using uint = unsigned int;

namespace numbers {
    template <typename T>
    T inf() {
        assert(false);
    }

    template <>
    int inf<int>() {
        return 0x3f3f3f3f;
    }

    template <>
    uint inf<uint>() {
        return 0x3f3f3f3f;
    }
} // namespace numbers

namespace solve {
    namespace network {
        struct edge {
            uint src, dest;
            uint vol;
        };

        namespace g {
            using std::vector;

            struct node {
                edge val;
                uint nxt;
            };

            static const uint npos = static_cast<uint>(-1);

            vector<uint> head;
            std::array<node, 100 * 100 * 50> nd;
            uint nxt_pos;

            void init(uint n) {
                head.resize(n);
                std::fill(head.begin(), head.end(), npos);
                nxt_pos = 0;
            }

            void insert(uint pos, const edge &_val) {
                nd[nxt_pos++] = node{_val, head[pos]};
                head[pos] = nxt_pos - 1;
            }

            void insert(uint pos, edge &&_val) {
                nd[nxt_pos++] = node{_val, head[pos]};
                head[pos] = nxt_pos - 1;
            }

            uint next_pos(uint i) { return nd[i].nxt; }

        } // namespace g

        uint s, t;
        uint n;

        std::vector<uint> dis;
        std::vector<uint> cur;

        bool bfs() {
            std::fill(dis.begin(), dis.end(), numbers::inf<uint>());
            std::vector<bool> vis(n);

            std::queue<uint> q;

            q.push(s);
            vis[s] = true;
            dis[s] = 0;

            while (!q.empty()) {
                auto f = q.front();
                q.pop();

                for (uint i = g::head[f]; i != g::npos; i = g::next_pos(i)) {
                    const edge &e = g::nd[i].val;
                    if (!vis[e.dest] && e.vol != 0) {
                        dis[e.dest] = dis[f] + 1;
                        vis[e.dest] = true;
                        q.push(e.dest);
                    }
                }
            }

            cur = g::head;

            return dis[t] != numbers::inf<uint>();
        }

        uint dfs(uint p, uint max_flow) {
            if (p == t || !max_flow) {
                return max_flow;
            }

            uint final_flow = 0;
            for (; cur[p] != g::npos; cur[p] = g::next_pos(cur[p])) {
                const auto &i = cur[p];
                const edge &e = g::nd[i].val;

                if (dis[e.dest] != dis[p] + 1) {
                    continue;
                }

                if (e.vol == 0) {
                    continue;
                }

                auto r = dfs(e.dest, std::min(e.vol, max_flow));
                g::nd[i].val.vol -= r;
                g::nd[i ^ 1].val.vol += r;
                final_flow += r;
                max_flow -= r;

                if (!max_flow) {
                    break;
                }
            }

            return final_flow;
        }

        uint dinic() {
            uint r = 0;
            while (bfs()) {
                r += dfs(s, numbers::inf<uint>());
            }
            return r;
        }

        void init(uint _n, uint _s, uint _t) {
            n = _n;
            s = _s;
            t = _t;
            dis.resize(n);
            cur.resize(n);
            g::init(n);
        }

        void add_edge(uint src, uint dest, uint vol) {
            g::insert(src, {src, dest, vol});
            g::insert(dest, {dest, src, 0});
        }
    } // namespace network

    uint n, m;

    uint index_pattern(uint i, uint j, bool chagne) {
        return (i * (m - 1) + j) * 2 + chagne + 1;
    }

    void solve() {
        std::cin >> n >> m;
        std::vector<std::string> mp(n, std::string(m, '?'));
        network::init((n - 1) * (m - 1) * 2 + 2, 0, (n - 1) * (m - 1) * 2 + 1);
        std::vector<bool> invaild(network::n);
        for (uint i = 0; i < n; i++) {
            std::cin >> mp[i];
            for (uint j = 0; j < m; j++) {
                if (mp[i][j] == '?') {
                    continue;
                    /**
                     * 连两条割开代价为 0 的边。
                     *
                     * 没啥用。
                     */
                }
                bool b = mp[i][j] == 'B';
                bool real = (i + j) & 1;

                const std::array<std::array<int, 2>, 4> mv{
                    std::array<int, 2>{-1, 0},
                    std::array<int, 2>{0, -1},
                    std::array<int, 2>{0, 0},
                    std::array<int, 2>{-1, -1},
                };

                for (uint k = 0; k < 4; k++) {
                    uint new_i = i + mv[k][0], new_j = j + mv[k][1];
                    if (new_i >= n - 1 || new_j >= m - 1) {
                        continue;
                    }
                    if (b == real) {
                        invaild[index_pattern(new_i, new_j, 1)] = true;
                    }
                    else {
                        invaild[index_pattern(new_i, new_j, 0)] = true;
                    }
                }
            }
        }
        uint cnt = (n - 1) * (m - 1) * 2;
        for (uint i = 0; i < n - 1; i++) {
            for (uint j = 0; j < m - 1; j++) {
                for (uint k = 0; k < 2; k++) {
                    if (invaild[index_pattern(i, j, k)]) {
                        cnt--;
                    }
                }
            }
        }

        for (uint i = 0; i < n - 1; i++) {
            for (uint j = 0; j < m - 1; j++) {

                if (!invaild[index_pattern(i, j, 0)]) {
                    network::add_edge(network::s, index_pattern(i, j, 0), 1);
                }

                if (!invaild[index_pattern(i, j, 1)]) {
                    network::add_edge(index_pattern(i, j, 1), network::t, 1);
                }

                /**
                 * 直接割掉对应的边就行了。
                 */

                /**
                 * 中间那层的边完全没用。
                 *
                 * 直接左向右侧连边即可。
                 */
                const std::array<std::array<int, 2>, 9> mv{
                    std::array<int, 2>{-1, 0},  std::array<int, 2>{+1, 0},
                    std::array<int, 2>{0, -1},  std::array<int, 2>{0, +1},
                    std::array<int, 2>{0, 0},   std::array<int, 2>{-1, -1},
                    std::array<int, 2>{-1, +1}, std::array<int, 2>{+1, -1},
                    std::array<int, 2>{+1, +1},
                };

                for (uint k = 0; k < 9; k++) {
                    uint new_i = i + mv[k][0], new_j = j + mv[k][1];
                    if (new_i >= n - 1 || new_j >= m - 1) {
                        continue;
                    }
                    if (invaild[index_pattern(i, j, 0)] ||
                        invaild[index_pattern(new_i, new_j, 1)]) {
                        continue;
                    }
                    network::add_edge(index_pattern(i, j, 0),
                                      index_pattern(new_i, new_j, 1), 1);
                }
            }
        }
        /**
         * 和 S 相连是保持不变，和 T 是变。
         */
        std::cout << cnt - network::dinic() << "\n";
        std::vector<std::string> ans(mp);
        for (uint i = 0; i < n - 1; i++) {
            for (uint j = 0; j < m - 1; j++) {
                if (network::dis[index_pattern(i, j, 0)] !=
                    numbers::inf<uint>()) {
                    /**
                     * 源点不可达。
                     *
                     * 划分至 T。修改。
                     */
                    ans[i][j] = ((i + j) & 1) ? 'B' : 'W';
                    ans[i][j + 1] = ((i + j + 1) & 1) ? 'B' : 'W';
                    ans[i + 1][j] = ((i + j + 1) & 1) ? 'B' : 'W';
                    ans[i + 1][j + 1] = ((i + j) & 1) ? 'B' : 'W';
                }
            }
        }
        for (uint i = 0; i < n; i++) {
            for (uint j = 0; j < m; j++) {
                if (ans[i][j] == '?') {
                    if (mp[i][j] == '?') {
                        ans[i][j] = !((i + j) & 1) ? 'B' : 'W';
                    }
                }
            }
        }
        for (uint i = 0; i < n; i++) {
            std::cout << ans[i] << "\n";
        }
        return;
    }
} // namespace solve

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    uint t;
    std::cin >> t;
    while (t--) {
        solve::solve();
    }
    std::cout << std::flush;
    return 0;
}

```
