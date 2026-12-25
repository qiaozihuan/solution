### 题意简述
在一个 $n \times n$ 的棋盘上有 $n$ 个车，每行每列恰有一个，每次可以把所有车向上下左右中的一个方向移动 $k$ 格，超过边界就停在边界上，求：
1. 某个车在哪个位置上。
2. 有**多少对**车停在同一个格子上。

### 思路
我们把行和列分开考虑。

容易发现两个车要是到了同一行上，之后所有行方向的操作都会让它们同步移动，因此它们会永远保持在同一行，所以我们可以用一个并查集维护。

又发现，只有第一行和最后一行，即边界处才能合并，所以我们可以用双端队列存下来。

我们不能每次操作用 $O(n)$ 的时间修改每个车的位置，所以我们记录一个行的偏移量，每次只需要修改它就行了。

但是，我们又发现，这样并不能很好地处理 `!` 操作，因为我们并不知道这一行的每一列有多少个车，于是我们考虑在每行上用一个 `map` 记录当前行的哪些列上有多少个车。

为了保证复杂度，在合并行时，用启发式合并技巧，把小的合并到大的上面，并记录答案，若这个格子上原有 $a$ 个，现在增加 $b$ 个，则对答案的贡献为 $a \times b$，因为两两之间都能组成一对。

列同理。

记得开 `long long`。

### 时间复杂度
并查集使用路径压缩，配合代码中按 `map.size()` 的启发式合并，均摊接近 $O(\alpha(n))$。

每个行或列最多被合并一次，因此总的合并次数是 $O(n)$，队列的弹出和压入总次数是 $O(n + m)$。

每次合并时，把较小的 `map` 插入较大的 `map` 中，每个元素最多被移动 $O(\log n)$ 次，`map` 的每次查找、插入、删除操作 $O(\log n)$，合并次数 $O(n)$，总代价 $O(n \log^2 n)$。

查询 $O(1)$。

$n$ 和 $m$ 同阶，总复杂度应该在 $O(n \log^2 n + n \alpha(n))$ 级别，最坏情况下 $\sum n \log^2 n \approx 10^6 + 20^2 = 4\times 10^8$，但实际跑不满。

### 代码实现
::::success[代码]
```cpp
vector<int> row_fa, col_fa;            // 并查集
vector<long long> row_cor, col_cor;    // 当前行的位置
vector<pair<int, int>> cor;            // 输入车的坐标
vector<map<int, int>> row_mp, col_mp;  // map 记录当前行（列）的哪些列（行）上有多少个车
long long ans = 0;
int get(vector<int>& fa, int x) {
    if (x == fa[x]) return x;
    return fa[x] = get(fa, fa[x]);
}
void merge_row(int a, int b) {         // 合并行
    if (a == b) return;
    row_fa[b] = a;                     // 合并并查集
    for (auto& x : row_mp[b]) {
        int col = x.first;
        ans += 1LL * row_mp[a][col] * x.second;  // 统计答案
        row_mp[a][col] = row_mp[a][col] + x.second;  // 小的并到大的上
        col_mp[col].erase(b);
        col_mp[col][a] += x.second;
    }
    row_mp[b].clear();
}
void merge_col(int a, int b) {         // 合并列（同理）
    if (a == b) return;
    col_fa[b] = a;
    for (auto& x : col_mp[b]) {
        int row = x.first;
        ans += 1LL * col_mp[a][row] * x.second;
        col_mp[a][row] = col_mp[a][row] + x.second;
        row_mp[row].erase(b);
        row_mp[row][a] += x.second;
    }
    col_mp[b].clear();
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t;
    cin >> t;
    while (t--) {
        int n, m;
        cin >> n >> m;
        row_fa.resize(n + 1);
        col_fa.resize(n + 1);
        row_mp.assign(n + 1, {});
        col_mp.assign(n + 1, {});
        row_cor.assign(n + 1, 0);
        col_cor.assign(n + 1, 0);
        cor.assign(n + 1, {});
        ans = 0;
        deque<int> row_q, col_q;
        for (int i = 1; i <= n; ++i) {  // 初始化并查集
            row_fa[i] = col_fa[i] = i;
            row_cor[i] = col_cor[i] = i;
        }
        for (int i = 1; i <= n; ++i) {
            cin >> cor[i].first >> cor[i].second;
            row_mp[cor[i].first][cor[i].second] = 1;  // 初始位置
            col_mp[cor[i].second][cor[i].first] = 1;
            row_q.push_back(i);  // 入队
            col_q.push_back(i);
        }
        long long row_del = 0, col_del = 0;  // 行列偏移量
        while (m--) {
            char op;
            cin >> op;
            if (op == '!') cout << ans << "\n";
            else if (op == '?') {
                int k;
                cin >> k;
                cout << row_cor[get(row_fa, cor[k].first)] + row_del << " ";
                cout << col_cor[get(col_fa, cor[k].second)] + col_del << "\n";  // 输出时记得加偏移量
            } else {
                int k;
                cin >> k;
                if (op == 'L') {
                    col_del -= k;
                    vector<int> tmp;
                    while (!col_q.empty()) {
                        int x = col_q.front();
                        long long now = col_cor[x] + col_del;  // 加偏移量得到现在的位置
                        if (now <= 1) {  // 出界就出队合并
                            tmp.push_back(x);
                            col_q.pop_front();
                        } else break;
                    }
                    if (tmp.empty()) continue;
                    int c = tmp[0];
                    for (auto x : tmp)
                        if (col_mp[x].size() > col_mp[c].size())  // 寻找最大的启发式合并
                            c = x;
                    col_cor[c] = 1 - col_del;
                    for (auto x : tmp)
                        if (x != c)
                            merge_col(c, x);
                    col_q.push_front(c);
                }
                if (op == 'R') {  // 接下来的三个同理
                    col_del += k;
                    vector<int> tmp;
                    while (!col_q.empty()) {
                        int x = col_q.back();
                        long long now = col_cor[x] + col_del;
                        if (now >= n) {
                            tmp.push_back(x);
                            col_q.pop_back();
                        } else break;
                    }
                    if (tmp.empty()) continue;
                    int c = tmp[0];
                    for (auto x : tmp)
                        if (col_mp[x].size() > col_mp[c].size())
                            c = x;
                    col_cor[c] = n - col_del;
                    for (auto x : tmp)
                        if (x != c)
                            merge_col(c, x);
                    col_q.push_back(c);
                }
                if (op == 'U') {
                    row_del -= k;
                    vector<int> tmp;
                    while (!row_q.empty()) {
                        int x = row_q.front();
                        long long now = row_cor[x] + row_del;
                        if (now <= 1) {
                            tmp.push_back(x);
                            row_q.pop_front();
                        } else break;
                    }
                    if (tmp.empty()) continue;
                    int c = tmp[0];
                    for (auto x : tmp)
                        if (row_mp[x].size() > row_mp[c].size())
                            c = x;
                    row_cor[c] = 1 - row_del;
                    for (auto x : tmp)
                        if (x != c)
                            merge_row(c, x);
                    row_q.push_front(c);
                }
                if (op == 'D') {
                    row_del += k;
                    vector<int> tmp;
                    while (!row_q.empty()) {
                        int x = row_q.back();
                        long long now = row_cor[x] + row_del;
                        if (now >= n) {
                            tmp.push_back(x);
                            row_q.pop_back();
                        } else break;
                    }
                    if (tmp.empty()) continue;
                    int c = tmp[0];
                    for (auto x : tmp)
                        if (row_mp[x].size() > row_mp[c].size())
                            c = x;
                    row_cor[c] = n - row_del;
                    for (auto x : tmp)
                        if (x != c)
                            merge_row(c, x);
                    row_q.push_back(c);
                }
            }
        }
    }
    return 0;
}
```
::::

~STL 大常数选手轻松拿下本题[最劣解](https://www.luogu.com.cn/record/298208866)~

蒟蒻的题解若有错误，还请各位大佬指正。
