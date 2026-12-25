[题目传送门](https://www.luogu.com.cn/problem/P4625)
# 题意简述
有 $n \le 10^5$ 个点构成一棵树，尝试用最少数量的链覆盖树上的每条边，链之间可以交叉但是不能重叠。

依次求：
1. 最少需要多少条链；
2. 在第一问条件下，树上两个节点之间相互到达需要经过链的最小数量的最大值（链的数量 $-1$）。
3. 在第一问条件下，链长最大值的最小值。

**注意：第二问和第三问之间没有关系。**

# 分析
根据“任意从一个村庄沿着公路走到另一个村庄的方式都是唯一的。”那么村庄间的图构成一棵树，顺便也就把输入的边数确定了。

## 第一问
不妨先考虑整个图就是一条链，然后我们尝试去往上面添加新节点。

很显然只有添加在不是链的首尾部，也就是添加在度数不为 $1$ 的节点的时候才会需要增加链的数量，添完之后节点的度数一定 $\gt 2$，也就是所有换乘点的度数都一定 $\gt 2$。

一个显然的性质：**度数为奇数的节点一定是且仅是一条链的端点，为偶数的节点一定不是。**（每条链都会给它的端点贡献 $1$ 条边，如果这个性质不成立说明在这个不成立的点上肯定有两条链可以拼到一起。）

现在我们来看在一个已经分好的图上新增一个点的处理方法。

如果新增的点与一个奇数度数的点连接，那么只要把奇数度数点作为端点的链延长一下即可，总链数不变；如果与一个偶数度数的点连接，那么无论是断开偶数度数点上的某一条链，还是把新添的连接边单独作为链处理，结果都是总链数 $+1$。

现在我们从树上随便选两个相邻点连上形成原始的一条链（可以当作产生了一条新链），然后开始添相邻点。最终总共是 $n-1$ 次合并，其中当点 $i$ 产生新边时，如果 $\text{deg}_i=1$，那么（去重以后）没有产生新链的次数为 $0=\lfloor \frac{\text{deg}_i}{2}\rfloor$，否则没有产生新链的次数是 $\lfloor \frac{\text{deg}_i}{2}\rfloor$，总的链数就是 $s=n-1-\sum\lfloor \frac{\text{deg}_i}{2}\rfloor$ 。

## 第二问
不妨考虑每个必须换乘的节点 $x_i$ 在保留原图的祖孙关系的基础上生成的新图 $G$。

如果 $G$ 上两个节点之间的最大换乘次数为 $k$，那么在这条路径两端的换乘点各自再进行一次换乘，得到的显然是原图的最大换乘次数，即 $k+2$。

于是很显然这个问题就可以递归的去处理，而且每次生成 $G$ 节点数不大于原图节点数的 $\frac{1}{3}$（至少有三个点才能增加一个**新的**换乘点），肯定能缩下去。

### 递归边界
递归边界就是生成的图 $G$ 中节点数 $\lt 2$ 的时候。

如果 $G$ 中有 $0$ 个点,那么原图就是一条链，需要的最大换乘次数为 $0=0-2+2$；

如果 $G$ 中有 $1$ 个点，则原图需要的最大换乘次数显然为 $1=1-2+2$。

所以最后递归返回值可以合并写成 $\text{节点数} -2$，递归调用的时候刚好有个加二就解决了。

不过对于恰好是 $2$ 个节点的情况再缩一次图就肯定变成 $0$ 个点的情况，也可以合并进来（我代码是这样写的）。

### 生成 $G$
显然 $G$ 仍然是一颗树，所以可以从任意一个 $G$ 中的点对原图直接跑 bfs，然后记录当前节点在 $G$ 中的直接父亲是谁，最后把父亲和儿子之间的边连上就好。 

### 时间复杂度
每次生成 $G$ 是 $\Omicron(n)$，最多生成 $\lceil\log_{3}{n}\rceil$ 次，总的复杂度是 $\Omicron(n\log n)$，没有问题。

## 第三问
这个描述就很有二分答案的气息（~~所以上问也许也可以二分答案但我没想出来~~），所以就考虑如何判断对限定的最大链长 $len$ 能否满足第一问的限制。

考虑对于当前节点 $now$ 的每个儿子 $s_i$，对以 $s_i$ 为根的子树，显然只要子树上有最多一条链需要延伸出来就可以保证对于子树部分是满足第一问的。递归合并这些延伸出来的链，显然同样可以满足这一性质（其实从合并链的视角也可以类似推出第一问的结论），所以我们只需要考虑每棵子树层面上如何进行合并和保留，毕竟分到最小单位上就是单个的点而已，对应长度显然为 $1$。

在这里可以采用一种贪心的策略：在当前子树把尽可能长的链拼起来，给上一级树留的链尽可能短。只要取代法考虑一下显然可以知道做法正确性。

因此我们对子树留下的链排序后从大到小遍历，然后二分寻找与之相对应的最长且拼接后长度（原链长度之和+1）不超过给定长度限制的子链。

如果一棵子树上有多于 $1$ 条无法被合并的链那么在向上传递时必然都要经过子树的根和其父节点的边，与要求冲突，因此长度限制过短；反之，如果有最多 $1$ 条无法被合并的链，则将这条链（没有的话长度视为 $0$）加一（子树根节点）返回上一级处理即可。

**tips: 对于根节点为起始节点的子树，也就是原树，是不能有无法被合并的链的。**

### 时间复杂度
设当前节点的儿子个数为 $s$，递归部分每个节点各自算复杂度，后面排序和逐个二分都是 $\Omicron(s\log s)$，总和约为 $\Omicron(n\log n)$，没有问题。

## 总时间复杂度
第一问 $\Omicron(n)$，第二问第三问 $\Omicron(n\log n)$，总体上 $\Omicron(n\log n)$，可以过。

---

~~话说本题题号也不大啊怎么轮到我这个蒟蒻来写题解了~~

::::success[AC Code]
```cpp
#include <algorithm>
#include <iostream>
#include <queue>
#include <vector>

using namespace std;

const int maxn = 100000;

struct Node
{
    int ID;
    bool vis = false;
    vector<int> edge;
};

struct Queue
{
    int now;
    int fa;
};

int n, sum;
bool flag;
Node tree[20][maxn + 5];
queue<Queue> q;

int dfs(const int now, const int fa, const int max_len)
{
    vector<int> v;
    for (int i : tree[1][now].edge)
    {
        if (i == fa)
            continue;
        v.push_back(dfs(i, now, max_len));
    }
    if (!flag)
        return max_len + 1;
    sort(v.begin(), v.end());
    int num = 0, cnt = 0;
    while (!v.empty())
    {
        int now_len = v.back();
        v.erase(v.end() - 1);
        if (now_len > max_len)
        {
            flag = 0;
            return max_len + 1;
        }
        auto match = upper_bound(v.begin(), v.end(), max_len - now_len);
        if (match == v.begin())
        {
            if (cnt > 1)
            {
                flag = 0;
                return max_len + 1;
            }
            else
                num = now_len;
            cnt++;
        }
        else
        {
            match--;
            v.erase(match);
        }
    }
    if (now == 1 && tree[1][now].edge.size() % 2 == 0 && cnt)
        flag = 0;
    return num + 1;
}

int smaller(const int fa_tree_id)
{
    for (int i : tree[fa_tree_id][0].edge)
        if (tree[fa_tree_id][i].edge.size() > 2)
            tree[fa_tree_id + 1][0].edge.push_back(i);
    if (tree[fa_tree_id + 1][0].edge.size() <= 2)
        return int(tree[fa_tree_id + 1][0].edge.size()) - 2;
    while (!q.empty())
        q.pop();
    q.push(Queue{tree[fa_tree_id + 1][0].edge[0], tree[fa_tree_id + 1][0].edge[0]});
    tree[fa_tree_id][tree[fa_tree_id + 1][0].edge[0]].vis = 1;
    while (!q.empty())
    {
        Queue now = q.front();
        q.pop();
        if (tree[fa_tree_id][now.now].edge.size() > 2 && now.now != now.fa)
        {
            tree[fa_tree_id + 1][now.now].edge.push_back(now.fa);
            tree[fa_tree_id + 1][now.fa].edge.push_back(now.now);
        }
        for (int i : tree[fa_tree_id][now.now].edge)
        {
            if (tree[fa_tree_id][i].vis)
                continue;
            tree[fa_tree_id][i].vis = true;
            q.push(Queue{i, (tree[fa_tree_id][now.now].edge.size() > 2) ? now.now : now.fa});
        }
    }
    return smaller(fa_tree_id + 1) + 2;
}

signed main()
{
    ios::sync_with_stdio(false);
    cin >> n;
    sum = n - 1;
    for (int i = 1, u, v; i < n; i++)
    {
        cin >> u >> v;
        tree[1][u].edge.push_back(v);
        tree[1][v].edge.push_back(u);
    }
    for (int i = 1; i <= n; i++)
    {
        sum -= tree[1][i].edge.size() / 2;
        tree[1][0].edge.push_back(i);
    }
    cout << sum << endl;
    cout << smaller(1) + 2 << endl;
    int l = 1, r = n - 1;
    while (l <= r)
    {
        int mid = (l + r) >> 1;
        flag = 1;
        if (dfs(1, 1, mid) > mid + 1)
            flag = 0;
        if (!flag)
            l = mid + 1;
        else
            r = mid - 1;
    }
    cout << l + 1 << endl;
    return 0;
}
```
::::
