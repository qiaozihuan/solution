毛毛虫坐火箭。

转移 $f_i\gets \min_{j<i}\{f_j+\max_{j+1\le k\le i} a_k\}$。

单调栈维护后缀最大值，考虑每个后缀最大值作为最大值的一段区间，用 multiset 维护这些区间转移过来的最小值，单调栈弹栈需要合并两个区间并更新 multiset 维护的最小值，每个区间用李超树维护所有位置，合并区间就是李超树合并。时间复杂度 $O(n\log t+n\log n)$。

代码是 gemini 写的。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <set>

using namespace std;

// 直线结构体：y = k * x + b
struct Line {
    long long k, b;
    // 使用 __int128 防止计算过程中乘法溢出
    long long eval(long long x) {
        return (long long)((__int128)k * x + b);
    }
};

// 动态开点李超树节点
struct Node {
    Line line;
    int left = 0;
    int right = 0;
};

vector<Node> tree;
int node_cnt = 0;

// 分配新节点
int new_node(Line line) {
    node_cnt++;
    if (node_cnt >= tree.size()) {
        tree.resize(tree.size() * 2);
    }
    tree[node_cnt].line = line;
    tree[node_cnt].left = tree[node_cnt].right = 0;
    return node_cnt;
}

// 李超树插入直线
void insert(int &p, long long l, long long r, Line newline) {
    if (!p) {
        p = new_node(newline);
        return;
    }
    long long mid = l + (r - l) / 2;
    if (newline.eval(mid) < tree[p].line.eval(mid)) {
        swap(tree[p].line, newline);
    }
    if (l == r) return;
    if (newline.eval(l) < tree[p].line.eval(l)) {
        insert(tree[p].left, l, mid, newline);
    } else {
        insert(tree[p].right, mid + 1, r, newline);
    }
}

// 李超树查询最小值
long long query(int p, long long l, long long r, long long x) {
    if (!p) return 1e18; // 空节点返回无穷大
    long long res = tree[p].line.eval(x);
    if (l == r) return res;
    long long mid = l + (r - l) / 2;
    if (x <= mid) return min(res, query(tree[p].left, l, mid, x));
    else return min(res, query(tree[p].right, mid + 1, r, x));
}

// 李超树合并：将 y 合并到 x 中
int merge(int x, int y, long long l, long long r) {
    if (!x || !y) return x ? x : y;
    if (l == r) {
        if (tree[y].line.eval(l) < tree[x].line.eval(l)) {
            tree[x].line = tree[y].line;
        }
        return x;
    }
    long long mid = l + (r - l) / 2;
    tree[x].left = merge(tree[x].left, tree[y].left, l, mid);
    tree[x].right = merge(tree[x].right, tree[y].right, mid + 1, r);
    insert(x, l, r, tree[y].line);
    return x;
}

// 单调栈块结构体
struct Block {
    int root;           // 该块对应的李超树根节点
    long long mx;       // 该块管辖区间的后缀最大值 M
    long long best_val; // 该块在当前 M 下的 DP 贡献最小值
};

int main() {
    // 优化输入输出
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;

    vector<long long> t(n + 1);
    long long max_t = 1;
    for (int i = 1; i <= n; ++i) {
        cin >> t[i];
        max_t = max(max_t, t[i]); // 动态获取李超树的值域边界
    }

    // 预分配李超树内存，防止频繁 resize
    tree.reserve(5000000);
    tree.resize(1);

    vector<long long> f(n + 1, 1e18); 
    f[0] = 0;

    vector<Block> stk;          // 单调栈
    multiset<long long> my_set; // 维护所有区间转移过来的最佳值

    for (int i = 1; i <= n; ++i) {
        // 1. 当前新增可用决策点 j = i - 1 对应的直线
        Line cur_line = {n - (i - 1), f[i - 1]};
        int cur_root = 0;
        insert(cur_root, 0, max_t, cur_line);

        // 2. 弹栈并合并区间（李超树合并）
        while (!stk.empty() && stk.back().mx <= t[i]) {
            cur_root = merge(cur_root, stk.back().root, 0, max_t);
            // 移出被破坏的旧区间贡献
            auto it = my_set.find(stk.back().best_val);
            if (it != my_set.end()) my_set.erase(it);
            stk.pop_back();
        }

        // 3. 当前合并后的新区间，管辖的最大值更新为 t[i]，并在李超树中查询最优值
        long long best_val = query(cur_root, 0, max_t, t[i]);
        my_set.insert(best_val);
        stk.push_back({cur_root, t[i], best_val});

        // 4. 全局最优解即为整个 multiset 中的最小值
        f[i] = *my_set.begin();
    }

    cout << f[n] << "\n";

    return 0;
}
```
