对于图中连接 $u$ 和 $v$ 的边，记边权 $w = u \oplus v$，则显然对于每个 $0 \leq k \leq n - 1$ 都恰有 $2^{n - 1}$ 条边的边权为 $2^k$，于是我们不妨在树上 DFS 时钦定走到的第 $i$ 条边边权为 $2^{i - 1}$，设 $u$ 到根路径上的异或和为 $a_u$，这样只要恰当在图上钦定 $2^{n - 1}$ 个不同的树根就可以通过 $\{a_i\}$ 确定 $2^{n - 1}$ 棵边不交的树。树根的钦定不恰当就是存在一条边 $(u, v)$ 被两个不同的根 $x$ 和 $y$ 同时选中，也就是 $u$ 到 $x$ 路径上的异或和与 $v$ 到 $y$ 路径上的相等，于是 $x$ 到 $y$ 路径上的异或和即为 $(u, v)$ 的边权，而 $\operatorname{popcount}(w) = 1$，所以要求树根合法只要保证 $\operatorname{popcount}(x \oplus y) \neq 1$，即任何 $x$ 都满足 $2 \mid \operatorname{popcount}(x)$ 即可。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 16 + 10;

struct{
    int v, nex;
} edge[maxn << 1];

int n, tot = 0;
int a[maxn];
int head[maxn], top = 0;

inline void add(int u, int v, bool o = true){
    edge[++top].v = v, edge[top].nex = head[u], head[u] = top, o && (add(v, u, false), 1538);
}

inline void dfs(int u, int fa){
    for (int i = head[u]; i; i = edge[i].nex){
        const int v = edge[i].v;
        v != fa && (a[v] = a[u] ^ (1 << tot++), dfs(v, u), 1538);
    }
}

int main(){
    scanf("%d", &n);
    for (int i = 1; i <= n; i++){
        int u, v;
        scanf("%d %d", &u, &v), add(u, v);
    }
    dfs(0, -1), printf("%d\n", 1 << n - 1);
    for (int sta = 0; sta < 1 << n; sta++){
        if (!(__builtin_popcount(sta) & 1)){
            for (int i = 0; i <= n; i++){
                printf("%d ", sta ^ a[i]);
            }
            putchar('\n');
        }
    }

return 0;
}
```
