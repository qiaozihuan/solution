### 思路

先只看一个固定的偶数长度序列。第一位一定选作左括号，最后一位一定不选；对内部的每个前缀 $w_2,\ldots,w_{2i+1}$，至少还要选出 $i$ 位。这样的前缀限制有一个贪心：每次新考虑两个位置，就把它们放进大根堆，再取出最大值作为左括号。最后，所有取出的数加上第一位，就是答案。

为什么可以在当前前缀中直接取最大值？假设之前取出的数已经固定。任何合法方案在当前前缀中，都至少还要选一个未固定的位置。把这个位置换成堆顶不会降低收益：更早的前缀已有此前固定的选择满足要求，更晚的前缀也没有少选位置。于是每一步都能把某个最优方案改成与贪心一致，贪心最终得到最优解。这里检查奇数长度前缀就足够，因为前一位之后的括号余额至少为 $1$，再读入一位也不会变成负数。

同样地，从右向左看，变成每次取一个尽可能小的数作为右括号。正向贪心结束时，大根堆留下的是内部“不选”的数；反向贪心结束时，小根堆留下的是内部“选中”的数。它们恰好互补。遇到相等权值时，我们给每个元素附上唯一编号，两种贪心都按同一套优先级打破平局；也可以理解为给权值加上极小的不同扰动，使最优选择唯一，而原问题的得分不变。

这就允许我们把两种贪心同时维护。记大根堆 `no` 存内部未选元素，小根堆 `yes` 存内部已选元素，当前首尾为 $F,L$，答案为 $ans$。末尾加入 $a,b$ 时，把 $L,a$ 放入 `no`，弹出最大值 $z$ 并转入 `yes`，答案增加 $z$，新的末尾是 $b$。开头加入 $a,b$ 时，把 $b,F$ 放入 `yes`，弹出最小值 $z$ 并转入 `no`，答案增加 $a+b-z$，新的开头是 $a$。一次操作只更新一侧贪心，另一个堆按互补关系同步更新，因此两种操作可以任意交替。

剩下的困难是首尾各插入一个数，它会改变内部位置的奇偶性。为此维护两套完全相同的结构：`all` 保存整段序列，`inner` 保存删去首尾后的序列。若整段前面加入 $a,b$，内部就要在前面加入 $b,F$；若整段后面加入 $a,b$，内部就要在后面加入 $L,a$。这两种修改仍然都是成对添加。

对于首尾分别加入 $x,y$ 的操作，新内部正好等于旧整段。于是先交换 `all` 和 `inner`，再对交换后的 `all` 依次在前面加入 $x,F$、在后面加入 $L,y$，就得到了新整段，新的 `inner` 已经是正确的。空队列首次插入时直接初始化，答案为新第一位。每次操作后输出 `all.ans` 即可；第一类操作的实际插入顺序是 $y,x$，要按题意传入。

### 复杂度分析

每次询问至多执行常数次堆插入、堆弹出和结构交换，每个堆的大小为 $O(Q)$。总时间复杂度为 $O(Q\log Q)$，空间复杂度为 $O(Q)$。多组测试按各自的 $Q$ 求和，答案使用 `long long`。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using Node = pair<int, int>;

struct Solver {
    priority_queue<Node> no;
    priority_queue<Node, vector<Node>, greater<Node>> yes;
    Node first, last;
    ll ans = 0;
    bool empty = true;

    void front(Node a, Node b) {
        if (empty) {
            first = a; last = b; ans = a.first; empty = false;
            return;
        }
        yes.push(b);
        yes.push(first);
        Node z = yes.top();
        yes.pop();
        no.push(z);
        ans += (ll)a.first + b.first - z.first;
        first = a;
    }

    void back(Node a, Node b) {
        if (empty) {
            front(a, b);
            return;
        }
        no.push(last);
        no.push(a);
        Node z = no.top();
        no.pop();
        yes.push(z);
        ans += z.first;
        last = b;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t;
    cin >> t;
    while (t--) {
        int q;
        cin >> q;
        Solver all, inner;
        for (int i = 0, type, x, y; i < q; ++i) {
            cin >> type >> x >> y;
            Node a = {x, 2 * i}, b = {y, 2 * i + 1};
            if (all.empty) {
                if (type == 1) all.front(b, a);
                else all.back(a, b);
            } else {
                Node f = all.first, l = all.last;
                if (type == 1) {
                    all.front(b, a);
                    inner.front(a, f);
                } else if (type == 3) {
                    all.back(a, b);
                    inner.back(l, a);
                } else {
                    swap(all, inner);
                    all.front(a, f);
                    all.back(l, b);
                }
            }
            cout << all.ans << '\n';
        }
    }
}
```
