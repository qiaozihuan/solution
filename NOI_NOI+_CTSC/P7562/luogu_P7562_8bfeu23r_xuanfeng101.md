## 前言
一道需要对 set 内在机制有一定了解的题。
## 题解
首先对于**最小字典序**问题不难想到我们要**按位贪心**，这里我们肯定希望编号较小的区间可以被选中，所以自然想到可以**贪心**的看从小到大的编号能不能被选中，那么这里肯定涉及一个判断问题，就是选择这个区间后我们能不能满足选 $k$ 个的条件，这也是我们这道题的**难点**和**关键点**。

首先看到区间权值很大，先不难想到**离散化**一下，然后我们可以模拟这个过程，假设现在已经遍历到了第 $i$ 个区间，此时剩余可用空间是确定的，所以我们可以考虑求出加入第 $i$ 个区间后，对在次情况下**可以插入区间个数的最大值**，然后判断能不能取，那么由题意知道，我们参加活动必须在**连续的可用区间**中，所以我们可以用 set 这一个利器来维护区间，并判断区间有没有交，具体的内置比较函数就是形如 $l_i < r_j$ 可以手玩一下，发现所有**有交集**的区间，都满足在此情况下**正反比较值**都为 0，而 set 判断元素相等运用的是 $\neg(a < b) \land \neg(b < a)$ 为真则相等，所以就巧妙的**判重**。

那么划分区间解决完之后，每次我们还要求一段可用区间最多能放几个区间，这个具有**每次向右扩张的性质**，那么这个就可以考虑**倍增**，设 $f_{i, j}$ 表示从 $i$ 时刻开始，选 $2 ^ j$ 个区间的**最小右端点时刻**，可以进行预处理， 有转移 $f_{i, j} = f_{f_{i, j - 1}, j - 1}$，不过需要注意转移的边界问题，和开始右端点的初始化。

有了这些东西以后，**贪心模拟**全过程即可。
## 时间复杂度
$O(n \log n)$
## Code

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10;
int n, k;
int f[N * 2][20], cnt;
int ans[N], idx;
vector<int> q;
struct Node
{
    int l, r;
    bool operator< (const Node &w) const
    {
        return r < w.l;
    }
}a[N];
set<Node> s;

int find(int x)
{
    return lower_bound(q.begin(), q.end(), x) - q.begin() + 1;
}

void init()
{
    s.insert((Node){1, (int)q.size()});
    memset(f, 0x3f, sizeof f);
    for (int i = 1; i <= n; i ++ ) f[find(a[i].l)][0] = min(f[find(a[i].l)][0], find(a[i].r));
    for (int i = q.size(); i >= 1; i -- ) f[i][0] = min(f[i][0], f[i + 1][0]);
    
    for (int j = 1; j < 20; j ++ )
        for (int i = 1; i <= q.size(); i ++ )
            if (f[i][j - 1] <= q.size()) 
                f[i][j] = f[f[i][j - 1]][j - 1];    
}

int ask(int l, int r)
{
    int res = 0;
    for (int i = 19; i >= 0; i -- )
        if (f[l][i] <= r)
            l = f[l][i], res += 1 << i;
    return res;
}
 
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> k;
    for (int i = 1; i <= n; i ++ )
    {
        int l, r;
        cin >> l >> r;
        a[i] = {l, r};
        q.push_back(l), q.push_back(r);
    }
    sort(q.begin(), q.end());
    q.erase(unique(q.begin(), q.end()), q.end());
    init();
    cnt = ask(1, q.size());
    if (cnt < k) 
    {
        cout << -1;
        return 0;
    }
    for (int i = 1; i <= n && k; i ++ ) 
    {
        int l = find(a[i].l), r = find(a[i].r);
        auto it = s.find({l, r});
        if (it == s.end() || (*it).l > l || (*it).r < r) continue;
        int t = ask((*it).l, (*it).r) - ask((*it).l, l) - ask(r, (*it).r);
        if (cnt - t >= k - 1)
        {
            cnt -= t;
            k -- ;
            ans[ ++ idx] = i;
            Node t1 = {(*it).l, l}, t2 = {r, (*it).r};
            s.erase(it);
            s.insert(t1), s.insert(t2);
        }
    }
    for (int i = 1; i <= idx; i ++ ) cout << ans[i] << endl;
    return 0;
}
```
