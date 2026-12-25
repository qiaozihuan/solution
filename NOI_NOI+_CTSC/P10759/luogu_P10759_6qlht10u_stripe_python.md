树上 exchange argument 练习题。感觉挺套路的，但是现有题解居然没有这个做法。

Updated：和 [HDU6326](https://acm.hdu.edu.cn/showproblem.php?pid=6326) 本质相同。

> 现有 $n$ 个任务，完成第 $i$ 个任务可以获得 $b_i$ 的得分，$b_i$ 可能为负。任务之间存在依赖关系，只有先完成任务 $p_i$ 才能完成任务 $i$。$p_i=0$ 表示无依赖。
>
> 你初始持有得分 $k$，可以选择一些任务以任意顺序完成，要求任意时刻 $k \ge 0$。最大化利润并输出。
>
> $n \le 3 \times 10^5$，1 秒，250 MB。

先连边 $p_i \to i$，则每个任务形成了一棵以 $0$ 为根的有根树。将 $0$ 视为收益为 $0$ 的特殊任务，这就是一个树的拓扑序最优化问题。

考虑树上 exchange argument。用二元组 $(a,b)$ 刻画一个连通块，即该块的启动资金不小于 $a$，完成后可以获得 $b$ 的得分。

对于两个连通块 $(a_1,b_1)$ 和 $(a_2,b_2)$，讨论其前后关系：

- 若 $b_1 \ge 0 \land b_2 < 0$：$(a_1,b_1)$ 必然在前。
- 若 $b_1 < 0 \land b_2 \ge 0$：$(a_2,b_2)$ 必然在前。
- 若 $b_1 \ge 0 \land b_2 \ge 0$：$a$ 小的在前。
- 若 $b_1 < 0 \land b_2 < 0$：根据 [P3619](https://www.luogu.com.cn/problem/P3619) 的结论，$a+b$ 大的在前。

这些比较规则构成一个严格全序 $\prec$。接下来，按照套路用 set 维护连通块，按 $\prec$ 排序，每轮中取出权值最小的连通块与父亲所在的块合并。

当父亲为 $0$ 时说明到达终点，将这个块放进候选。最后将所有候选块按 $\prec$ 排序贪心即可。

复杂度 $O(n \log n)$。

:::::info[代码]
```cpp line-numbers
const int N = 3e5 + 5;
int n, p[N], fa[N];
i64 k, a[N], b[N];
int find(int x) {return x == fa[x] ? x : fa[x] = find(fa[x]);}

struct node {
    i64 a, b; int id;
    node(i64 x = 0, i64 y = 0, int z = 0) : a(x), b(y), id(z) {}
    bool operator< (const node& x) const {
        if (b >= 0 && x.b < 0) return true;
        if (b < 0 && x.b >= 0) return false;
        if (b >= 0 && x.b >= 0) return a != x.a ? a < x.a : id < x.id;
        return a + b != x.a + x.b ? a + b > x.a + x.b : id < x.id;
    }
};
set<node> q;

void _main() {
    cin >> n >> k, iota(fa, fa + n + 1, 0);
    for (int i = 1; i <= n; i++) {
        cin >> b[i] >> p[i];
        a[i] = max(0LL, -b[i]), q.emplace(a[i], b[i], i);
    }
    vector<node> vec;
    while (!q.empty()) {
        int u = q.begin()->id, v = find(p[u]); 
        q.erase(q.begin());
        if (v == 0) {
            vec.emplace_back(a[u], b[u], u);
            fa[u] = 0; continue;
        }
        q.erase(node(a[v], b[v], v));
        chkmax(a[v], a[u] - b[v]), b[v] += b[u], fa[find(u)] = v;
        q.emplace(a[v], b[v], v);
    }
    sort(vec.begin(), vec.end());
    i64 res = 0;
    for (auto& [a, b, id] : vec) 
        if (k >= a && b >= 0) k += b, res += b;
    cout << res;
} 
```
:::::
