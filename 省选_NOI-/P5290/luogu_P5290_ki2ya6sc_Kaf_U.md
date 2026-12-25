启发式合并清新题。

---

题意简述：

给定一棵 $n$ 个点的树，点有点权。

请将所有点划分为若干个集合，要求每个集合要么只有一个点，要么集合内的任意两点不为祖先 - 后代关系；要求使得每个集合内点权最大值之和最小，求这个最小的和。

---

怎么比一般的启发式合并清新，畏惧了。

可能因为本题重点为贪心。

感觉别的题解表述都没很清晰……

首先维护集合可以使用 `std :: priority_queue` 或者 `std :: set`，这里使用前者。

首先根节点肯定只能单独成集合，然后依次处理其子节点；这启示我们总做法，先处理所有子树，然后将子节点所在的集合合并。

合并顺序是两棵树之间将集合大小较小者合并进较大者，多棵树之间根据对应集合大小从大往小合并。启发式合并板子嘛。

实际合并时对于两个集合中比较元素时我们贪心地保留较大者。证明：最后最大的元素会被计入答案，此处子树中子树的堆我们看作答案序列。

具体可以参考两条链时的情况，xht 说弄两个堆，每次取堆顶较大值计入答案并同时将两边的堆顶弹出，最后还要补上；这个东西的正确性显然，对于一个大的值，如果钦定它被计入答案，则我们贪心地选取一个小于它的最大值被它消除贡献一定是最优的。

那么现在处理完子树后一个堆就相当于一个子树内的答案序列，直接照着这个策略合并即可。

感觉比其他的启发式合并奇妙一些，因为这题的两个堆将小并入大似乎是自然的。

哦对了使用 `swap` 交换堆有风险，建议开个 $\text{id}$ 数组交换。

---

```c++
#include <bits/stdc++.h>
#define break ({break;})
#define continue ({continue;})
#define return(kafu) ({return kafu;})

using namespace std;
typedef long long i64;
typedef double f16;
typedef pair <int, int> pii;

const int N = 2e5 + 10;
int n, m[N], id[N], _ans[N];
priority_queue <int> q[N];
vector <int> g[N];

void DSU (int u, int f)
{
    for (int v : g[u])
    {
        if (v == f) continue;
        DSU (v, u);
        if (q[id[u]].size () < q[id[v]].size ()) swap (id[u], id[v]);
        int d = q[id[v]].size ();
        for (int i = 1; i <= d; i ++)
        {
            _ans[i] = max (q[id[u]].top (), q[id[v]].top ());
            q[id[u]].pop (), q[id[v]].pop ();
        }
        for (int i = 1; i <= d; i ++) q[id[u]].push (_ans[i]);
    }
    q[id[u]].push (m[u]);
}

int main ()
{
    cin >> n;
    for (int i = 1; i <= n; i ++) cin >> m[i];
    for (int i = 2, fa; i <= n; i ++)
        cin >> fa, g[fa].push_back (i), g[i].push_back (fa);
    for (int i = 1; i <= n; i ++) id[i] = i;
    DSU (1, 0);
    i64 ans = 0;
    while (q[id[1]].size ())
        ans += q[id[1]].top (), q[id[1]].pop ();
    cout << ans;
    return 0;
}
```
