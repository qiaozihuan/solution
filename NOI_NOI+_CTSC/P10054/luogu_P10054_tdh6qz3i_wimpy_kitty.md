发现这个题目的两种图阈值互不干扰，考虑使用容斥。

首先分别将两个图的边排序，然后去掉不重要的边（即被选了也不会影响任何点对的联通性的边）。发现两个图是一个互补的关系，具体而言对于图 A，他的大小完全取决与 B 的大小，向 A 中加边的后果一定是 B 的大小不增，利用这一点，维护一个双指针，剩下就是如何计算可达点对了。

容斥具体而言就是计算有多少个点对同时在两个图中可达，必然是两个图都在同一个联通块内的节点，那么记 $(i,j)$ 表示一个点在两个图中分别隶属于 $i,j$ 两点，对于 A 中的一次加边 $E(x, y)$，只需要将 $y$ 联通块内的所有点都改为 $(x, j)$ 即可，同理对于 B 图需要维护并查集分裂，那么类似操作就可以解决，对于 $(i, j)$ 点对的数量的维护，可以使用哈希表，代码中实现是手搓的。

联通块合并使用并查集，启发式合并，这样遍历的节点数是线性的，分裂就记录上一次的合并是哪两个位置，因为使用的是 vector，直接从 $x$ 的末尾剔除 $y$ 联通块内的数目个数个点就可以完成分裂。

```cpp
#include <algorithm>
#include <iostream>
#include <climits>
#include <cstring>
#include <cstdio>
#include <vector>
#include <cmath>
#define ll long long
#define P pair <int, int>
#define fi first
#define se second;
#define int long long

using namespace std;
const int N = 2e5 + 9;
const ll mod = 19260817;
const ll base1 = 99991, base2 = 199993; 

int n, A[2], k, fa[N][2], siz[N][2];
ll sum, now, bel[N][2];

vector <int> S[N][2];

struct node {int u, v, w;} e[2][N];
struct Hs {
    int h[mod + 1];
    P loc[mod + 1];

    inline void Insert(int x, int y, int z) {
        ll num = (1ll * x * base1 + 1ll * y * base2) % mod;
        while (loc[num] != P{x, y} && loc[num].fi)
            num = (num + 1) % mod;
        h[num] += z; loc[num] = P{x, y};
    }

    inline int query(int x, int y) {
        ll num = (1ll * x * base1 + 1ll * y * base2) % mod;
        while (loc[num] != P{x, y} && loc[num].fi) num = (num + 1) % mod;
        return h[num];
    }
}H;

inline int cmp(node x, node y) {return x.w < y.w;}
inline void gm(ll &x, ll y) {x = min(x, y);}

inline void init() {
    for (int i = 1; i <= n; i ++) {
        fa[i][0] = fa[i][1] = i;
        siz[i][0] = siz[i][1] = 1;
    }
}
inline int Find(int x, int p) {
    if (fa[x][p] == x)
        return x;
    return fa[x][p] = Find(fa[x][p], p);
}

inline void prework() {
    sort(e[0] + 1, e[0] + A[0] + 1, cmp);
    sort(e[1] + 1, e[1] + A[1] + 1, cmp);
    int cnt1 = 0, cnt2 = 0;
    for (int p = 0; p <= 1; p ++)
        for (int i = 1; i <= A[p]; i ++) {
            if (Find(e[p][i].u, p) == Find(e[p][i].v, p))
                continue;
            e[p][i].u = Find(e[p][i].u, p);
            e[p][i].v = Find(e[p][i].v, p);
            if (siz[e[p][i].u][p] < siz[e[p][i].v][p])
                swap(e[p][i].u, e[p][i].v);
            e[p][++ (p == 0 ? cnt1 : cnt2)] = e[p][i];
            fa[e[p][i].v][p] = e[p][i].u;
            siz[e[p][i].u][p] += siz[e[p][i].v][p];
        }
    A[0] = cnt1; A[1] = cnt2;
    init();
}

signed main() {

    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);

    cin >> n >> A[0] >> A[1] >> k;
    if (k == 0) return cout << 0, 0;

    for (int p = 0; p <= 1; p ++)
        for (int i = 1; i <= A[p]; i ++)
            cin >> e[p][i].u >> e[p][i].v >> e[p][i].w;
    init(); prework();

    for (int i = 1; i <= n; i ++) {
        S[i][0].push_back(i);
        S[i][1].push_back(i);
        bel[i][1] = bel[i][0] = i;
    }

    ll pos2 = 0, ans = INT_MAX;
    for (int i = 1, x, y; i <= A[1]; i ++) {
        pos2 = i;
        x = e[1][i].u, y = e[1][i].v;
        // cerr << x << ' ' << y << endl;
        if (S[x][1].size() < S[y][1].size()) {
            swap(x, y);
            swap(e[1][i].u, e[1][i].v);
        }
        now += S[x][1].size() * S[y][1].size();
        for (auto j: S[y][1]) {
            S[x][1].push_back(j); 
            bel[j][1] = x;
        }

        if (now >= k) break;
    }
    if (now >= k) gm(ans, e[1][pos2].w);
    
    for (int i = 1; i <= n; i ++) H.Insert(i, bel[i][1], 1);

    ll tmp;
    for (int i = 1, x, y; i <= A[0]; i ++) {
        x = e[0][i].u; y = e[0][i].v;
        if (S[x][0].size() < S[y][0].size())
            swap(x, y);
        now += S[x][0].size() * S[y][0].size();
        for (auto j: S[y][0]) {
            S[x][0].push_back(j);

            sum -= H.query(y, bel[j][1]) - 1;
            H.Insert(y, bel[j][1], -1);
            // cerr << j << ' ' << y << ' ' << bel[j][1] << endl;

            bel[j][0] = x;

            tmp = H.query(x, bel[j][1]);
            H.Insert(x, bel[j][1], 1);
            sum += tmp;
        }

        // cerr << i << ' ' << now << ' ' << sum << ' ' << pos2 << endl;

        while (now - sum >= k) {
            gm(ans, e[1][pos2].w + e[0][i].w);
            if (!pos2) break;

            x = e[1][pos2].u; y = e[1][pos2].v;
            for (int j = 1; j <= S[y][1].size(); j ++) {
                tmp = S[x][1][S[x][1].size() - 1];
                
                sum -= H.query(bel[tmp][0], x) - 1;
                H.Insert(bel[tmp][0], x, -1);

                bel[tmp][1] = y;
                
                sum += H.query(bel[tmp][0], y);
                H.Insert(bel[tmp][0], y, 1);

                S[x][1].pop_back();
            }
            now -= S[x][1].size() * S[y][1].size();
            pos2 --;
        }
        // cerr << i << ' ' << now << ' ' << sum << ' ' << pos2 << endl;
    }
    cout << (ans == INT_MAX ? -1 : ans);

    return 0;
}
```
