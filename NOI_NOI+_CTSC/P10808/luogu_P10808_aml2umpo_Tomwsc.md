有点不是人了啊！升黑吧！

首先将这个式子拆一下，显然把 $f$ 都算出来是不现实的，我们考虑将 $b_j$ 提出来，枚举 $\gcd$。

考虑到直接做 $\gcd$ 是困难的，于是对其进行容斥！题解区里的一车莫反是没必要的，这里提供一个更容易理解的思考方式。

我们枚举 $d$ 作为当前 $\gcd$，将所有的 $d$ 的倍数一起并进来。则这样算会使得 $f$ 对 $d$ 的倍数作为 $\gcd$ 的时候也会有贡献。同理，$d$ 作为 $\gcd$ 的时候，$f$ 在其因数的位置也都产生了贡献，系数分别是 $b_k,k\mid d$，所以此时 $f$ 的系数便是 $b_d-\sum\limits_{k\mid d\land k<d}b_k$。这样便绕过了莫反的部分，而且更加好理解一些吧？

考虑此时我们枚举了 $d$ 且将所有的 $d$ 的倍数并进来形成一个集合 $S$，则我们只需要统计这个点集 $S$ 中的 $f$ 值即可。注意到在原树中，显然只有在 $S$ 中的点才能产生贡献，故我们直接对其建出虚树。而由调和级数的结论，这样的复杂度是有保障的。

此时考虑在虚树上统计答案。设计一个朴素的 DP，$g_{u, i}$ 表示子树 $u$ 中选出的点权最大值为 $i$，转移：

$$
g_{u, i}\leftarrow g_{u, i}+g_{v, i}+g_{u,i}\cdot g_{v, i}+g_{v, i}\cdot \sum_{j=1}^{i - 1}g_{u, j}+g_{u, i}\cdot \sum_{j=1}^{i-1}g_{v, j}
$$

这个转移显然是可以前缀和优化的。那么我们不妨将 DP 数组的第二维丢到一棵权值线段树上，然后在虚树上跑线段树合并。这样可以在线段树合并的同时完成 DP 数组的转移。我们只需要在线段树上对每个 $i$ 维护 $[1, i]$ 的 $g$ 的前缀和即可。

在虚树上计算出 $u$ 的答案之后，显然，其到 $fa_u$ 这段路径上的答案都是不会改变的。故我们可以使用一个树上差分对这段路径加上答案，最后树上前缀和统计一遍即可。

这样的时间复杂度便是 $\mathcal O(n\ln n\log n)$。

我的实现太劣了，用 AI 卡了发常才过/wul。

::::success[Code]
```cpp
#pragma GCC optimize("O3")
#pragma GCC optimize("unroll-loops")

#include <bits/stdc++.h>
using namespace std;

using ll = long long;

constexpr int N = 100000 + 10;
constexpr int P = 998244353;
constexpr int LG = 18;
constexpr int M = N * 21 + 5;

int n, k;
int a[N];
int bmod[N];
int ans[N];

int head[N], to[N << 1], nxt[N << 1], ecnt;
void add_edge(int u, int v) {
    to[++ecnt] = v;
    nxt[ecnt] = head[u];
    head[u] = ecnt;
}

int dfn[N], dep[N], up[LG][N], ord[N], timer;
int euler[N << 1], first[N], etot;
int lg2[N << 1], st[LG][N << 1];

void dfs1(int u, int p) {
    up[0][u] = p;
    dep[u] = dep[p] + 1;
    dfn[u] = ++timer;
    ord[timer] = u;
    euler[++etot] = u;
    first[u] = etot;
    for (int e = head[u]; e; e = nxt[e]) {
        int v = to[e];
        if (v == p) continue;
        dfs1(v, u);
        euler[++etot] = u;
    }
}

void build_lca() {
    for (int j = 1; j < LG; ++j)
        for (int u = 1; u <= n; ++u)
            up[j][u] = up[j - 1][up[j - 1][u]];

    for (int i = 2; i <= etot; ++i)
        lg2[i] = lg2[i >> 1] + 1;

    for (int i = 1; i <= etot; ++i)
        st[0][i] = euler[i];

    for (int j = 1; j < LG; ++j) {
        int len = 1 << j, half = len >> 1;
        for (int i = 1; i + len - 1 <= etot; ++i) {
            int x = st[j - 1][i];
            int y = st[j - 1][i + half];
            st[j][i] = dep[x] < dep[y] ? x : y;
        }
    }
}

inline int LCA(int x, int y) {
    if (x == y) return x;
    int l = first[x], r = first[y];
    if (l > r) swap(l, r);
    int j = lg2[r - l + 1];
    int x1 = st[j][l];
    int y1 = st[j][r - (1 << j) + 1];
    return dep[x1] < dep[y1] ? x1 : y1;
}

namespace Seg {
    int nd;
    int rt[N];
    int ls[M], rs[M], g[M], gg[M], tag[M];

    inline void pushup(int p) {
        int x = g[ls[p]] + g[rs[p]];
        if (x >= P) x -= P;
        g[p] = x;
        x = gg[ls[p]] + gg[rs[p]];
        if (x >= P) x -= P;
        gg[p] = x;
    }

    inline void pushdown(int p) {
        int z = tag[p];
        if (!z) return;

        int l = ls[p];
        if (l) {
            g[l] = (g[l] + 1LL * g[l] * z) % P;
            gg[l] = (gg[l] + 1LL * gg[l] * z) % P;
            tag[l] = (tag[l] + z + 1LL * tag[l] * z) % P;
        }

        int r = rs[p];
        if (r) {
            g[r] = (g[r] + 1LL * g[r] * z) % P;
            gg[r] = (gg[r] + 1LL * gg[r] * z) % P;
            tag[r] = (tag[r] + z + 1LL * tag[r] * z) % P;
        }

        tag[p] = 0;
    }

    int update(int l, int r, int x, int p) {
        if (!p) {
            p = ++nd;
            ls[p] = rs[p] = g[p] = gg[p] = tag[p] = 0;
        }
        if (l == r) {
            g[p] = 1;
            gg[p] = (x % k == 0);
            return p;
        }
        int mid = (l + r) >> 1;
        if (x <= mid) ls[p] = update(l, mid, x, ls[p]);
        else rs[p] = update(mid + 1, r, x, rs[p]);
        pushup(p);
        return p;
    }

    int Merge(int l, int r, int x, int y, int sx, int sy) {
        if (!x || !y) {
            if (x) {
                g[x] = (g[x] + 1LL * g[x] * sy) % P;
                gg[x] = (gg[x] + 1LL * gg[x] * sy) % P;
                tag[x] = (tag[x] + sy + 1LL * tag[x] * sy) % P;
            }
            if (y) {
                g[y] = (g[y] + 1LL * g[y] * sx) % P;
                gg[y] = (gg[y] + 1LL * gg[y] * sx) % P;
                tag[y] = (tag[y] + sx + 1LL * tag[y] * sx) % P;
            }
            return x | y;
        }

        if (l == r) {
            ll nf = (ll)g[x] + g[y]
                  + 1LL * g[x] * g[y]
                  + 1LL * g[x] * sy
                  + 1LL * g[y] * sx;
            g[x] = nf % P;
            gg[x] = (l % k == 0) ? g[x] : 0;
            return x;
        }

        pushdown(x);
        pushdown(y);

        int mid = (l + r) >> 1;
        int lx = g[ls[x]];
        int ly = g[ls[y]];

        ls[x] = Merge(l, mid, ls[x], ls[y], sx, sy);

        int nsx = sx + lx;
        if (nsx >= P) nsx -= P;
        int nsy = sy + ly;
        if (nsy >= P) nsy -= P;

        rs[x] = Merge(mid + 1, r, rs[x], rs[y], nsx, nsy);
        pushup(x);
        return x;
    }
}

namespace FastIO {
	const int BUFSIZE = 1 << 20;
	char ibuf[BUFSIZE], obuf[BUFSIZE];
	int ipos = 0, ilen = 0, opos = 0;

	inline char gc() {
		if (ipos == ilen) {
			ilen = fread(ibuf, 1, BUFSIZE, stdin);
			ipos = 0;
			if (!ilen) return 0;
		}
		return ibuf[ipos++];
	}

	inline void pc(char c) {
		if (opos == BUFSIZE) {
			fwrite(obuf, 1, BUFSIZE, stdout);
			opos = 0;
		}
		obuf[opos++] = c;
	}

	inline bool read(int &x) {
		char c = gc();
		if (!c) return false;
		while (c <= ' ') {
			c = gc();
			if (!c) return false;
		}
		int sgn = 1;
		if (c == '-') {
			sgn = -1;
			c = gc();
		}
		x = 0;
		while (c >= '0' && c <= '9') {
			x = x * 10 + c - '0';
			c = gc();
		}
		x *= sgn;
		return true;
	}

	inline void write(int x) {
		if (!x) {
			pc('0');
			return;
		}
		if (x < 0) {
			pc('-');
			x = -x;
		}
		char stk[20];
		int top = 0;
		while (x) {
			stk[top++] = '0' + x % 10;
			x /= 10;
		}
		while (top) pc(stk[--top]);
	}

	inline void flush() {
		fwrite(obuf, 1, opos, stdout);
		opos = 0;
	}
}

using namespace FastIO;

int vTmp[N << 1 | 1];

int main() {
    read(n);
    read(k);

    for (int i = 1; i < n; ++i) {
        int u, v;
        read(u);
        read(v);
        add_edge(u, v);
        add_edge(v, u);
    }

    for (int i = 1; i <= n; ++i) read(a[i]);

    for (int i = 1; i <= n; ++i) {
        int x;
        read(x);
        bmod[i] = x % P;
    }

    if (k > n) {
        for (int i = 1; i <= n; ++i) {
            write(0);
            pc(i == n ? '\n' : ' ');
        }
        flush();
        return 0;
    }

    dfs1(1, 0);
    build_lca();

    auto cmp_dfn = [](int x, int y) {
        return dfn[x] < dfn[y];
    };

    for (int d = 1; d <= n; ++d) {
        int cd = bmod[d];
        if (!cd) continue;

        if (d * 2 > n) {
            if (a[d] % k == 0) {
                ans[d] += cd;
                if (ans[d] >= P) ans[d] -= P;
            }
            continue;
        }

        int m = 0;
        vTmp[m++] = 1;
        for (int j = d; j <= n; j += d) vTmp[m++] = j;

        sort(vTmp, vTmp + m, cmp_dfn);
        m = unique(vTmp, vTmp + m) - vTmp;

        int old = m;
        for (int i = 0; i + 1 < old; ++i)
            vTmp[m++] = LCA(vTmp[i], vTmp[i + 1]);

        sort(vTmp, vTmp + m, cmp_dfn);
        m = unique(vTmp, vTmp + m) - vTmp;

        for (int i = m - 1; i >= 0; --i) {
            int u = vTmp[i];

            if (u % d == 0) {
                int one = Seg::update(1, n, a[u], 0);
                Seg::rt[u] = Seg::Merge(1, n, one, Seg::rt[u], 0, 0);
            }

            int fa = i ? LCA(vTmp[i], vTmp[i - 1]) : 0;
            int val = 1LL * Seg::gg[Seg::rt[u]] * cd % P;

            ans[u] += val;
            if (ans[u] >= P) ans[u] -= P;

            ans[fa] -= val;
            if (ans[fa] < 0) ans[fa] += P;

            if (i)
                Seg::rt[fa] = Seg::Merge(1, n, Seg::rt[fa], Seg::rt[u], 0, 0);
        }

        for (int i = 0; i < m; ++i) Seg::rt[vTmp[i]] = 0;
        Seg::nd = 0;

        for (int j = d + d; j <= n; j += d) {
            bmod[j] -= cd;
            if (bmod[j] < 0) bmod[j] += P;
        }
    }

    for (int i = n; i >= 2; --i) {
        int u = ord[i];
        int p = up[0][u];
        ans[p] += ans[u];
        if (ans[p] >= P) ans[p] -= P;
    }

    for (int i = 1; i <= n; ++i) {
        write(ans[i]);
        pc(i == n ? '\n' : ' ');
    }

    flush();
    return 0;
}
```
::::
