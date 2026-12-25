先按编号把箱子分成较小和较大的两组，再分别整理，是一种自然的分治方法。不过，操作次数限制很紧，不能在每次划分后额外把两组箱子整体搬回去。解决办法是让递归同时知道“箱子现在在哪一堆”和“整理完要放到哪一堆”，在整理的过程中直接完成搬运。

具体地，定义 `solve(from,to,l,r)`：源堆的顶部恰好放着编号 $[l,r]$ 的全部箱子，将它们整理到目标堆顶部，放好后从底到顶依次为 $l,l+1,\ldots,r$。源堆和目标堆可以相同；三堆中原本不属于这个区间的箱子都当作底部内容，调用前后必须保持不变。只有一个箱子时，如果两堆不同就移动一次，否则什么也不做。

对于更大的区间，令 $mid=\lfloor(l+r)/2\rfloor$。先考虑源堆就是目标堆的情况：取出它顶部的 $r-l+1$ 个箱子，将编号不超过 $mid$ 的箱子放到一堆，其余箱子放到另一堆。然后先把小编号组递归整理回目标堆，再把大编号组递归整理回目标堆。小编号组在下，大编号组在上，两组内部又都递增，因此整个区间已经排好。

源堆与目标堆不同时，可以省去一次不必要的搬运：划分时，直接把小编号组放到目标堆，把大编号组放到第三堆。接下来在目标堆上原地整理小编号组，也就是调用源堆等于目标堆的递归；最后再把大编号组整理到目标堆顶部。这一步虽然暂时把尚未排好的箱子放进了目标堆，但递归本来就允许原地整理，所以不影响正确性。两种情况下，划分都只让当前每个箱子移动一次。

递归时会借用已有箱子的堆作为辅助堆，但不会破坏那些箱子。原因是每次只取走源堆顶部、属于当前编号区间的固定数量的箱子；临时搬过去的箱子也始终放在原有内容上方。用区间长度归纳：单个箱子的操作保持其余内容不变；划分后，两个子调用依次完成各自区间，并恢复各自借用的底部内容，便得到当前调用所要求的结果。因此最外层调用 `solve(0,0,1,n)` 后，第 $1$ 堆恰好按要求排序，另外两堆也恢复为空。

最后检查操作次数。一次非叶调用处理多少个箱子，就进行多少次划分操作。同一层各区间互不相交，总共至多处理 $n$ 个箱子；这样的层数至多为 $\lceil\log_2 n\rceil$，叶子处最多再移动 $n$ 次。于是总操作数至多为 $n\lceil\log_2 n\rceil+n$。对于 $n\le500$，这个值不超过 $5000$；题目中 $M=1000$ 的子任务还有 $n\le5$ 的限制，此时上界只有 $20$。另外三个子任务的 $M$ 均至少为 $5000$，所以该构造可以覆盖全部子任务。这个结论依赖题面列出的子任务限制，并不是对任意 $n=500,M=1000$ 都作保证。

# 复杂度分析

时间复杂度为 $O(n\log n)$，输出的操作数量也为 $O(n\log n)$。三堆箱子共占 $O(n)$ 空间，递归深度为 $O(\log n)$。代码需要先保存操作序列，以便先输出操作总数，因此总空间复杂度为 $O(n\log n)$。

# 参考代码

```cpp
#include <iostream>
#include <vector>
#include <utility>
using namespace std;

vector<int> pile[3];
vector<pair<int, int>> ans;

void moveBox(int a, int b) {
    pile[b].push_back(pile[a].back());
    pile[a].pop_back();
    ans.emplace_back(a + 1, b + 1);
}

// 将源堆顶部、编号恰为 [l,r] 的箱子，按从小到大放到目标堆顶部。
// 两堆可以相同；所有无关箱子始终位于操作区间的下面。
void solve(int from, int to, int l, int r) {
    if (l == r) {
        if (from != to) moveBox(from, to);
        return;
    }
    int mid = (l + r) / 2;
    int low, high;
    if (from == to) {
        low = (from + 1) % 3;
        high = (from + 2) % 3;
    } else {
        low = to;
        high = 3 - from - to;
    }
    for (int i = l; i <= r; ++i) {
        int x = pile[from].back();
        moveBox(from, x <= mid ? low : high);
    }
    solve(low, to, l, mid);
    solve(high, to, mid + 1, r);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n, m;
    cin >> n >> m;
    for (int i = 0; i < n; ++i) {
        int x;
        cin >> x;
        pile[0].push_back(x);
    }
    solve(0, 0, 1, n);
    cout << ans.size() << '\n';
    for (auto [a, b] : ans) cout << a << ' ' << b << '\n';
    return 0;
}
```
