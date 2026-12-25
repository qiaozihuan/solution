# [P13785 [eJOI 2022] Longest Unfriendly Subsequence](https://www.luogu.com.cn/problem/P13785)

这题开 $10^7$ 可能有紫，但只开 $2\times10^5$ 就是个套路题。~~我能场切的题也配紫？~~

打开题解发现怎么全是 $\mathcal{O}(n)$ 的神秘观察缩小决策点集合暴力转移，作为线段树强推人的我看完只感觉浑身不爽~~绝对不是因为我看不出来~~，所以来提供一个模拟赛赛时的 $\mathcal{O}(n\log n)$ 做法。

## pro.

定义一个序列是合法的当且仅当序列中任意两个相同元素的下标之差大于 $2$。

给定长度为 $n$ 的序列 $\{a_n\}$，求 $\{a_n\}$ 的最长合法子序列。

$1\le n\le2\times10^5,1\le a_i\le10^9$。

## sol.

求加了一堆神秘限制的最长子序列题，大部分都是设计一个暴力 dp，扫描线然后用数据结构刻画限制来优化转移。

所以这个题也用类似的想法。设 $dp_{i,j}$ 表示钦定以 $a_i$ 结尾，倒数第二个元素是 $a_j$ 的最长子序列长度。枚举倒数第二个位置是谁也很好转移：$dp_{i,j}=\max_{a_k\not=a_i}dp_{j,k}+1$。当然 $a_i=a_j$ 的状态是不合法的，判掉就好。

于是有了一个 $\mathcal{O}(n^3)$ 的 dp。

但这个东西的转移复杂度只有 $\mathcal{O}(n)$，真正的瓶颈还在状态上，考虑怎么把状态降下来。

但一眼看过去这个状态似乎很严格，不是很好删掉什么。套路地放松限制：我们只关心前面的颜色，而不关心具体的位置，所以可以把 $j,k$ 替换成 $a_j,a_k$。

再把转移写出来：

$$
dp_{i,j}=\max_{1\le k<i\land a_k=j\land p\not=a_i}dp_{k,p}+1
$$


虽然看上去是 $\mathcal{O}(n^4)$ 的，但刷表实现还是 $\mathcal{O}(n^3)$。

考虑以 $i$ 结尾的答案 $g_i=\max_jdp_{i,j}$，发现 $g_i$ 的转移其实更简单：

$$
g_i=\max_{a_j\not=a_i\land k\not=a_i}dp_{j,k}+1
$$

那么这个就很套路了，对于一个 $j$，只有 $\{dp_j\}$ 的最大值和次大值有用：如果最大值 $dp_{j,k}$ 的 $k=a_i$，就用次大值；否则就用最大值。

所以对每个 $i$ 只需要求出原来 $\{dp_i\}$ 的最大值和次大值。至此，我们成功把状态缩到了 $\mathcal{O}(n)$ 并得到了一个 $\mathcal{O}(n^2)$ 的 dp。

现在转移的限制就很简单了：$a_j\not=a_i$ 即可。套路地在线段树每个节点维护 $[l,~r]$ 中 $dp_{i,j}$ 的最大值和第二维颜色与最大值不同的次大值。支持单点修改和查询补集。

把查询补集套路地改成 $[1,~k-1]$ 和 $[k+1,~n]$ 的答案合并。所以只要写 `up` 就行。发现两个节点信息的合并也是容易的，只要根据最大值颜色是否相同分讨一下就行。

于是做完了。复杂度 $\mathcal{O}(n\log n)$。

## cod.

一些细节：

- 场上想了 20 min 次大值怎么优雅地求没想到，所以我多维护了最大值和次大值位置，然后暴力删掉取到的位置再查询。

- 注意本题有对**多测清空**这一重大难点的考察（

```cpp
typedef std::pair<int, int> pii;
constexpr int N = 2e5 + 10;
int n, m, a[N], ans;
std::vector<int> val;
struct Seg_Tree {
    struct Node {
        pii max, cmax;
        int pmax, pcmax;
        Node operator + (const Node& a) {
            Node res;
            if (max.second == a.max.second) {
                if (max.first > a.max.first) res.max = max, res.pmax = pmax;
                else res.max = a.max, res.pmax = a.pmax;
                if (cmax.first > a.cmax.first) res.cmax = cmax, res.pcmax = pcmax;
                else res.cmax = a.cmax, res.pcmax = a.pcmax;
            } else if (max.first > a.max.first) {
                res.max = max, res.pmax = pmax;
                if (cmax.first > a.max.first) res.cmax = cmax, res.pcmax = pcmax;
                else res.cmax = a.max, res.pcmax = a.pmax;
            } else {
                res.max = a.max, res.pmax = a.pmax;
                if (max.first > a.cmax.first) res.cmax = max, res.pcmax = pmax;
                else res.cmax = a.cmax, res.pcmax = a.pcmax;
            }
            return res;
        }
    } t[N << 2], tmp;
    #define ls (u << 1)
    #define rs (u << 1 | 1)
    #define mid ((l + r) >> 1)
    void build(int u, int l, int r) {
        if (l == r) return t[u] = {mp(-1, -1), mp(-1, -1), l, l}, void();
        build(ls, l, mid), build(rs, mid + 1, r), t[u] = t[ls] + t[rs];
    }

    void modify(int u, int l, int r, int k, pii x) {
        if (l == r) {
            if (x.second == t[u].max.second) t[u].max = std::max(t[u].max, x);
            else if (x.first > t[u].max.first) t[u].cmax = t[u].max, t[u].max = x;
            else t[u].cmax = std::max(t[u].cmax, x);
            return;
        }
        if (k <= mid) modify(ls, l, mid, k, x);
        else modify(rs, mid + 1, r, k, x);
        t[u] = t[ls] + t[rs];
    }

    void erase(int u, int l, int r, int k) {
        if (l == r) return tmp = t[u], t[u] = {mp(-1, -1), mp(-1, -1), l, l}, void();
        if (k <= mid) erase(ls, l, mid, k);
        else erase(rs, mid + 1, r, k);
        t[u] = t[ls] + t[rs];
    }

    void back(int u, int l, int r, int k) {
        if (l == r) return t[u] = tmp, tmp = {mp(-1, -1), mp(-1, -1), -1, -1}, void();
        if (k <= mid) back(ls, l, mid, k);
        else back(rs, mid + 1, r, k);
        t[u] = t[ls] + t[rs];
    }
    
    Node query(int u, int l, int r, int ql, int qr) {
        if (l > qr || r < ql) return {mp(-1, -1), mp(-1, -1), -1, -1};
        if (l >= ql && r <= qr) return t[u];
        return query(ls, l, mid, ql, qr) + query(rs, mid + 1, r, ql, qr);
    }

    pii query(int k) {
        Node res = query(1, 0, m, 0, k - 1) + query(1, 0, m, k + 1, m);
        if (res.max.second == k) return {res.cmax.first + 1, res.pcmax};
        else return {res.max.first + 1, res.pmax};
    }
    #undef ls
    #undef rs
    #undef mid
} T;

void solve() {
    std::cin >> n, ans = 0, val.clear();
    for (int i = 1; i <= n; i++) std::cin >> a[i], val.emplace_back(a[i]);
    std::sort(val.begin(), val.end()), val.erase(std::unique(val.begin(), val.end()), val.end()), m = val.size();
    for (int i = 1; i <= n; i++) a[i] = std::lower_bound(val.begin(), val.end(), a[i]) - val.begin() + 1;
    T.build(1, 0, m), T.modify(1, 0, m, 0, mp(0, -1));
    for (int i = 1; i <= n; i++) {
        auto [res, col] = T.query(a[i]);
        ans = std::max(ans, res);
        T.erase(1, 0, m, col);
        auto [res1, col1] = T.query(a[i]);
        T.back(1, 0, m, col);
        T.modify(1, 0, m, a[i], mp(res, col));
        if (res1) T.modify(1, 0, m, a[i], mp(res1, col1));
        else T.modify(1, 0, m, a[i], mp(1, 0));
    }
    std::cout << ans << '\n';
}

int main() {
    std::cin.tie(nullptr)->sync_with_stdio(false);
    int _ = 1;
    std::cin >> _;
    while (_--) solve();
    return 0;
}
```
