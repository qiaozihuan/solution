首先建虚根把所有树连起来。考虑记 $f_u$ 表示进入 $u$ 子树时的最少存款使得进入 $u$ 子树后能赚钱，记 $g_u$ 表示这种情形下能赚的金额，如果无论如何都赚不了钱则 $f_u \gets +\infty$。

如果 $a_u > 0$，那么 $f_u \gets 0$ 即可，否则维护当前手上的金额 $now \gets 0$，考虑进入一个 $f_v$ 最小的 $v$ 子树，如果 $f_v > now$ 那么就 $f_u \gets f_u + f_v - now$，这时你就赚了 $g_v$ 的钱，使 $now \gets now + g_v$。但是以 $f_v$ 进入 $v$ 时不一定把能赚的钱都赚了，换而言之 $g_v$ 并不是在 $v$ 子树内能赚到的最大值，仍然有一些更深的子树因为一开始的金额不够而进不去。我们记集合 $S_v$ 表示以 $f_v$ 进入 $v$ 后没有进入但是父亲被进入的节点，这样我们考虑完一个 $v$ 后就可以接着考虑 $S_v$ 里面的节点。

计算 $f_u$ 的操作形如加入一个新的点，加入一个集合里的点，取出 $f_v$ 最小的点，用优先队列维护并使用启发式合并就可以做到 $\mathcal{O}(n\log^2n)$ 了。最后把当前能去的点用优先队列维护，每次取出 $f_u$ 最小的，如果 $f_u$ 不超过当前手上的金额就把金额加上 $a_u$ 即可。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 3e5 + 10;

struct{
    int v, nex;
} edge[maxn];

int n;
long long k, res = 0;
int a[maxn];
long long f[maxn], g[maxn];
priority_queue<pair<long long, int>, vector<pair<long long, int> >, greater<pair<long long, int> > > q[maxn];
int head[maxn], top = 0;

inline void add(int u, int v){
    edge[++top].v = v, edge[top].nex = head[u], head[u] = top;
}

inline void dfs(int u){
    for (int i = head[u]; i; i = edge[i].nex){
        const int v = edge[i].v;
        dfs(v);
    }
    q[u].push(make_pair(0, u));
    long long sum = 0;
    while (!q[u].empty() && q[u].top().first <= 1e18){
        const int now = q[u].top().second;
        q[u].pop();
        sum < f[now] && (f[u] += f[now] - sum, sum = f[now]);
        if (now == u){
            sum += a[u];
            for (int i = head[u]; i; i = edge[i].nex){
                const int v = edge[i].v;
                q[u].push(make_pair(f[v], v));
            }
        }else{
            sum += g[now], q[now].size() > q[u].size() && (swap(q[u], q[now]), 1538);
            for (;!q[now].empty(); q[u].push(q[now].top()), q[now].pop());
        }
        if (sum > f[u]){
            g[u] = sum - f[u];
            break;
        }
    }
    !g[u] && (f[u] = 2e18);
}

int main(){
    scanf("%d %lld", &n, &k), n++;
    for (int i = 2; i <= n; i++){
        int fa;
        scanf("%d %d", &a[i], &fa), add(fa + 1, i);
    }
    dfs(1), q[0].push(make_pair(f[1], 1)), res = k;
    while (!q[0].empty() && q[0].top().first <= res){
        const int u = q[0].top().second;
        q[0].pop(), res += a[u];
        for (int i = head[u]; i; i = edge[i].nex){
            const int v = edge[i].v;
            q[0].push(make_pair(f[v], v));
        }
    }
    printf("%lld", res - k);

return 0;
}
```
