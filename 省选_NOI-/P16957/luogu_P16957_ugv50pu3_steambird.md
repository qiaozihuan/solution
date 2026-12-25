## 思路

一眼没有太好的想法，~~没有部分分就人工制造部分分~~。

### Step 1. 没有修改操作

考虑用每个节点在 $a$ 数组中的下标代替这个节点，于是问题转化为：

- 选择一个根 $i$，使得满足 $p < q$ 且 $q$ 是 $p$ 的祖先的点对 $(p,q)$ 尽可能少。

发现还是不会，~~所以继续制造部分分~~。

#### Step 1a. 固定根

钦定 $i = 1$，则问题转化为一个计数问题。DFS 遍历整棵树，到达节点 $u$ 时需要知道有多少个子节点的编号小于 $u$。

为了避免子树之间相互干扰并保证时间复杂度可接受，可以使用启发式合并结合树状数组统计（树状数组中第 $i$ 个位置表示编号为 $i$ 的节点是否存在），时间复杂度 $O(n \log^2 n)$。

没有学过启发式合并的可以[戳这里](https://oi-wiki.org/graph/dsu-on-tree/)。

#### Step 1b. 换根

考虑根由 $u$ 变为树上与其相邻的 $v$。记以 $1$ 为根时形如 $(u,q)$ 的点对数为 $r_u$，根改为 $v$ 后点对数变为 $r'_u$，$v$ 及其子树内编号小于 $u$ 的节点个数为 $s_{u,v}$。此时：

- $r'_u$ 中需要从 $r_u$ 去除 $s_{u,v}$。
- 以 $v$ 为根时，总答案需要去除 $r_v$，增加 $r'_v = v-1$（因为其余点都在其子树内）。

问题是，如何求 $s_{u,v}$？~~我在这里卡了半个小时~~。

其实，在启发式合并从相邻节点返回前，我们已经使树状数组维护了以该节点为根的子树的信息。由于换根时一定由父亲 $u$ 遍历到儿子 $v$，只需要在返回前额外记录当前树状数组中 $[1,u]$ 内的元素和即可。

### Step 2. 有修改操作

~~又卡了半小时~~。

考虑交换后会发生什么变化。画图举例可知，设 $i < j$，对于 $a_i$ 与 $a_j$ 对应节点的点对，有（这部分结论与其它题解相同）：

- 当且仅当 $a_i$ 对应节点在 $a_j$ 对应节点的子树内时，除为 $a_j$ 祖先的 $a_i$ 孩子及其子树中的节点外，该点对对其余所有节点有 $1$ 的贡献；
- 否则，该点对仅对 $a_j$ 及其子树中的所有节点有 $1$ 的贡献。

实现时可以为每个节点计算 DFS 序，由于上述节点范围都和子树有关，涉及到的 DFS 序是连续的。计算变化时，可以先减去 $i=x,j=x+1$ 对应的贡献，再加上 $i=x+1,j=x$ 对应的贡献。

使用一个线段树支持区间加、全局最小值两种操作即可。

## 代码

```cpp
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;

#define int long long

using state_flag = signed char;

constexpr int N = 4e5+4;
constexpr int ST = 23;
constexpr int SN = 2e6+4; // nonesense!!!
vector<int> tree[N];
int n,q,rfz[N],a[N];

int ncount[N],hson[N],htop[N],dfn[N],dend[N],dtop = 0;
int dfnro[N],dendro[N];
bool is_hson[N];
int depth[N],fatable[N][ST];

int result[N];                      // Number of smaller nodes in subtrees when root is 1
int diffs[N];
long long root_result[N];                 // Answer given root as i = root_result[i]
// Note: total result might be very large

int lowbit(int x) {
    return x & (-x);
}

int maxi(int a, int b) {
    return a > b ? a : b;
}

int mini(int a, int b) {
    return a < b ? a : b;
}

// Because we require 'children with <= t'
class tarray {
    public:
        tarray() {
            reset();
        }

        void reset() {
            memset(data, 0, sizeof(data));
        }

        int query(int x) {
            int total = 0;
            while (x) {
                total += data[x];
                x ^= lowbit(x);
            }
            return total;
        }

        void update(int x, int value) {
            while (x < N) {
                data[x] += value;
                x += lowbit(x);
            }
        }
    private:
        int data[N];
};

tarray ts;

class segtree {
    public:
        segtree() {

        }

        void update(int l, int r, int val) {
#ifndef ONLINE_JUDGE
            // cerr << "[" << l << "," << r << "] += " << val << endl;
#endif
            update(l, r, val, 1, 1, n);
        }

        long long top() {
            return data[1];
        }

    private:

        void pushdn(int cid, int cl, int cr) {
            if (cl < cr) {
                int lch = cid<<1, rch = lch|1;
                data[lch] += pushdown[cid];
                data[rch] += pushdown[cid];
                pushdown[lch] += pushdown[cid];
                pushdown[rch] += pushdown[cid];
                pushdown[cid] = 0;
            }
        }

        void update(int l, int r, int val, int cid, int cl, int cr) {
            if (l > r) return;
            if (l <= cl && r >= cr) {
                data[cid] += val;
                pushdown[cid] += val;
                return;
            }
            pushdn(cid, cl, cr);
            int mid = (cl + cr) >> 1, lch = cid<<1, rch = lch|1;
            update(maxi(l, cl), mini(r, mid), val, lch, cl, mid);
            update(maxi(l, mid+1), mini(r, cr), val, rch, mid+1, cr);
            if (cl < cr) data[cid] = mini(data[lch], data[rch]);
        }

        long long data[SN], pushdown[SN];
};

segtree st;

void dfs1(int cur, int fa) {
    dend[cur] = dfn[cur] = (++dtop);
    ncount[cur] = 1;

    fatable[a[cur]][0] = a[fa];
    depth[a[cur]] = depth[a[fa]] + 1;

    int hmax = -1, hcur = 0;
    for (auto &i : tree[cur]) {
        if (i == fa) continue;
        dfs1(i, cur);
        ncount[cur] += ncount[i];
        if (ncount[i] > hmax) {
            hmax = ncount[i];
            hcur = i;
        }
        if (dend[i] > dend[cur]) dend[cur] = dend[i];
    }
    if (hcur) {
        hson[cur] = hcur; is_hson[hcur] = true;
    }
}

void dfs_fetch(int cur, int fa, state_flag flag) {
    for (auto &i : tree[cur]) {
        if (i == fa) continue;
        dfs_fetch(i, cur, flag);
    }
    ts.update(cur, flag);
}

// Consider 1-root results
// hcall == 0 means that changes to the tree-like array must be withdrawn
// This is in fact slower (dfn might accelerate it)
void dfs2(int cur, int fa, state_flag hcall) {
    for (auto &i : tree[cur]) {
        if (i == fa || i == hson[cur]) continue;
        dfs2(i, cur, 0);
    }
    if (hson[cur]) {
        dfs2(hson[cur], cur, 1);
    }
    ts.update(cur, 1);
    for (auto &i : tree[cur]) {
        if (i == fa || i == hson[cur]) continue;
        dfs_fetch(i, cur, 1);
    }
    root_result[1] += (result[cur] = ts.query(cur-1));
    diffs[cur] = ts.query(fa-1);
    if (hcall == 0) {
        dfs_fetch(cur, fa, -1);
    }
}

void dfs3(int cur, int fa) {
    for (auto &i : tree[cur]) {
        if (i == fa) continue;
        root_result[i] = root_result[cur] - diffs[i] - result[i] + (i-1);
        dfs3(i, cur);
    }
}

void evaluate() {
    dfs1(1, 1);
    dfs2(1, 1, 1);
    dfs3(1, 1);
}

// i appears first in sequence a
// Use dfnro,dendro in this subprocess!
void work(int i, int j, state_flag coeff) {

    auto jumper = [](int source, int step) -> int {
        for (int p = ST-1; p >= 0; p--) {
            if (step & (1<<p)) source = fatable[source][p];
        }
        return source;
    };

    if (depth[i] > depth[j]) {
        int diff = depth[i] - depth[j];
        int ijump = jumper(i, diff);
        if (ijump == j) {
            // Special work
            int iref = jumper(i, diff-1);
            int anfang = dfnro[iref], ende = dendro[iref];
            st.update(1, anfang-1, coeff);
            st.update(ende+1, n, coeff);
            return;
        }
    }

    st.update(dfnro[j], dendro[j], coeff);
}

signed main() {
#ifdef ONLINE_JUDGE
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
#endif

    cin>>n>>q;

    for (int i = 1; i <= n; i++) {
        cin>>a[i];
        rfz[a[i]] = i;
    }
    for (int i = 0; i < n-1; i++) {
        int u,v;
        cin>>u>>v;
        tree[rfz[u]].emplace_back(rfz[v]);
        tree[rfz[v]].emplace_back(rfz[u]);
    }

    evaluate();
    for (int layer = 1; layer < ST; layer++) {
        for (int i = 1; i <= n; i++) {
            fatable[i][layer] = fatable[fatable[i][layer-1]][layer-1];
        }
    }
    for (int i = 1; i <= n; i++) {
        dfnro[a[i]] = dfn[i];
        dendro[a[i]] = dend[i];
        st.update(dfn[i], dfn[i], root_result[i]);
    }
    // cerr<<"dfnro:";
    // for (int i = 1; i <= n; i++) cerr<<dfnro[i]<<' ';
    // cerr<<endl;
    // cerr<<"dendro:";
    // for (int i = 1; i <= n; i++) cerr<<dendro[i]<<' ';
    // cerr<<endl;
    cout<<st.top()<<'\n';
    for (int _i = 0; _i < q; _i++) {
        int x;
        // cerr<<"Query: ";
        cin>>x;
        work(a[x], a[x+1], -1);
        work(a[x+1], a[x], 1);
        swap(a[x], a[x+1]);
        cout<<st.top()<<'\n';
    }

    return 0;
}
```
