大常数选手惨遭资本做局。$O(n\log n)$ 居然比 $O(n\log^2 n)$ 慢，这究竟是人性的扭曲还是道德的沦丧！

答案看成 $[1, R]$ 减去 $[1, L - 1]$。路径统计显然是点分治，很容易想到对于每个分治中心，统计联通块中每个点到它的距离，以及这个点在哪个子树里面，分别记为 $(d_i, b_i)$。先预处理出来并按照 $d_i$ 排序（bfs 一下加入即可）。分治重心为 $o$，对于 $d_u + d_v \le x, b_u \not = b_v$，我们分别在 $u$ 到 $o$ 的路径上和 $v$ 到 $o$ 的路径上加入贡献。特比的这样 $o$ 点贡献会被算两次，要减去。树上差分即可。这个双指针一下正反扫两次。特别的要特判 $d_u \le x$ 的情况。于是 $O(n\log n)$。

口胡五分钟，卡常五小时。我卡常卡了一个晚上加上早上一个小时，需要注意
1. 可以把一些 dfs 改成 bfs。
2. $n$ 在 $10^6$ 不要再用 vector 存图了。
3. 统计的时候把一些重复的地方合并起来会变快。

代码：
```cpp
int que[N + 10], fr = 1, tl = 0;
int in()
{
    int k=0,f=1;char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
    while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
    return k*f;
}
void out(ll x)
{
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else out(x/10),putchar(x%10+'0');
}
bool vis[N + 10];
int siz[N + 10], fatt[N + 10], remain = N, maxpart = N, root = 0;
void getsiz(int u, int fa) {
    siz[u] = 1, fatt[u] = fa;
    for(int i = head[u]; i; i = nxt[i]) {
        int v = to[i];
        if(v == fa || vis[v]) continue;
        getsiz(v, u);
        siz[u] += siz[v];
    }
}
void getroot(int u, int fa) {
    fr = 1, tl = 0;
    que[++tl] = u;
    while(fr <= tl) {
        int f = que[fr]; fr++;
        int rest = 0;
        for(int i = head[f]; i; i = nxt[i]) {
            int v = to[i];
            if(vis[v] || v == fatt[f]) continue;
            rest = max(rest, siz[v]);
            que[++tl] = v;
        }
        rest = max(rest, remain - siz[f]);
        if(rest < maxpart) {
            maxpart = rest;
            root = f;
        }
    }
}

struct node {
    int val, bel, u;
} vec[N * L + 20];
int ssiz = 0;
int lll[N + 10], rr[N + 10];
int bel, maxn = 0, bl[N + 10];
void getdis(int u, int fat, int dep) {
    fr = 1, tl = 0;
    que[++tl] = u;
    siz[u] = 0;
    fatt[u] = fat;
    lll[u] = rr[u] = -1;
    while(fr <= tl) {
        int f = que[fr]; fr++;
        if(siz[f] > qr) break;
        if(siz[f]) {
            if(lll[u] == -1) lll[u] = ssiz;
            vec[ssiz++] = ((node){siz[f], bl[f], f});
            rr[u] = ssiz - 1;
        }
        maxn = siz[f];
        if(f == u) {
            for(int i = head[f]; i; i = nxt[i]) {
                int v = to[i];
                if(vis[v]) continue;
                bl[v] = v;
                fatt[v] = u;
                siz[v] = 1;
                que[++tl] = v;
            }
            continue;
        }
        for(int i = head[f]; i; i = nxt[i]) {
            int v = to[i];
            if(vis[v] || v == fatt[f]) continue;
            fatt[v] = f;
            siz[v] = siz[f] + 1;
            que[++tl] = v;
            bl[v] = bl[f];
        }
    }
}
void work(int u) {
    // cout << u << endl;
    vis[u] = 1;
    maxn = 0;
    getdis(u, 0, 0);
    for(int i = head[u]; i; i = nxt[i]) {
        int v = to[i];
        if(vis[v]) continue;
        getsiz(v, 0);
        remain = siz[v], root = 0, maxpart = N;
        getroot(v, 0);
        work(root);
    }
}

namespace lca {
    int fat[N + 10], dep[N + 10], mind[N + 10][21], C = 0, dfn[N + 10];
    void dfs(int u, int fa) {
        dfn[u] = ++C;
        fat[u] = fa;
        mind[C][0] = u;
        dep[u] = dep[fa] + 1;
        for(int i = head[u]; i; i = nxt[i]) {
            int v = to[i];
            if(v == fa) continue;
            dfs(v, u);
        } 
    }
    void prep() {
        dfs(1, 0);
        for(int j = 1; (1 << j) <= n; j++)
            for(int i = 1; i + (1 << j) - 1 <= n; i++)
                if(dep[mind[i][j - 1]] < dep[mind[i + (1 << (j - 1))][j - 1]])
                    mind[i][j] = mind[i][j - 1];
                else mind[i][j] = mind[i + (1 << (j - 1))][j - 1];
    }
    inline int lca(int u, int v) {
        if(u == v) return u;
        if(dfn[u] > dfn[v]) swap(u, v);
        int L = __lg(dfn[v] - dfn[u]);
        if(dep[mind[dfn[u] + 1][L]] < dep[mind[dfn[v] - (1 << L) + 1][L]])
            return fat[mind[dfn[u] + 1][L]];
        else return fat[mind[dfn[v] - (1 << L) + 1][L]];
    }
}
ll cf[N + 10];
inline void upd(int u, int v, int val) {
    if(!u || !v) return ;
    cf[u] += val;
    cf[v] += val;
    int l = lca::lca(u, v);
    cf[l] -= val;
    cf[lca::fat[l]] -= val;
    // cout << u << ' ' << v << ' ' << val << endl;
}
int tab[N + 10];
void calc(int x, int t) {
    for(int u = 1; u <= n; u++) {
        if(rr[u] < 0 || lll[u] < 0) continue;
        int l = lll[u], r = lll[u];
        for(r = rr[u]; r >= lll[u]; r--) {
            if(vec[r].val > x) continue;
            while(l > r && l > lll[u])
                l--, tab[vec[l].bel]--;
            while(l < r && vec[r].val + vec[l].val <= x)
                tab[vec[l].bel]++, l++;
            upd(vec[r].u, u, t * (l - tab[vec[r].bel] - lll[u]));
        }
        for(r = head[u]; r; r = nxt[r])
            tab[to[r]] = 0;
        for(r = lll[u]; r <= rr[u]; r++)
            tab[vec[r].bel]++;

        r = rr[u];
        for(l = lll[u]; l <= rr[u] - 1; l++) {
            if(vec[l].val > x) break;
            upd(vec[l].u, u, t * 1);
            tab[vec[l].bel]--;
            while(r >= lll[u] && vec[l].val + vec[r].val > x)
                tab[vec[r].bel]--, r--;
            int rest = (r - l) - tab[vec[l].bel]; 
            rest = max(rest, 0);
            upd(vec[l].u, u, t * rest);
            upd(u, u, -t * rest);
        } 
        if(vec[rr[u]].val <= x) upd(vec[rr[u]].u, u, t * 1);
        for(r = head[u]; r; r = nxt[r])
            tab[to[r]] = 0;
    }
}
void dp(int u, int fa) {
    for(int i = head[u]; i; i = nxt[i]) {
        int v = to[i];
        if(v == fa) continue;
        dp(v, u);
        cf[u] += cf[v];
    }
}
int main() {
    cin >> n >> ql >> qr;
    for(int i = 2, x; i <= n; i++)
        cin >> x, link(i, x), link(x, i);
    lca::prep();
    getsiz(1, 0);
    remain = n, maxpart = n, root = 0;
    getroot(1, 0);
    work(root);

    calc(qr, 1);
    if(ql > 1) calc(ql - 1, -1);
    dp(1, 0);
    for(int i = 1; i <= n; i++)
        cout << cf[i] << '\n';
}
```
