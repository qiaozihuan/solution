考虑 $S=2$ 的时候怎么做，相当于左右集合中任意元素出现次数差不超过 $1$。考虑设一行为一条无向边，相当于给边定向使得任意一点的出入度之差不超过 $1$。考虑欧拉回路，对于奇点与超级源点相连即可。

拓展到 $S=2^k$ 的做法。考虑将大问题划分成子问题，即将 $[1,2^k]$ 分割成 $[1,2^{k-1}],(2^{k-1},2^k]$ 两部分，进而划分出对于每个评测机，每个题目时间区间。通过欧拉回路，使得将每道题目尽量平均地分配到两个集合。

这样做对的本质是，不考虑相对顺序，将 $N$ 个数尽量均匀地分到 $2^k$ 个集合中，分出的最小数与最大数的差不超过 $1$。而每次的分治恰好就是实现了这样的过程，进而全局都是对的。

具体的实现，只要看当前点作为入点是否被划分到分治的对应区域即可。

```cpp
#include <vector>
#include <iostream>

using namespace std;

const int M = 2e6 + 10;
const int N = 1e5 + 10;

bool used[M];

struct Edge { int v, nxt; int col, i, j; } e[M];
int head[M], tot, deg[M];
void add (int u, int v, int col, int i, int j) { e[++ tot] = {v, head[u], col, i, j}; head[u] = tot; used[tot] = 0; }
void link (int u, int v, int col, int i, int j) { deg[u] ++, deg[v] ++; add (u, v, col, i, j), add (v, u, col, i, j); }

int n, s, t;
vector <vector <int>> mat;

void euler (int u) {
    for (int& i = head[u]; i; ) {
        int now = i; i = e[i].nxt;
        if (used[now]) continue; 
        used[now] = used[now ^ 1] = true;
        if (e[now].col != n) if (mat[e[now].col][e[now].i] != u) swap (mat[e[now].col][e[now].i], mat[e[now].col][e[now].j]); 
        euler (e[now].v);
    }
}

void divide (int l, int r, auto& mat) {
    if (l == r) return ;
    int mid = l + r >> 1;
    tot = 1; head[t + 1] = 0;
    for (int i = l; i <= r; i ++) for (int j = 0; j < n; j ++) head[mat[j][i]] = 0;
    for (int i = l; i <= mid; i ++) for (int j = 0; j < n; j ++) link (mat[j][i], mat[j][i + mid - l + 1], j, i, i + mid - l + 1);
    for (int i = l; i <= r; i ++)
        for (int j = 0; j < n; j ++)
            if (deg[mat[j][i]] & 1) link (t + 1, mat[j][i], n, 0, 0);
    euler (t + 1);
    for (int i = l; i <= r; i ++)
        for (int j = 0; j < n; j ++)
            euler (mat[j][i]);
    for (int i = l; i <= r; i ++)
        for (int j = 0; j < n; j ++)
            deg[mat[j][i]] = 0;
    deg[t + 1] = 0; 
        
    divide (l, mid, mat); divide (mid + 1, r, mat);
}

int main (void) {

    scanf ("%d%d%d", &n, &s, &t);
    mat.assign (n, vector <int> (s, 0));
    for (int i = 0; i < n; i ++) for (auto& p : mat[i]) scanf ("%d", &p);

    divide (0, s - 1, mat);

    for (const auto& p : mat) {
        for (const auto& j : p) printf ("%d ", j);
        puts ("");
    }

    return 0;
}
```
