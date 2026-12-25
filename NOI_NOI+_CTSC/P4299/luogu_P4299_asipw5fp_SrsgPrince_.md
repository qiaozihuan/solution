# Luogu P4299 首都 Solution

题目传送门：[Luogu P4299 首都](https://www.luogu.com.cn/problem/P4299)。

推荐在我的 [博客](https://www.luogu.com.cn/blog/fy123333/LuoguP4299Solution) 中查看。

## 题目分析 Hint

先放上题目：

题目如下：

在 X 星球上有 $n$ 个国家，每个国家占据着 X 星球的一座城市，城市从 $1$ 至 $n$ 编号。开始时国家之间不会相连。

如果两国合并，A 国国王为了加强统治会修建一条连接这两座城市的公路。国家的首都会选在某个使得其他城市到它距离之和最小的城市。

有三种操作：

- `A x y`：表示某两个国家发生战乱，战胜国选择了 $x$ 城市和 $y$ 城市，在它们之间修建公路（保证其中城市一个在战胜国另一个在战败国）。
- `Q x`：询问当前编号为 $x$ 的城市所在国家的首都。
- `Xor`：询问当前所有国家首都编号的异或和。

数据方面：$1 \leq n \leq 1 \times 10^5, 1 \leq m \leq 2 \times 10^5$

首先看到“国家的首都会选在某个使得其他城市到它距离之和最小的城市”就可以知道这道题要维护树的重心。那么形式化来说，这道题第一个操作是加边合并树，第二个是查找树的重心编号，第三个是重心编号的异或和。那么需要支持动态的加边，考虑使用 LCT 来维护。

## 思路 Solution

维护子树不必多说，维护每个节点的子树大小和节点的虚儿子个数。接下来更新重心，在连接树之后，我们可以启发式合并，每 link 一次去看上次的重心是否还符合性质，不符合往前偏，但是复杂度略高。这里有一个性质很重要，合并树的时候，新的重心必定在之前两棵树重心的路径上，根据这个性质，我们可以在这条链上的去二分查找它的重心。根据重心性质——以重心为根的最大的子树节点数小于总结点数的一半，我们去统计这条链左端点的左子树大小和右端点的右子树大小，统计出来后和性质一比就能找到了，如果还是没有找到，接下去去跳儿子，统计出来那边偏大就往哪里跳。最后 $\operatorname{splay()}$ 一次保证复杂度，注意当树节点个数为偶数时可能用多个重心，这时候要找序号最小的。查找重心的复杂度就是 $O(\log n)$。刚才说到的启发式合并是 $O(\log^2 n)$。那么总复杂度，一个 $O(n \log n)$，一个 $O(n \log^2 n)$。都能过这道题，这里放上前者做法的代码，为了找根好找，用并查集维护重心。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e5 + 10, inf = INT_MAX;
int n, m, x, y, z, xr = 0;
int fa[maxn], chd[2][maxn], siz[maxn], sum[maxn], h[maxn];
bool rev[maxn];
char ch;
inline void pushUp(int x) {
    sum[x] = sum[chd[0][x]] + sum[chd[1][x]] + siz[x] + 1; // 子树大小加上虚儿子个数
}
inline void pushDown(int x) {
    if (rev[x]) {
        swap(chd[0][x], chd[1][x]);
        rev[chd[0][x]] ^= 1;
        rev[chd[1][x]] ^= 1;
        rev[x] = 0;
    }
}
inline bool nRoot(int x) {
    return chd[0][fa[x]] == x || chd[1][fa[x]] == x;
}
inline void pushAll(int x) {
    if (nRoot(x))
        pushAll(fa[x]);
    pushDown(x);
}
inline void rotate(int x) {
    int y = fa[x], z = fa[y], k = chd[1][y] == x, w = chd[!k][x];
    if (nRoot(y))
        chd[chd[1][z] == y][z] = x;
    chd[!k][x] = y;
    chd[k][y] = w;
    fa[w] = y;
    fa[y] = x;
    fa[x] = z;
    pushUp(y);
}
inline void splay(int x) {
    pushAll(x);
    while (nRoot(x)) {
        int y = fa[x];
        if (nRoot(y))
            rotate((chd[0][fa[y]] == y) ^ (chd[0][y] == x) ? x : y);
        rotate(x);
    }
    pushUp(x);
}
inline void access(int x) {
    for (int y = 0; x; x = fa[y = x]) {
        splay(x);
        siz[x] += sum[chd[1][x]];
        siz[x] -= sum[chd[1][x] = y];
        pushUp(x);
    }
}
inline void makeRoot(int x) {
    access(x);
    splay(x);
    rev[x] ^= 1;
}
inline void split(int x, int y) {
    makeRoot(x);
    access(y);
    splay(y);
}
inline void link(int x, int y) {
    split(x, y);
    siz[fa[x] = y] += sum[x];
    pushUp(y);
}
inline int find(int x) { // 并查集维护重心
    return (h[x] == x) ? x : h[x] = find(h[x]);
}
inline int update(int x) {
    int lft, rgt, j = sum[x] & 1, s = sum[x] >> 1, lsum = 0, rsum = 0, newp = inf, nowl, nowr; // lsum 是链左端点的左子树大小，rsum 同理
    while (x) {
        pushDown(x);
        nowl = sum[lft = chd[x][0]] + lsum;
        nowr = sum[rgt = chd[x][1]] + rsum;
        // 上面是统计大小
        if (nowl <= s && nowr <= s) {
            if (j) {
                newp = x;
                break;
            } else if (newp > x)
                newp = x; // 编号最小的
        }
        if (nowl < nowr) 
            lsum += sum[lft] + siz[x] + 1, x = rgt;
        else 
            rsum += sum[rgt] + siz[x] + 1, x = lft;
    }
    splay(newp);
    return newp;
}
signed main() {
    cin >> n >> m;
    for (int i = 1; i <= n; ++i)
        sum[i] = 1, h[i] = i, xr ^= i;
    while (m--) {
        ch = getchar();
        while (ch < '-') ch = getchar();
        switch(ch) {
            case 'A': {
                cin >> x >> y;
                link(x, y);
                split(x = find(x), y = find(y)); // 重心
                z = update(y);
                xr = xr ^ x ^ y ^ z;
                h[x] = h[y] = h[z] = z;
                break;
            }
            case 'Q': {
                cin >> x;
                cout << find(x) << "\n";
                break;
            }
            case 'X': {
                ch = getchar();
                while (ch < '-') ch = getchar();
                ch = getchar();
                while (ch < '-') ch = getchar();
                cout << xr << "\n";
                break;
            }
        }
    }
    return 0;
}
```
