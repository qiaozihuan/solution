前言：Splay 大法好！

# Solution

对于此题，明显首先想到是一个维护二维坐标下权值的数据结构题，维护此类的结构貌似根本数不过来：K-D Tree，线段树，树状树组，平衡树……

~~那么本题就到此为止，只需要维护下那一堆点就行了~~

慢着！

我们是不是忘了观察数据范围？观察行列个数 $n, m \le 3\times 10^5$，按刚刚那说法，也就是我们要维护 $9\times 10^{10}$ 个点咯。

开玩笑！空间肯定会爆，于是尝试转换思路。

我们再次想想我们要做什么：

> 查询某一行点的权值，将此点加入最后一列并删除此行该点，将在最后一列且排名为该行数值的点去除并加入该行末尾。

这样，我们真的需要维护那 $9\times 10^{10}$ 个点吗？

事实上是不需要的，同样的，我们把区间看成点并多维护一下左端点和右端点以及左端点的数值。这样，对于在这个区间中的点，我们只需要知道它距左端点的距离，便可以知道它的权值了。

那么我们尝试维护 $3\times 10^5+1$ 个 Splay（事实上别的平衡树也行，但我只会写 Splay），包含各行维护一堆区间，以及最后一列维护所有行的最后一个点，那么只需要进行 Splay 中的查询、加入、删除即可通过本题。对于查询区间中的点，将其拆成左、中、右三个区间（中间的就是一个点），将中间那个提出然后连上左右即可。

时间复杂度 $O(q\log n)$，空间复杂度 $O(n\log m + \log n)$，由于拆区间最多会使维护的一个点变成三个点也就是每次操作最多会使维护点的数量，所以维护的点数不超过 $9\times 10^5$，可以通过本题。

## 代码

注意初始化时每一行都只有一个点（大区间），最后一列有所有行的最后一个点，不断查询、拆点、加入、删除即可。

```cpp

#include <bits/stdc++.h>
using namespace std;
using ll = long long;
constexpr int N = 3e6 + 514;

namespace Otakus {
    int n, m, q;
    int ch[N][2], fa[N], sz[N], len[N], tot;
    ll val[N];
    
    struct Splay
    {
        int rt;

        bool get(int x) { return x == ch[fa[x]][1]; }
        void pushup(int x) { sz[x] = sz[ch[x][0]] + sz[ch[x][1]] + len[x]; }
        void clear(int x) { val[x] = sz[x] = len[x] = fa[x] = ch[x][0] = ch[x][1] = 0; }

        int newnode(ll _v, int _len) {
            ++tot;
            fa[tot] = ch[tot][0] = ch[tot][1] = 0;
            val[tot] = _v;
            sz[tot] = len[tot] = _len;
            pushup(tot);
            return tot;
        }

        void init(ll _v, int _len) {
            rt = newnode(_v, _len);
        }

        void rorate(int x) {
            int y = fa[x], z = fa[y], chk = get(x);
            ch[y][chk] = ch[x][chk ^ 1];
            if (ch[x][chk ^ 1]) fa[ch[x][chk ^ 1]] = y;
            ch[x][chk ^ 1] = y;
            fa[y] = x;
            fa[x] = z;
            if (z) ch[z][y == ch[z][1]] = x;
            pushup(y);
            pushup(x);
        }

        void splay(int x, int goal = 0) {
            if (goal == 0) rt = x;
            while (fa[x] != goal) {
                int f = fa[x], g = fa[fa[x]];
                if (g != goal) {
                    if (get(f) == get(x))
                        rorate(f);
                    else 
                        rorate(x);
                }
                rorate(x);
            }
        }

        ll kth(int k) {
            int cur = rt;
            while (1) {
                if (ch[cur][0] && sz[ch[cur][0]] >= k)
                    cur = ch[cur][0];
                else {
                    k -= sz[ch[cur][0]];
                    if (k <= len[cur]) {
                        splay(cur);
                        return val[cur] + k - 1;
                    }
                    else 
                        k -= len[cur];
                    cur = ch[cur][1];
                }
            }
        }

        int pre() {
            int cur = ch[rt][0];
            if (!cur) return cur;
            while (ch[cur][1]) cur = ch[cur][1];
            splay(cur);
            return cur;
        }

        ll del(int k) {
            ll res = kth(k);
            if (len[rt] == 1) {
                if (!ch[rt][0] && !ch[rt][1]) {
                    clear(rt);
                    rt = 0;
                }
                else if (!ch[rt][0]) {
                    int cur = rt;
                    rt = ch[rt][1];
                    fa[rt] = 0;
                    clear(cur);
                }
                else if (!ch[rt][1]) {
                    int cur = rt;
                    rt = ch[rt][0];
                    fa[rt] = 0;
                    clear(cur);
                }
                else {
                    int cur = rt;
                    int x = pre();
                    fa[ch[cur][1]] = x;
                    ch[x][1] = ch[cur][1];
                    clear(cur);
                    pushup(rt);
                }
                return res;
            }

            k -= sz[ch[rt][0]];
            if (k == 1) {
                len[rt]--;
                val[rt]++;
                pushup(rt);
            }
            else if (k == len[rt]) {
                len[rt]--;
                pushup(rt);
            }
            else {
                int cur = newnode(res + 1, len[rt] - k);
                ch[cur][1] = ch[rt][1];
                fa[ch[rt][1]] = cur;
                len[rt] = k - 1;
                ch[rt][1] = cur;
                fa[cur] = rt;
                pushup(cur);
                pushup(rt);
            }
            return res;
        }

        void ins(ll _v) {
            if (!rt) {
                rt = ++tot;
                val[rt] = _v;
                len[rt] = 1;
                pushup(rt);
                return ;
            }

            int cur = rt;
            while (ch[cur][1]) cur = ch[cur][1];
            ch[cur][1] = ++tot;
            val[tot] = _v;
            len[tot] = 1;
            fa[tot] = cur;
            pushup(tot);
            pushup(cur);
            splay(tot);
        }
    } S[300005];

    void init() {
        cin >> n >> m >> q;
        for (int i = 1; i <= n; i++) {
            S[i].init((i - 1) * (ll)m + 1, m - 1);
            S[0].ins(i * (ll)m);
        }

        while (q--) {
            int x, y;
            cin >> x >> y;

            if (y == m) {
                ll ans = S[0].del(x);
                cout << ans << '\n';
                S[0].ins(ans);
            }
            else {
                ll ans = S[x].del(y);
                cout << ans << '\n';
                S[x].ins(S[0].del(x));
                S[0].ins(ans);
            }
        }
    }
}

int main() {

    //freopen("atten.in", "r", stdin);

    Otakus::init();
    return 0;

}

```
