考虑任意生成树的非树边形成的环可以异或成任意环，所以我们只需要让这些环为 $0$ 即可。

记这些环的线性基大小为 $s$。假设 $k<s$，这可以用 $k$ 个数来表示这些环，则存在比原有线性基更小的基，不满足线性基的最小性。

这说明 $k\ge s$。然后显然有一种 $k=s$ 的构造：从高位到低位遍历基里的数，找到所有需要异或上这个数的环。我们不能随便在环上找一边异或上，因为这条边可能会影响其他环。但注意到这个环是由于非树边形成的，我们把它异或到非树边上即可，因为这条边只属于这一个环。

```cpp
int n, m, u, v, w;
struct ed { int v, w, nxt; } e[N << 1];
int H[N], et;
int vis[N], p[N];
int h[N];
vpi wk;

void ins(int x) {
    per(i, 30, 0) {
        if (x >> i & 1) {
            if (!h[i]) { h[i] = x; return; }
            x ^= h[i];
        }
    }
}
inline void add(int u, int v, int w) { e[++et] = {v, w, H[u]}, H[u] = et; }
void tar(int u) {
    vis[u] = 1;
    for (int i = H[u]; i; i = e[i].nxt) {
        int v = e[i].v, w = e[i].w;
        if (!vis[v]) p[v] = p[u] ^ w, tar(v);
        else if (u < v && (p[u] ^ p[v] ^ w)) ins(p[u] ^ p[v] ^ w), wk.pb({(i + 1) / 2, p[u] ^ p[v] ^ w});
    }
}
void solve() {
    rd(n), rd(m);
    rep(i, 1, m) {
        rd(u), rd(v), rd(w);
        add(u, v, w), add(v, u, w);
    }
    rep(i, 1, n) if (!vis[i]) tar(i);
    int ct = 0;
    rep(i, 0, 30) ct += !!h[i];
    wrt(ct), putchar(10);
    per(i, 30, 0) {
        if (!h[i]) continue;
        vi vec;
        for (auto &&[id, vl] : wk) {
            if (vl >> i & 1) vl ^= h[i], vec.pb(id);
        }
        wrt(h[i]), putchar(32), wrt(vec.size()), putchar(32);
        for (auto x : vec) wrt(x), putchar(32);
        putchar(10);
    }
}
```
