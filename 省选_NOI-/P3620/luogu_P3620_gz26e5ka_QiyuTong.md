adhoc/wqs 天地灭，模拟费用流 保平安。

首先我们注意到当我们对原有序数组求差分得到数组 $d$ 之后，必然存在一种最优方案使得选择的匹配都是相邻匹配。

因此问题就转化成了 $d$ 中相邻两个数不能同时选，要求选 $k$ 个数，使得权值和最小。

然后我们发现这显然是一个最小权二分图 k 匹配问题，因为当我们把第奇数个点放左边，偶数个放右边，边权用位置差的时候，限制自然被建模了。如下：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/td7pkc94.webp)

经典的转化是，二分图匹配问题可以转化为网络流问题。所以我们将最小权二分图匹配转化为流量为 $k$ 时的最小费用最大流问题。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/96jadx9s.webp)

其中黑色的是这条边的费用，红色的是容量。

普通的费用流复杂度太高，显然不可做；因此我们考虑模拟费用流。

容易发现这张图里只有以下两种增广路：

第一种是一条从左往右的直线。这代表了我们直接选择一条两端有剩余流量的边。说人话就是在 $d$ 上选择了一个两边都未选择的数。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/ginvidfe.webp)

第二种是先走到某个左部点，然后沿上活沿下不停走折线退流，最后走到右侧汇点。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/vr20qnia.webp)

这条增广路的实际意义是，若我们将已选择的位置视为 $1$，未选择的视为 $0$。我们将某段极长的 $0,1,0,\cdots,0,1,0$ 段切换为 $1,0,1,\cdots,1,0,1$，并获得相应的代价。

第一种是很好维护的。我们只需要按每个 $d_i$ 的权值大小升序排序取出，要增广的时候分别看左右两侧的点是否已经被选中即可。

第二种则稍微困难一点，我们需要维护数组中所有选择序列为极长 $01$ 交替的连续段，并同时知道它们奇偶位置元素相加的和。这里采用了类似珂朵莉树状物进行维护，需要在插入的时候再次看左右位置是否已经在 `set` 里，进行合并，保证极长性。

最后跑 $k$ 次增广，用堆维护合法选择并惰性删除，每次选两种中增广代价较小的即可。

复杂度 $O(n\log n)$。

注意代码中维护的是 $1,0,1,\cdots,1,0,1$ 段，增广时需要加上两侧权值，减去中间维护好的奇数元素 $-$ 偶数元素。

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N = 1e5 + 5;
int n, s[N];
struct Node {
    int l, r;
    mutable int v; // 奇数元素 - 偶数元素
    Node(const int &il, const int &ir, const int &iv) : l(il), r(ir), v(iv) {}
    bool operator<(const Node &o) const { return l < o.l; }
};
struct Line {
    int l, r;
    int v;
    Line(const Node& x) {
        l = x.l, r = x.r;
        v = - x.v + s[x.l - 1] + s[x.r + 1]; // 扩展的代价
    }
    bool operator<(const Line &o) const { return v > o.v; } // 优先队列默认反向
};
set<Node> odt;
// 找到包含 x 的珂朵莉树节点，不存在返回 odt.end()
set<Node>::iterator get(int x) {
    auto it = odt.upper_bound(Node(x, 0, 0));
    if (it == odt.begin()) return odt.end();
    it--;
    if (it->r < x) return odt.end();
    return it;
}
// 安全删除
void erase(set<Node>::iterator x) {
    if (x == odt.end()) return;
    odt.erase(x);
}
// 向 set 中插入一个节点
void insert(Node d, priority_queue<Line>& q2) {
    auto it1 = get(d.l - 2), it2 = get(d.r + 2);
    int l = d.l, r = d.r, v = d.v;
    // 合并左右两侧节点
    if (it1 != odt.end()) l = it1 -> l, v += (it1 -> v) - s[d.l - 1];
    if (it2 != odt.end()) r = it2 -> r, v += (it2 -> v) - s[d.r + 1];
    erase(it1); erase(it2);
    odt.insert(Node(l, r, v));
    // 注意触碰边界后无法继续扩展
    if (l != 0 && r != n - 2)
        q2.emplace(Node(l, r, v));
}
int main() {
    int k;
    cin >> n >> k;
    vector<pair<int, int> > q1;
    for (int i = 0; i < n; ++i) {
        cin >> s[i];
    }
    for (int i = 0; i < n - 1; ++i) {
        s[i] = s[i + 1] - s[i]; // 差分
        q1.push_back({ i, s[i] });
    }
    // 预处理第一种增广
    sort(q1.begin(), q1.end(), [] (pair<int, int> a, pair<int, int> b) {
        return a.second < b.second;
    });
    // 模拟费用流
    int ans = 0, ptr = 0;
    priority_queue<Line> q2;
    for (int t = 0; t < k; ++t) {
        // 第一种增广
        while(ptr < q1.size()) {
            const int pos = q1[ptr].first;
            if (get(pos - 1) != odt.end() ||
                get(pos) != odt.end() ||
                get(pos + 1) != odt.end()) { // 检查行动是否合法
                    ptr++;
                    continue;
                }
            break;
        }
        const pair<int, int> chs1 = (ptr < q1.size()) ? q1[ptr] : make_pair(-1, INT_MAX);

        // 第二种增广
        while (!q2.empty()) {
            const Line line = q2.top();
            auto it = get(line.l);
            if (it != odt.end() && it->l == line.l && it->r == line.r) break; // 如果 set 不包含这个节点，说明情况已经改变，这个节点失效
            q2.pop();
        }
        auto chs2 = q2.empty() ? odt.end() : get(q2.top().l);
        const int w2 = q2.empty() ? INT_MAX : q2.top().v;

        // 比较代价选择行动
        if (chs1.second <= w2) {
            ptr++;
            ans += chs1.second;
            const int pos = chs1.first;
            insert(Node(pos, pos, s[pos]), q2);
        }
        else {
            q2.pop();
            ans += w2;
            insert(Node(chs2->l - 1, chs2->r + 1, s[chs2->l - 1] - chs2->v + s[chs2->r + 1]), q2);
            odt.erase(chs2);
        }
    }
    cout << ans << endl;
    return 0;
}
```

综上，我们成功用省选算法秒掉了蓝题。
