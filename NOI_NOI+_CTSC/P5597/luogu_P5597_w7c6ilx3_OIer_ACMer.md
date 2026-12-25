~~一道含水的题。~~

------------
第一眼看到紫色标识时，先是一惊，在看了看题面，学了学[题解](https://www.cnblogs.com/youth518/p/13850918.html)之后，~~建议降蓝~~。

------------
## 大致思路：
这道题作为一道洛谷月赛题，确实可以难倒不少人~~比如当年的我~~，但时过境迁，如今，这道题的难度已经显然没那么高。

题目主要讲了根据一个只包含 $0$、$1$、$2$、$3$ 的序列构造出一颗**完全二叉树**，记住，是**完全二叉树**。这说明这道题搜索肯定有些行不通，因为时间复杂度太高~~你说你会别的优化算法当我没说~~。接着给你个机器人，按照重复的指令在树上前行，但是，要求是如果**走着走着走到了根节点**，由于复读机的性质**再往前走就会离开二叉树**，因此将这种情况判定为**违规**，因此在构造序列时就提前处理出这种情况。

首先，就是**建树**，由于题目给出的是一段前序遍历，所以我们可以先件根节点再建左右儿子节点（根左右），在代码中体现就是先定一个 $t$ 变量**记录序列当前位置的数字是什么**，如果可以和 $1$ 按位与的结果为 $1$，说明只有左儿子，向左儿子递归，如果可以和 $2$ 按位与这说明有右儿子，向右儿子递归，如果两者都有，则都递归（用两个并列的 if 判断就可以实现）。

接着，有了这棵树，我们就可以开始构建指令序列，**由于这是一颗无限大的二叉树**，所以不合法的方案**仅存在于跳到根节点的父亲这一种，且由于指令会无限重复**，所以我们必须保证指令会**使得离开被标记的子树的时候，所有被标记的点已经全部访问完**，因为我们不会折返回去向上跳的。

规则知道了，我们开始考虑**枚举它是经过哪条路**径，从**哪个点离开整颗子树**的，只要保证**在走这条路经的同时遍历完所有的点**，且由于指令会**无限重复**，所以我们对于路径上每一个点，将**所有的子树求一个形态上的并集**，只要**使得整个并集能被访问**，那么所有的点都会被访问到。

在代码中，我们定义 $dep$ 为深度变量，$u$ 为此时到达的节点编号，如果 $u$ 不为 $1$，也就是不是根节点，就做以下操作：

1. 定义 $cur$ 数组为目前的遍历节点暂存变量，$cnt$ 是并集的树上节点数。

2. 做 while 循环，条件是 $cur$ 不为 $0$。

3. 枚举从 $1$ 到 $dep$ 各个深度，依次判断此时 $pth$ 里原先储存好的操作符是什么，将 $cur$ 赋值为该操作符所指定的接下来的遍历节点。

4. 枚举完后，将现在的遍历节点和原来的合并起来，成为一个新的并集。

5. while 循环结束后，计算 $ans$ 的值，根据前面的讲解，最后的答案是 $(cnt - 1) \times 2 + dep$。

6. 最终，我们记录答案，并进行下一层递归。


------------
## 代码如下：

```c++
#include <bits/stdc++.h>
using namespace std;
const int maxn = 2e3 + 5;
int ans = 1e9 + 7, cnt, cur, rt, pos;
char s[maxn], pth[maxn];
struct tree
{
    int lson, rson;
} tree[maxn], g[maxn];
void build(int &x)
{
    if (!x)
    {
        x = ++cnt;
    }
    int t = s[pos++] - '0';
    if (t & 1)
    {
        build(tree[x].lson);
    }
    if (t & 2)
    {
        build(tree[x].rson);
    }
}
void merge(int &x, int y)
{
    if (!x)
    {
        x = ++cnt;
    }
    if (y == cur)
    {
        return;
    }
    if (tree[y].lson)
    {
        merge(g[x].lson, tree[y].lson);
    }
    if (tree[y].rson)
    {
        merge(g[x].rson, tree[y].rson);
    }
}
void solve(int u, int dep)
{
    if (u != 1)
    {
        memset(g, 0, sizeof(g));
        cur = cnt = 1;
        while (cur)
        {
            const int t = cur;
            for (int i = 0; i < dep; i++)
            {
                cur = pth[i] == 'l' ? tree[cur].lson : tree[cur].rson;
            }
            merge(rt = 1, t);
        }
        ans = min(ans, (cnt - 1) * 2 - dep);
    }
    pth[dep] = 'l';
    if (tree[u].lson)
    {
        solve(tree[u].lson, dep + 1);
    }
    pth[dep] = 'r';
    if (tree[u].rson)
    {
        solve(tree[u].rson, dep + 1);
    }
}
int main()
{
    cin >> s;
    pos = 0;
    cnt = 1;
    build(rt = 1);
    solve(1, 0);
    cout << ans;
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/121345519)
