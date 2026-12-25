> 现有目标集合 $T \subseteq \{1,2,\cdots,n\}$，你需要通过如下操作得到这个集合：
>
> - 给出 $x$，新建集合 $S=\{x\}$；
> - 给出 $u,v$，新建集合 $S=S_u \cup S_v$；
> - 给出 $u,a$，新建集合 $S=\{x + a \mid x \in S_u\}$。
>
> 要求操作过程中集合始终为 $\{1,2,\cdots,n\}$ 的子集。记代价为所有集合的大小之和。
>
> $n \le 5 \times 10^5$，要求代价 $\le 5 \times 10^6$，操作次数 $\le 10^6$，1 秒，512 MB。

考虑一种朴素构造：对于每个 $x \in T$，先新建集合 $S_x=\{x\}$，然后将集合放进小根堆中，每次选择较小的两个集合合并。这个过程等价于建立 Huffman 树，代价是 $n\log n$ 级别的，无法通过。

引入操作 3。操作 3 的意义在于，我们可以利用一个已经得到的集合，快速平移得到另一个集合，不用在使用朴素策略构造。因此，两个集合之间的结构必须是相关的。

题目给出了一个长为 $n$ 的 01 串表示 $T$ 中各元素的分布。分块，将这个串每 $B$ 个分一块，这样至多有 $2^B$ 个本质不同的块。此时，对于 $x \in T$，可以用所属块起点 & 块内偏移量来记录 $x$。

对于所有本质不同的块 $m$，在整个串中找到其所有出现位置的集合，记为 $P_m$。可以使用朴素构造得到 $P_m$。注意 $\sum |P_m|=\frac{n}{B}$，则这一步的代价为 $O(\frac{n}{B} \log \frac{n}{B})=O(\frac{n \log n}{B})$。

得到 $P_m$ 以后，需要将起始点向后偏移。对于每个偏移量 $\delta$，将 $P_m$ 用操作 3 偏移 $\delta$ 以后得到 $P_m+\delta$，然后将所有平移结果使用朴素构造合并。这一步代价为 $\sum |P_m| B \log B=\frac{n}{B} B \log B=O(n \log B)$。

最终，我们得到了 $2^B$ 个集合，将这些集合用朴素构造合并，代价为 $n\log 2^B=O(nB)$。

上面可能比较抽象，举一个例子。比如 $B=3$，第 $2,5,9$ 块均为 `101`，起始位置分别为 $x_2,x_5,x_9$。

通过朴素构造得到 $P=\{x_2,x_5,x_9\}$，根据 `101` 的规则，我们只需将 $P$ 平移 $0,2$ 以后合并，即得到 $\{x_2,x_2+2,x_5,x_5+2,x_9,x_9+2\}$。这就是构造的目标。

最后只需平衡复杂度。写出总代价式 $\frac{n \log n}{B}+n \log B+nB$。提取 $n$ 后 $\log B$ 可以作为低阶项忽略，则由均值不等式

$$
n \left (\dfrac{\log n}{B}+B\right) \le 2n\sqrt{\frac{\log n}{B} \times B}=O\left(n \sqrt{\log n}\right)
$$

取等条件为 $B=\sqrt{\log n}$，在本题中可以取 $B=4$。

实现时维护每个集合的大小即可，可以通过。

:::::info[代码]
```cpp line-numbers
const int N = 5e5 + 5, B = 4;
int cnt, sz[N];
vector<tuple<int, int, int>> op;
int X(int x) {
    op.emplace_back(1, x, -1), sz[++cnt] = 1;
    return cnt;
}
int Y(int x, int y) {
    op.emplace_back(2, x, y), sz[++cnt] = sz[x] + sz[y];
    return cnt;
}
int Z(int x, int y) {
    if (y == 0) return x;
    op.emplace_back(3, x, y), sz[++cnt] = sz[x];
    return cnt;
}

int n;
char s[N];
vector<int> pos[1 << B];

int merge(vector<int> a) {
    using node = pair<int, int>;
    priority_queue<node, vector<node>, greater<node>> q;
    for (int i : a) q.emplace(sz[i], i);
    while (q.size() > 1) {
        auto [s1, u] = q.top(); q.pop();
        auto [s2, v] = q.top(); q.pop();
        q.emplace(s1 + s2, Y(u, v));
    } return q.top().second;
}

void _main() {
    cin >> n >> (s + 1);
    for (int i = 1; i <= n; i += B) {
        int mask = 0;
        for (int j = 0; j < B; j++) {
            if (i + j <= n && s[i + j] == '1') mask |= 1 << j; 
        }
        pos[mask].emplace_back(i);
    }
    vector<int> all;
    for (int s = 1; s < (1 << B); s++) {
        if (pos[s].empty()) continue;
        vector<int> vec;
        for (int i : pos[s]) vec.emplace_back(X(i));
        int u = merge(vec);
        vector<int> off;
        for (int i = 0; i < B; i++) {
            if (s >> i & 1) off.emplace_back(Z(u, i));
        }
        all.emplace_back(merge(off));
    }
    merge(all);
    cout << op.size() << '\n';
    for (auto [opt, x, y] : op) {
        cout << opt << ' ' << x << ' ';
        if (opt != 1) cout << y;
        cout << '\n';
    }
}
```
:::::
