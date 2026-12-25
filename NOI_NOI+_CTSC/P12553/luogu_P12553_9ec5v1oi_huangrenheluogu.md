对于不是 `?` 的点，容易知道这些点的字符，以及最后进入的循环。同样的循环应当放一个，容易发现这个是优秀的。显然至少需要 $1$ 个，而如果放 $1$ 个之后其余在环上的点可以依次接在后面。

考虑构造出所有环，先找到对于每个在环上的点，是在环的哪个位置。如果有多个点在同一个位置，可以连到下一个点满足要求。如果没有对应的点，应当用 `?` 来凑。

考虑构造剩下的内向基环树的树边，可以随便找一个非环点 $x$，看看是否能找到点 $y$ 满足 $y$ 是 $x$ 的前缀的，则 $fa_x=y$。没有，则用 `?` 补充。

所有的字符串匹配或者找循环节部分可以用字符串哈希处理。

```cpp
#include <bits/stdc++.h>
#define pii pair<int, int>
#define fi first
#define se second
#define arr array<int, 3>
using namespace std;
bool f1;
const int N = 2005, B = 131, mod1 = 1e9 + 9, mod2 = 20090723;
int n, m, bel[N], buc[N], k, to[N], id[N];
char str[N][N * 3];
pii a[N][N * 3], qp[N * 3];
arr cir[N];
vector<vector<int> > vc, vec;
map<pii, int> mp;
char ans[N];
bool f2;
inline pii operator + (pii x, pii y) {
    x.fi += y.fi, x.se += y.se;
    if(x.fi >= mod1) x.fi -= mod1;
    if(x.se >= mod2) x.se -= mod2;
    return x;
}
inline pii operator + (pii x, int y) {
    x.fi += y, x.se += y;
    if(x.fi >= mod1) x.fi -= mod1;
    if(x.se >= mod2) x.se -= mod2;
    return x;
}
inline pii operator - (pii x, pii y) {
    x.fi -= y.fi, x.se -= y.se;
    if(x.fi < 0) x.fi += mod1;
    if(x.se < 0) x.se += mod2;
    return x;
}
inline pii operator * (pii x, int y) {
    x.fi = 1ll * x.fi * y % mod1, x.se = 1ll * x.se * y % mod2;
    return x;
}
inline pii operator * (pii x, pii y) {
    x.fi = 1ll * x.fi * y.fi % mod1, x.se = 1ll * x.se * y.se % mod2;
    return x;
}
inline pii gethsh(int x, int l, int r) {
    return a[x][r] - a[x][l - 1] * qp[r - l + 1];
}
inline void build(int i) {
    for(int j = 1; j <= n * 3; j++) {
        a[i][j] = a[i][j - 1] * B + (int)(str[i][j]);
    }
}
bool ban[N], vis[N];
inline void find(int x) {
    // cerr << "find " << x << ' ' << id[x] << endl;
    vis[x] = true; 
    for(int i = 1; i <= n; i++) {
        // cerr << x << ' ' << i << ' ' << ban[i] << ' ' << endl;
        if(!ban[i] && gethsh(x, 2, n * 3) == gethsh(i, 1, n * 3 - 1)) {
            // cerr << x << ' ' << i << endl;
            to[x] = i;
            return ;
        }
    }
    assert(k);
    int y = buc[k--];
    to[x] = y, bel[y] = bel[x], id[y] = id[x] + 1;
    assert(id[y]);
    int len = cir[bel[y]][2] - cir[bel[y]][1] + 1;
    for(int i = 1; i < n * 3; i++) str[y][i] = str[x][i + 1];
    str[y][n * 3] = str[x][n * 3 + 1 - len];
    ans[y] = str[y][1];
    ban[y] = false;
    build(y);
    // cerr << y << ' ' << (str[y] + 1) << endl;
    find(y);
}
int main() {
    // printf("%.2lfMB\n", (&f2 - &f1) / 1024.0 / 1024.0);
    // freopen("network.in", "r", stdin);
    // freopen("network.out", "w", stdout);
    scanf("%d", &n);
    qp[0] = {1, 1};
    for(int i = 1; i <= n * 3; i++) qp[i] = qp[i - 1] * B;
    for(int i = 1, l, r; i <= n; i++) {
        scanf("%s", str[i] + 1);
        if(str[i][1] == '?') {
            buc[++k] = i;
            ban[i] = true;
            continue ;
        }
        build(i);
        for(int j = n + 1; ; j++) {
            // cerr << gethsh(i, n, n * 3 - (j - n)).fi << ' ' << gethsh(i, n, n * 3 - (j - n)).se << ' ' << gethsh(i, j, n * 3).fi << ' ' << gethsh(i, j, n * 3).se << endl;
            if(gethsh(i, n, n * 3 - (j - n)) == gethsh(i, j, n * 3)) {
                l = n, r = j - 1;break ;
            }
        }
        if(mp.find(gethsh(i, l, r)) != mp.end()) {
            bel[i] = mp[gethsh(i, l, r)];
        }
        else {
            bel[i] = ++m;
            // cerr << i << ' ' << l << ' ' << r << endl;
            cir[m] = {i, l, r};
            for(int j = l; j <= r; j++) {
                mp[gethsh(i, j, j + (r - l))] = m;
            }
        }
        ans[i] = str[i][1];
    }
    vc.resize(m + 1);
    for(int i = 1; i <= n; i++) if(!ban[i]) {
        vc[bel[i]].push_back(i);
        // cerr << i << ' ' << bel[i] << endl;
    }
    for(int i = 1, len, x, l, r; i <= n; i++) if(!ban[i]){
        x = cir[bel[i]][0], l = cir[bel[i]][1], r = cir[bel[i]][2];
        len = r - l + 1;
        for(int j = 1, p, q; ; j++) {
            if(gethsh(x, l, l + n) == gethsh(i, j, j + n)) {
                p = l, q = r;
                while(j > 1 && str[i][j - 1] == str[x][q]) {
                    j--, p = q, q = p == l ? r : (p - 1);
                }
                // cerr << i << ' ' << j << ' ' << p - l + 1 << endl;
                if(j == 1) id[i] = p - l + 1;
                else id[i] = -j + 1;
                // cerr << "test " << i << ' ' << id[i] << endl;
                break ;
            }
        }
    }
    for(int i = 1, l, r, x, len; i <= m; i++) {
        x = cir[i][0], l = cir[i][1], r = cir[i][2], len = r - l + 1;
        // cerr << x << ' ' << l << ' ' << r << ' ' << len << endl;
        vec.clear(), vec.resize(len + 1);
        for(int o : vc[i]) if(id[o] > 0) {
            // cerr << "ins " << o << ' ' << id[o] << endl;
            vec[id[o]].push_back(o);
        }
        for(int j = 1; j <= len; j++) if(vec[j].empty()) {
            assert(k);
            // cerr << j << endl;
            vec[j].push_back(buc[k]);
            ans[buc[k]] = str[x][l + j - 1];
            for(int k = 1; k <= n * 3; k++) {
                str[buc[::k]][k] = str[x][l + (j + k - 2) % len];
            }
            // cerr << (str[buc[k]] + 1) << endl;
            build(buc[k]), id[buc[k]] = j, ban[buc[k]] = false;
            k--;
        }
        // for(int j = 1; j <= len; j++) {
        //     cerr << j << ' ' << vec[j][0] << ' ' << (str[vec[j][0]] + 1) << endl;
        // }
        for(int j = 1; j <= len; j++) for(int o : vec[j]){
            to[o] = vec[j % len + 1][0];
        }
    }
    // cerr << gethsh(3, 2, n * 3).fi << ' ' << gethsh(3, 2, n * 3).se << endl;
    // cerr << gethsh(2, 1, n * 3 - 1).fi << ' ' << gethsh(2, 1, n * 3 - 1).se << endl;
    for(int i = 1; i <= n; i++) if(id[i] < 0 && !vis[i]) {
        find(i);
    }
    while(k) {
        ans[buc[k]] = 'a', to[buc[k]] = buc[k], k--;
    }
    printf("%s\n", ans + 1);
    for(int i = 1; i <= n; i++) {
        printf("%d ", to[i]);
    }
    puts("");
    return 0;
}
```
