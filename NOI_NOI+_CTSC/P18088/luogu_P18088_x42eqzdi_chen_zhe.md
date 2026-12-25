该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

把一张空白的 $n\times m$ 画布涂成指定图案。一笔使用同一种颜色，涂满整行或整列，并覆盖原有颜色。求最少的笔画数和一组对应的指令，无解时输出 `impossible`。

# 思路

假设我们选出一列，保证这列从头到尾都不单独画。这样它的每个像素只能由所在的行来涂，于是所有行都要画，行的最终笔画颜色也被这列固定下来。设选的是第 $b$ 列，且目标像素为 $a_{i,j}$，那么第 $i$ 行必须用 $a_{i,b}$。某列 $j$ 只要存在 $a_{i,j}\ne a_{i,b}$ 的位置，就至少需要一笔列涂色，否则第 $i$ 行会留下错误颜色。反过来，如果第 $j$ 列的目标颜色和第 $b$ 列逐格相同，删去第 $j$ 列的所有笔画也没关系。该列会保留各行的颜色，其他位置不会受影响。这样一选定第 $b$ 列，需要画的线就全部确定了。

枚举一条不画的线足以找到最优解。同一条线上只有最后一笔可能影响结果，因此最优解中每条线至多画一次。如果所有行和列都画了，最早的一笔完全可以去掉。以它是一行为例，之后每一列都会在这行上涂一个像素，所以这一笔的每个像素都会被覆盖。最优解因而一定有一条不画的线。若这条线是一行，转置图像后就能复用上述选列的做法。

接着判断这些已选的线能否排出合法顺序。从最后一笔开始倒推，每次只看还没有被较晚笔画盖住的像素。已选的一条线如果只剩同一种颜色，就能放到当前的最后，按该颜色画，然后把这些像素从待处理范围里去掉。没有剩余像素时，颜色可以任选。这个选择不需要回溯。假如原来存在一种合法顺序，把选中的这一笔挪到当前最后，其余笔画少负责了一些像素，原有顺序和颜色仍然适用。反之，如果已选的线还没处理完，却没有一条满足条件，那么不可能安排当前最后一笔。

对每一行和列维护剩余像素中各颜色的次数，以及不同颜色的数量。删掉一条线时，只在与仍未删除的线相交的像素处更新计数。某条待画的线的颜色数降至 $1$ 时就将它入队。不画的列一直保留，永远不会作为候选笔画入队。队列处理完后，若所有预定的笔画都已安排，把记录反转即可输出。对原图和转置图分别枚举，保留可行方案中笔画数最少的一个。

# 复杂度分析

单次枚举的初始化以及所有删线更新一共需要 $O(nm)$ 时间。每条线另需遍历固定的 $26$ 种颜色来确定笔画颜色。原图和转置图一共枚举 $n+m$ 次，时间复杂度为 $O((n+m)nm)$，空间复杂度为 $O(nm)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Stroke {
    bool row;
    int id, color;
};

void search(const vector<string>& a, bool transposed, vector<Stroke>& ans) {
    int n = a.size(), m = a[0].size();
    for (int base = 0; base < m; ++base) {
        vector<int> required(m);
        vector<array<int, 26>> rc(n), cc(m);
        vector<int> rk(n), ck(m);
        for (int i = 0; i < n; ++i) {
            for (int j = 0; j < m; ++j) {
                int c = a[i][j] - 'a';
                rk[i] += rc[i][c]++ == 0;
                ck[j] += cc[j][c]++ == 0;
                required[j] |= a[i][j] != a[i][base];
            }
        }
        int total = n + accumulate(required.begin(), required.end(), 0);
        if (!ans.empty() && total >= int(ans.size())) continue;

        // 未画的列仍参与行颜色计数，但不会入队。
        vector<char> rowOn(n, true), colOn(m, true);
        queue<int> q;
        for (int i = 0; i < n; ++i) {
            if (rk[i] <= 1) q.push(i);
        }
        for (int j = 0; j < m; ++j) {
            if (required[j] && ck[j] <= 1) q.push(n + j);
        }
        vector<Stroke> order;
        while (!q.empty()) {
            int v = q.front();
            q.pop();
            bool row = v < n;
            int id = row ? v : v - n;
            const auto& cnt = row ? rc[id] : cc[id];
            int color = 0;
            while (color < 26 && cnt[color] == 0) ++color;
            order.push_back({row != transposed, id, color == 26 ? 0 : color});
            if (row) {
                rowOn[id] = false;
                for (int j = 0; j < m; ++j) {
                    if (colOn[j] && --cc[j][a[id][j] - 'a'] == 0) {
                        if (--ck[j] == 1 && required[j]) q.push(n + j);
                    }
                }
            } else {
                colOn[id] = false;
                for (int i = 0; i < n; ++i) {
                    if (rowOn[i] && --rc[i][a[i][id] - 'a'] == 0) {
                        if (--rk[i] == 1) q.push(i);
                    }
                }
            }
        }
        if (int(order.size()) == total) ans = move(order);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<string> a(n);
    for (auto& row : a) cin >> row;
    vector<string> b(m, string(n, ' '));
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < m; ++j) b[j][i] = a[i][j];
    }
    vector<Stroke> ans;
    search(a, false, ans);
    search(b, true, ans);
    if (ans.empty()) {
        cout << "impossible\n";
    } else {
        cout << ans.size() << '\n';
        for (auto it = ans.rbegin(); it != ans.rend(); ++it) {
            cout << (it->row ? 'y' : 'x') << '=' << it->id + 1
                 << ' ' << char('a' + it->color) << '\n';
        }
    }
}
```
