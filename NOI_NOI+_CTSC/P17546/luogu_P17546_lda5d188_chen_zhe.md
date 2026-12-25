### 思路

先考虑任务的顺序。手动完成的任务不会因为提前执行而节省时间，反而会增加以后调用 AI 时需要说明的复杂度，所以可以把所有手动任务放到最后。对于两个相邻 AI 任务，若复杂度分别为 $b_1,b_2$，先做第一个时两项共贡献 $2b_1+b_2$，交换后贡献 $2b_2+b_1$。因此 AI 任务应按 $B$ 升序执行。现在只剩下一个问题：究竟选择哪些任务交给 AI？

把全部任务按 $B$ 降序处理，并先把总时间记为 $\sum A_i$。令 $f(k)$ 表示已处理任务中恰好选 $k$ 个交给 AI 时，相对于全手工方案的最小增减量。加入任务 $(a,b)$ 后，如果选它，它会排在原先选出的 AI 任务之前，复杂度 $b$ 会被累计说明 $k$ 次，同时省去手动成本 $a$，所以有 $f_{\mathrm{new}}(k)=\min(f(k),f(k-1)+kb-a)$。直接更新所有 $k$ 是 $O(N^2)$，我们需要压缩这一整排转移。

将 DP 改为相邻差分 $d_k=f(k)-f(k-1)$。选择新任务能严格改善状态 $k$，当且仅当 $d_k>kb-a$。这里有一个关键不变量：处理新任务之前，相邻差分的间隔至少为当前的 $b$。于是 $d_k-kb$ 单调不降，转移只会在某个位置 $q$ 之后统一选择新任务；在它之前保留旧状态。如果所有旧状态都不改善，就把 $q$ 取在序列末尾之后，因为“所有任务都选”仍是一个必须新建的状态。

对这两段新 DP 分别作差，便得到新的差分序列：

$$
d_1,\ldots,d_{q-1},\quad qb-a,\quad d_q+b,d_{q+1}+b,\ldots.
$$

因此，一次整排 DP 转移只需要插入一个数，再给它后面的数统一加 $b$。这个变化也能反过来证明不变量。除插入位置两侧外，相邻间隔完全不变；插入点左侧满足 $d_{q-1}\le(q-1)b-a$，所以新间隔至少为 $b$；右侧满足 $d_q>qb-a$，加上 $b$ 后新间隔也至少为 $b$。空序列作为初态成立，而下一项的复杂度只会更小，所以归纳过程中始终可以这样找分界。

用隐式 Treap 维护这段差分序列即可。每个节点记录子树大小、子树和以及区间加标记。查找分界时，通过左子树大小得到当前节点的全局下标，用 $d_k>kb-a$ 判断进入左侧还是右侧；找到后分裂序列，对后半段加 $b$，插入新差分，再合并回来。最后 $d_k$ 单调递增，$f(k)$ 先下降后上升，最小值就是所有负差分的和。求出这个和，加回 $\sum A_i$，便得到最少总时间。

### 复杂度分析

排序需要 $O(N\log N)$ 时间。隐式 Treap 每次查找、分裂、合并的期望时间均为 $O(\log N)$，所以总期望时间复杂度为 $O(N\log N)$，空间复杂度为 $O(N)$。节点的差分、子树和及懒标记均使用 `long long`。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

struct Node {
    int ch[2] = {}, size = 1;
    unsigned pri;
    ll val, add = 0, sum;
};
vector<Node> tr(1);
mt19937 rng(712367821);
int sz(int u) { return u ? tr[u].size : 0; }
ll sum(int u) { return u ? tr[u].sum : 0; }
void apply(int u, ll d) {
    if (!u) return;
    tr[u].val += d;
    tr[u].add += d;
    tr[u].sum += d * tr[u].size;
}
void push(int u) {
    apply(tr[u].ch[0], tr[u].add);
    apply(tr[u].ch[1], tr[u].add);
    tr[u].add = 0;
}
void pull(int u) {
    tr[u].size = 1 + sz(tr[u].ch[0]) + sz(tr[u].ch[1]);
    tr[u].sum = sum(tr[u].ch[0]) + tr[u].val + sum(tr[u].ch[1]);
}
void split(int u, int k, int &a, int &b) {
    if (!u) { a = b = 0; return; }
    push(u);
    if (sz(tr[u].ch[0]) >= k) {
        b = u;
        split(tr[u].ch[0], k, a, tr[u].ch[0]);
    } else {
        a = u;
        split(tr[u].ch[1], k - sz(tr[u].ch[0]) - 1, tr[u].ch[1], b);
    }
    pull(u);
}
int merge(int a, int b) {
    if (!a || !b) return a + b;
    if (tr[a].pri < tr[b].pri) {
        push(a);
        tr[a].ch[1] = merge(tr[a].ch[1], b);
        pull(a);
        return a;
    }
    push(b);
    tr[b].ch[0] = merge(a, tr[b].ch[0]);
    pull(b);
    return b;
}
// 返回满足 d_k <= k*b-a 的前缀长度。
int boundary(int u, int off, ll a, ll b) {
    if (!u) return 0;
    push(u);
    int left = sz(tr[u].ch[0]), k = off + left + 1;
    if (tr[u].val > k * b - a) return boundary(tr[u].ch[0], off, a, b);
    return left + 1 + boundary(tr[u].ch[1], k, a, b);
}
ll negativeSum(int u) {
    if (!u) return 0;
    push(u);
    if (tr[u].val >= 0) return negativeSum(tr[u].ch[0]);
    return sum(tr[u].ch[0]) + tr[u].val + negativeSum(tr[u].ch[1]);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n;
    cin >> n;
    vector<ll> a(n), b(n);
    ll ans = 0;
    for (ll &x : a) { cin >> x; ans += x; }
    for (ll &x : b) cin >> x;
    vector<int> order(n);
    iota(order.begin(), order.end(), 0);
    sort(order.begin(), order.end(), [&](int x, int y) { return b[x] > b[y]; });
    tr.reserve(n + 1);
    int root = 0;
    for (int i : order) {
        int k = boundary(root, 0, a[i], b[i]), l, r;
        split(root, k, l, r);
        apply(r, b[i]);
        Node cur;
        cur.pri = rng();
        cur.val = cur.sum = (k + 1LL) * b[i] - a[i];
        tr.push_back(cur);
        root = merge(merge(l, (int)tr.size() - 1), r);
    }
    cout << ans + negativeSum(root) << '\n';
}
```
