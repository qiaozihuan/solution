**这是由 AI 翻译的官方题解**

**基本建模：** 国家结构是一棵树。以城市 $v$ 为中心定义的“区域”等价于树中以 $v$ 为根的**子树**。下文全部用图（树）的术语描述：$a_x$ 表示节点 $x$ 上写的数；一次“迁移”指交换节点 $x$ 与 $y$ 的数值。

记 $sz_v$ 为子树 $v$ 中的节点数，且下文出现的除法全部为整数除法。

**中位数刻画：** 子树 $v$ 的中位数等于 $x$ 当且仅当：

- 子树 $v$ 中存在数值 $x$；
- 子树中小于 $x$ 的数的个数为 $sz_v/2$；
- 子树中大于 $x$ 的数的个数为 $(sz_v-1)/2$。

固定一个子树 $v$，讨论哪些 $x$ 会使该子树“好”。引入：

- 数组 $A$：整棵树所有节点值排序后的结果；
- 数组 $B$：子树 $v$ 内所有节点值排序后的结果；
- 两数组均为 1-indexed，并设 $A[0]=-inf,\ A[n+1]=+inf$。

#### 1）对 $x$ 的第一层限制（全局可行性）

若 $x\le A[sz_v/2]$，无论进行多少次“迁移”，子树里小于 $x$ 的数量都不可能达到 $sz_v/2$，因此不行。  
若 $x> A[n+1-(sz_v-1)/2]$，则子树里大于 $x$ 的数量始终不足 $(sz_v-1)/2$，也不行。

因此第一层限制为：

$ A[sz_v/2] < x < A[n+1-(sz_v-1)/2] $。

并且对所有满足该不等式、且确实出现在 $A$ 中的 $x$，在“迁移次数足够多”（例如 $k=n$）时，子树 $v$ 都可以变为“好”。

#### 2）对 $x$ 的第二层限制（最少迁移次数）

记 $L[x]$ 为：在 $x$ 存在于整棵树中的前提下，使子树 $v$ 变“好”所需的最少“迁移”次数。只对满足第一层限制的 $x$ 讨论 $L[x]$。

令 $mid=sz_v/2+1$。若完全不迁移，则子树中位数就是 $B[mid]$，因此 $L[B[mid]]=0$。

接下来证明：对任意 $m>0$，若 $B[mid-m]\le x\le B[mid+m]$，则 $L[x]\le m$，且端点满足 $L[B[mid-m]]=L[B[mid+m]]=m$。进一步可得到更精确的结论：

- 对任意 $m>0$，对所有 $B[mid+m-1]<x\le B[mid+m]$，都有 $L[x]=m$：此时子树中小于 $x$ 的数比需要的多 $m$ 个，于是把子树中这 $m$ 个“小于 $x$ 的数”与子树外 $m$ 个“大于等于 $x$ 的数”交换；若 $x$ 不在子树中，则优先把 $x$ 换进来。
- 对任意 $m>0$，对所有 $B[mid-m]\le x< B[mid-m+1]$，也有 $L[x]=m$。其中：
  - 若 $x=B[mid-m]$，则小于 $x$ 的数比需要的少 $m$ 个，而 $x$ 已在子树中，所以 $m$ 次交换足够；
  - 若 $B[mid-m]<x<B[mid-m+1]$，则小于 $x$ 的数比需要的少 $m-1$ 个，但由于 $x$ 不在子树中，需要额外一次“迁移”把 $x$ 与子树中某个大于 $x$ 的数交换进来，因此总共仍需 $m$ 次。

由此第二层限制为：

$ B[mid-k]\le x\le B[mid+k] $，其中 $mid=sz_v/2+1$。

#### 3）合并得到“好”的 $x$ 的范围与回答查询

因此，固定子树 $v$ 时，使其“好”的所有 $x$ 就是两个区间的交集：

- $[A[sz_v/2]+1,\ A[n+1-(sz_v-1)/2]-1]$；
- $[B[mid-k],\ B[mid+k]]$。

算法思路是：对每个子树都求出它对应的“可行 $x$ 区间”，那么一次询问 $x$ 的答案就是“有多少个区间与 $x$ 相交”，即统计有多少子树对该 $x$ 为“好”。

- **$O(n^2+m\log n)$ 做法：** 计算 $A$ 与所有 $sz$；枚举每个节点 $v$，构造并排序其子树数组 $B$，按公式得到该子树的可行区间；最后“统计有多少区间与点 $x$ 相交”是经典问题，可通过统计右端点 $<x$ 的区间数或左端点 $>x$ 的区间数来间接得到，相交的就是其余区间。
- **$O(n\log n+m)$ 或 $O(n\log n+m\log n)$ 做法：** 注意我们在 $B$ 中只需要两项 $B[mid-k]$ 与 $B[mid+k]$。若写出树的欧拉序得到数组 $C$，则任意子树对应 $C$ 的一个连续子数组，而 $B$ 就是该子数组的排序结果。问题转化为：在 $C$ 的某段区间内求第 $(mid-k)$ 小与第 $(mid+k)$ 小元素。该问题可用**可持久化线段树**解决：对 $C$ 的每个前缀维护一版线段树，则区间 $[l,r]$ 的信息可由版本 $r$ 与版本 $l-1$ 的差得到。

**这是由 AI 根据官方题解编写的可以通过本题测试数据的代码，仅用作学习交流。**

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

struct PST {
    struct Node {
        int l = 0, r = 0;
        int sum = 0;
    };
    int n;                    // value domain: [1..n]
    vector<Node> tr;          // node pool
    vector<int> root;         // root[i] = version for prefix i

    PST(int n_, int reserve_nodes) : n(n_) {
        tr.reserve(reserve_nodes);
        tr.push_back(Node()); // index 0 = null
    }

    int cloneNode(int x) {
        tr.push_back(tr[x]);
        return (int)tr.size() - 1;
    }

    int update(int prev, int l, int r, int pos) {
        int cur = cloneNode(prev);
        tr[cur].sum += 1;
        if (l == r) return cur;
        int mid = (l + r) >> 1;
        if (pos <= mid) tr[cur].l = update(tr[prev].l, l, mid, pos);
        else tr[cur].r = update(tr[prev].r, mid + 1, r, pos);
        return cur;
    }

    // kth smallest in multiset represented by (rroot - lroot), k is 1-indexed
    int kth(int rroot, int lroot, int l, int r, int k) const {
        if (l == r) return l;
        int leftCount = tr[tr[rroot].l].sum - tr[tr[lroot].l].sum;
        int mid = (l + r) >> 1;
        if (k <= leftCount) return kth(tr[rroot].l, tr[lroot].l, l, mid, k);
        return kth(tr[rroot].r, tr[lroot].r, mid + 1, r, k - leftCount);
    }
};

struct Fenwick {
    int n;
    vector<int> bit;
    Fenwick(int n_=0): n(n_), bit(n_+1,0) {}
    void add(int i, int v){
        for (; i<=n; i+= i&-i) bit[i]+=v;
    }
    long long sumPrefix(int i) const{
        long long s=0;
        for (; i>0; i-= i&-i) s+=bit[i];
        return s;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    int k;
    int g;
    cin >> n >> k >> g;

    vector<ll> a(n + 1);
    for (int i = 1; i <= n; i++) cin >> a[i];

    vector<vector<int>> adj(n + 1);
    for (int i = 0; i < n - 1; i++) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    // coordinate compress values to ranks 1..n
    vector<ll> sortedVals;
    sortedVals.reserve(n);
    for (int i = 1; i <= n; i++) sortedVals.push_back(a[i]);
    sort(sortedVals.begin(), sortedVals.end());
    // unique guaranteed by statement
    unordered_map<ll,int> rankOf;
    rankOf.reserve(n*2);
    rankOf.max_load_factor(0.7f);
    for (int i = 0; i < n; i++) rankOf[sortedVals[i]] = i + 1;

    vector<int> valRank(n + 1);
    for (int i = 1; i <= n; i++) valRank[i] = rankOf[a[i]];

    // Euler tour to map subtree to contiguous segment
    vector<int> tin(n + 1), tout(n + 1), euler(n + 1), parent(n + 1, 0), sz(n + 1, 0);
    int timer = 0;
    vector<int> st;
    st.reserve(n);

    // iterative DFS to avoid recursion depth issues
    vector<int> it(n + 1, 0);
    st.push_back(1);
    parent[1] = -1;
    vector<int> order; order.reserve(n);

    // stack simulating recursion: first time enter, then process children, then exit
    vector<int> stack;
    stack.push_back(1);
    parent[1] = 0;

    vector<int> state; // 0 enter, 1 exit
    state.push_back(0);

    while (!stack.empty()) {
        int v = stack.back();
        int sstate = state.back();
        stack.pop_back();
        state.pop_back();

        if (sstate == 0) {
            tin[v] = ++timer;
            euler[timer] = v;
            // schedule exit
            stack.push_back(v);
            state.push_back(1);
            // push children enter
            for (int i = (int)adj[v].size()-1; i >= 0; --i) {
                int to = adj[v][i];
                if (to == parent[v]) continue;
                parent[to] = v;
                stack.push_back(to);
                state.push_back(0);
            }
        } else {
            tout[v] = timer;
        }
    }

    // compute subtree sizes using reverse euler order
    for (int i = 1; i <= n; i++) sz[i] = 1;
    for (int i = n; i >= 1; i--) {
        int v = euler[i];
        if (parent[v] > 0) sz[parent[v]] += sz[v];
    }

    // Build PST over Euler order values
    // node pool: about n * log2(n) * 2
    int reserve_nodes = (int)(n * 20LL + 5);
    PST pst(n, reserve_nodes);
    pst.root.assign(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        int node = euler[i];
        int r = valRank[node];
        pst.root[i] = pst.update(pst.root[i-1], 1, n, r);
    }

    auto subtreeKthRank = [&](int v, int kth)->int{
        int L = tin[v], R = tout[v];
        int rroot = pst.root[R];
        int lroot = pst.root[L-1];
        return pst.kth(rroot, lroot, 1, n, kth);
    };

    // For each subtree, compute feasible rank interval [L,R]
    vector<vector<int>> addAt(n + 2); // addAt[L] push R
    addAt.assign(n + 2, {});
    addAt.shrink_to_fit();
    addAt.assign(n + 2, {});

    int intervalCount = 0;
    for (int v = 1; v <= n; v++) {
        int szz = sz[v];
        int mid = szz / 2 + 1;

        // global feasible ranks
        int glL = szz / 2 + 1;
        int glR = n - (szz - 1) / 2;

        // local feasible ranks from subtree order statistics (with -inf/+inf extension)
        int locL, locR;

        int leftPos = mid - k;
        int rightPos = mid + k;

        if (leftPos < 1) locL = 1;
        else locL = subtreeKthRank(v, leftPos);

        if (rightPos > szz) locR = n;
        else locR = subtreeKthRank(v, rightPos);

        int L = max(glL, locL);
        int R = min(glR, locR);
        if (L <= R) {
            addAt[L].push_back(R);
            intervalCount++;
        }
    }

    int m;
    cin >> m;
    vector<ll> x(m);
    for (int i = 0; i < m; i++) cin >> x[i];

    // group queries by rank
    vector<vector<int>> qAt(n + 1);
    vector<long long> ans(m, 0);

    for (int i = 0; i < m; i++) {
        auto itR = rankOf.find(x[i]);
        if (itR == rankOf.end()) {
            ans[i] = 0; // x not present globally => impossible to be median after swaps
        } else {
            int r = itR->second;
            qAt[r].push_back(i);
        }
    }

    Fenwick fw(n);
    long long totalInserted = 0;

    for (int r = 1; r <= n; r++) {
        for (int R : addAt[r]) {
            fw.add(R, 1);
            totalInserted++;
        }
        // number of intervals with L <= r <= R:
        // inserted intervals are those with L <= r;
        // among them, those with R < r are fw.sumPrefix(r-1)
        long long covered = totalInserted - fw.sumPrefix(r - 1);

        for (int qi : qAt[r]) ans[qi] = covered;
    }

    for (int i = 0; i < m; i++) {
        cout << ans[i] << (i + 1 == m ? '\n' : ' ');
    }
    return 0;
}
```
