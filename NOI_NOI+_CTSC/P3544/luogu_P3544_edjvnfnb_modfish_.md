## 思路
容易发现，当某个点的值确定后，只要解是存在的，其余所有与之连通的点的值都会被确定。

提出结论：当某个连通块中存在奇环时，这个连通块的解要么不存在，要么唯一。证明是容易的，设这 $m$ 个点的值为 $v_1,v_2,\dots,v_m$，则有如下限制：

$$\begin{cases}v_1+v_2=b_1\\v_2+v_3=b_2\\\dots\\v_m+v_1=b_m\end{cases}$$

这是一个 $m$ 元一次方程组，可以证明这 $m$ 个方程互不等价，故可以解出。若解不是非负整数，则无解。

顺便一提，之所以限定为奇环，是因为如果 $m$ 为偶数，那么有：

$$(v_1+v_2)-(v_2+v_3)+(v_3+v_4)-\dots+(v_{m-1}+v_m)=v_m+v_1$$

故由前 $m-1$ 项，可推出 $v_n+v_1=\sum_{i=1}^{m-1}b_i$，只有 $m-1$ 个方程是独立的，所以没有唯一解。

于是我们得出一种做法：直接钦定某个点 $r$ 的值为 $v_r=0$，然后 DFS 一棵生成树，确定每个点的值，之后寻找是否有奇环，有的话就反过来确定 $v_r$；否则，若这些值不互相矛盾，考虑到如果将 $v_r$ 加上 $1$，那么对于生成树上到 $r$ 距离为奇数的点 $x$，$v_x$ 应减去 $1$，而距离为偶数的应加上 $1$。于是可以将每个点的值 $v_x$ 用 $v_r$ 表示，列出不等式即可得到 $v_r$ 的范围，通过该范围确定减去的值的范围即可。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 5e5 + 5, maxm = 3e6 + 5;
const ll INF = (ll)1e18;

ll p[maxn], v[maxn], vl[maxn], vr[maxn];
int vis[maxn], dep[maxn];
int head[maxn], nxt[maxm << 1], to[maxm << 1], cnt = 0;
ll ww[maxm << 1];

void match(int u, int v, ll w){
    nxt[++ cnt] = head[u], to[cnt] = v, ww[cnt] = w, head[u] = cnt;
}
ll dfs(int x, int f){
    dep[x] = dep[f] + 1, vis[x] = 1;
    for(int i = head[x]; i; i = nxt[i]){
        int j = to[i];
        if(vis[j]){
            if(j == f) continue;
            if(v[x] + v[j] == ww[i]) return -INF;
            else{
                if((dep[x] ^ dep[j]) & 1) return INF;
                else{
                    if((v[x] + v[j] + ww[i]) & 1) return INF;
                    else return (dep[x] & 1) ? (ww[i] - v[x] - v[j]) / 2 : (v[x] + v[j] - ww[i]) / 2;
                }
            }
        }
        v[j] = ww[i] - v[x];
        ll res = dfs(j, x);
        if(res != -INF) return res;
    }
    return -INF;
}
int vis2[maxn], ps[maxn], pnt = 0;
void check(int x){
    vis2[x] = 1;
    ps[++ pnt] = x;
    for(int i = head[x]; i; i = nxt[i]){
        int j = to[i];
        if(vis2[j]) continue;
        v[j] = ww[i] - v[x];
        check(j);
    }
}

int main(){
    int n, m;
    scanf("%d %d", &n, &m);
    for(int i = 1; i <= n; i ++) scanf("%lld", &p[i]);
    for(int i = 1; i <= m; i ++){
        int u, v;
        ll w;
        scanf("%d %d %lld", &u, &v, &w);
        match(u, v, w), match(v, u, w);
    }
    ll ansl = 0, ansr = 0;
    for(int i = 1; i <= n; i ++){
        if(!vis[i]){
            ll res = dfs(i, 0);
            if(res == INF){
                printf("NIE\n");
                return 0;
            }else if(res == -INF){
                check(i);
                ll L = -INF, R = INF;
                for(int j = 1; j <= pnt; j ++){
                    int x = ps[j];
                    if(dep[x] & 1) L = max(L, 0 - v[x]), R = min(R, p[x] - v[x]);
                    else L = max(L, v[x] - p[x]), R = min(R, v[x] - 0);
                }
                if(L > R){
                    printf("NIE\n");
                    return 0;
                }
                ll resl = 0, resr = 0;
                while(pnt){
                    int x = ps[pnt --];
                    if(dep[x] & 1) resl += p[x] - (v[x] + L), resr += p[x] - (v[x] + R);
                    else resl += p[x] - (v[x] - L), resr += p[x] - (v[x] - R);
                }
                ansl += min(resl, resr), ansr += max(resl, resr);
            }else{
                v[i] = res;
                check(i);
                while(pnt){
                    int x = ps[pnt --];
                    vis[x] = 1;
                    if(v[x] < 0 || v[x] > p[x]){
                        printf("NIE\n");
                        return 0;
                    }
                    ansl += p[x] - v[x], ansr += p[x] - v[x];
                    for(int j = head[x]; j; j = nxt[j]){
                        int k = to[j];
                        if(v[x] + v[k] != ww[j]){
                            printf("NIE\n");
                            return 0;
                        }
                    }
                }
            }
        }
    }
    printf("%lld %lld\n", ansl, ansr);
    return 0;
}
```
