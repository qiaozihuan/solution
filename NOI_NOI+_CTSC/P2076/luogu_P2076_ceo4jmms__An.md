upd:由于图片挂了，因此重新放上
## 题意简述
给出 $ 1 \le n \le 2 \times 10 ^ 5 $ 个平面直角坐标系内的点。点之间的距离为他们的曼哈顿距离。求其最小生成树。

## 思路
### 发现一：
![](https://cdn.luogu.com.cn/upload/image_hosting/ywt649k4.png?x-oss-process=image/resize,m_lfit,h_800,w_900)

对于如图所示的 $ A $ 点，其在最小生成树里只会直接连接阴影区域内最多一个点。
### 发现二：
$ A $ 点必定连向该区域内曼哈顿距离下距离它最近的点
#### 证明：
不妨设 $ A , B $ 在相对点 $ O $ 的极角为 $ [ \frac{π}{4} , \frac{π}{2} ] $ 的区域内，且 $ |OA| < |OB| $ ，比如下图所示：![](https://cdn.luogu.com.cn/upload/image_hosting/3pmvq78l.png?x-oss-process=image/resize,m_lfit,h_800,w_900)

设 $ A(x_0 , y_0) , B(x_1 , y_1) $ 。且由于其相对点 $ O $ 的极角范围可知 $ x_0 , x_1 >0 , y_0 - x_0 , y_1 - x_1 > 0 $ , 故 $ |OA| = x_0 + y_0 , |OB| = x_1 + y_1 $ 。下面分情况来讨论：

1.  若 $ A $ 在 $ B $ 的右上方 ，则不可能有 $ |OA| < |OB| $；

2.  若 $ A $ 在 $ B $ 的左上方或上方 ，则 $ |AB| = x_1 - x_0 + y_0 - y_1 , |OB| - |AB| = x_0 - y_0 + 2y_1 $ , 由于 $ y_0 > y_1 > x_1 > x_0 > 0 $ , 若 $ |BO| < |AB| $ 则 $ x_0 + 2y_1 < y_0 $ ，故代入 $ |AO| = x_0 + y_0 > 2x_0 + 2y_1 , |BO| = x_1 + y_1 < 2y_1 < 2x_0 + 2y_1 < |AO| $，推得矛盾，故 $ |BO| \ge |AB| $ ，则连接 $ BO、AB $ 的总代价必然 $ \ge $ 连接 $ AO、AB $ 的总代价；

3. 若 $ A $ 在 $ B $ 的右下方或右方，则同 2 进行讨论；

4. 若 $ A $ 在 $ B $ 的左下方，则 $ |OA| + |AB| = |OB| $ ，同理连接 $ BO、AB $ 的总代价必然 $ > $ 连接 $ AO、AB $ 的总代价。

因此我们需要做的就是对每个点选择区域内距离最近的点连双向边。

下面考虑一些细节，依然按照极角范围在 $ [ \frac{π}{4} , \frac{π}{2} ] $ 考虑，若在 $ [ -\frac{π}{4} , \frac{π}{2} ] $ 时可通过坐标变化到对应区域，其他区域可以由该点左边的点向其连边，也就是每个点只向在它右边的点连边。

 
 
首先，设当前考虑的点为 $ A(x_0 , y_0) $ ，其中任意一个在对应区域内的点为 $ B(x_1 , y_1) $ ，则：

1.显然有 $ x_0 < x_1 , y_0 < y_1 $;

2.$ AB $ 连线的斜率必定大于等于一、三象限角平分线（即直线 $ y = x $ ) , 则 $ \frac{y_1 - y_0}{x_1 - x_0} \ge 1 $ , 化简得 $ y_1 - x_1 \ge y_0 - x_0 $ (这里并不用舍去 $ x_0 = x_1 $ )

3.求到 $ AB = x_1 - x_0 + y_1 - y_0 $ 最小 , 由于对于 $ A $ 来说 $ x_0 , y_0 $ 一定 ， 故求 $ x_1 + y_1 $ 最小

代码实现时，按横坐标排序从后往前考虑，维护满足第二条限制的最小的 $ x + y $ 即可。

则建完图后得到一张 $ n $ 个点，$ 8n $ 条边的图，直接跑任意最小生成树算法即可。

## 代码

```
#include <bits/stdc++.h>
#define int long long
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define lop(i, a, b) for (int i = (a); i < (b); i++)
#define dwn(i, a, b) for (int i = (a); i >= (b); i--)
#define iosfst ios::sync_with_stdio(false); cin.tie(0), cout.tie(0)
#define pr pair<int, int>
#define mp(a, b) make_pair(a, b)
#define fr(x) freopen(x".in", "r", stdin), freopen(x".out", "w", stdout)
#define pb push_back
using namespace std;
const int N = 2e5 + 10, inf = 1061109567, fff = 2e9 + 1000;
int n, val[N], who[N], bk[N][2], mem[N];
int changex[10] = { 0, 1, 1, -1, -1, 1, 1, -1, -1 };
int changey[10] = { 0, 1, -1, -1, 1, 1, -1, -1, 1 };
int changec[10] = { 0, 0, 0, 0, 0, 1, 1, 1, 1 };
struct gg {
    int x, y, dif, sum, ox, oy, rk, id;
} node[N];
struct fuck {
    int fi, se;
};
namespace seg {
int mi[N << 2], num[N << 2];
void push_up(int p) {
    mi[p] = min(mi[p << 1], mi[p << 1 | 1]);
    if (mi[p << 1] > mi[p << 1 | 1]) num[p] = num[p << 1 | 1];
    else num[p] = num[p << 1];
    return;
}
void build(int l, int r, int p) {
    if (l == r) {
        mi[p] = node[l].sum;
        num[p] = l;
        return;
    }
    int mid = (l + r) >> 1;
    build(l, mid, p << 1);
    build(mid + 1, r, p << 1 | 1);
    push_up(p);
    return;
}
void update(int l, int r, int p, int tar) {
    if (l == r) {
        mi[p] = mem[who[l]];
        num[p] = who[l];
        return;
    }
    int mid = (l + r) >> 1;
    if (tar <= mid) update(l, mid, p << 1, tar);
    else update(mid + 1, r, p << 1 | 1, tar);
    push_up(p);
    return;
}
fuck qnum(int l, int r, int p, int tl, int tr) {
    fuck re = { fff, 0 }, tmp;
    if (tl > tr) return re;
    if (tl <= l && r <= tr) {
        fuck rea = { mi[p], num[p] };
        return rea;
    }
    int mid = (l + r) >> 1;
    if (tl <= mid) {
        tmp = qnum(l, mid, p << 1, tl, tr);
        if (tmp.fi < re.fi) re = tmp;
    }
    if (tr >= mid + 1) {
        tmp = qnum(mid + 1, r, p << 1 | 1, tl, tr);
        if (tmp.fi < re.fi) re = tmp;
    }
    return re;
}
}
vector<pr> ans;
namespace tree {
int cnt, head[N], fa[N], tot, f[N][19], len[N][19], dep[N], res;
map<pr, bool> ex;
struct edge {
    int u, v, w, next;
} side[N << 4];
struct data {
    int u, v, w;
} con[N << 3];
void insert(int u, int v, int w) {
    struct edge add = { u, v, w, head[u] };
    side[++cnt] = add;
    head[u] = cnt;
    return;
};
int get(int x) {
    if (fa[x] != x) fa[x] = get(fa[x]);
    return fa[x];
}
void uni(int x, int y) { fa[get(x)] = get(y); return; }
bool cop2(data x, data y) { return x.w < y.w; }
void dfs(int now, int g, int w) {
    f[now][0] = g;
    len[now][0] = w;
    dep[now] = dep[f[now][0]] + 1;
    rep (i, 1, 18) {
        f[now][i] = f[f[now][i - 1]][i - 1];
        len[now][i] = max(len[now][i - 1], len[f[now][i - 1]][i - 1]);
    }
    for (int i = head[now]; i; i = side[i].next) {
        int v = side[i].v;
        if (v == f[now][0] || f[v][0] == now) continue;
        dfs(v, now, side[i].w);
    }
    return;
}
int span() {
    sort(con + 1, con + 1 + tot, cop2);
    rep (i, 1 ,n) fa[i] = i;
    rep (i, 1, tot) {
        int u = con[i].u, v = con[i].v, w = con[i].w;
        if (get(u) != get(v)) {
            uni(u, v);
            res += w;
            ans.push_back(make_pair(u, v));
        }
    }
    return res;
}
int lca(int u, int v) {
    int ma = 0;
    if (dep[u] < dep[v]) swap(u, v);
    dwn (i, 18, 0) if (dep[f[u][i]] >= dep[v]) ma = max(ma, len[u][i]), u = f[u][i];
    if (u == v) return ma;
    for (int i = 18; i >= 0; i--) if (f[u][i] != f[v][i]) ma = max(ma, len[u][i]), ma = max(ma, len[v][i]), u = f[u][i], v = f[v][i];
    return max(ma, max(len[u][0], len[v][0]));
}
}
inline int get_dis(int x, int y) { return abs(bk[x][0] - bk[y][0]) + abs(bk[x][1] - bk[y][1]); }
inline bool cop1(gg x, gg y) { return x.dif < y.dif; }
inline bool cop3(gg x, gg y) {
    if (x.x == y.x) return x.y < y.y;
    return x.x < y.x;
}
inline bool cop4(gg x, gg y) { return x.id < y.id; }
void init() {
    memset(tree::head, 0, sizeof(tree::head));
    tree::ex.clear();
    tree::tot = tree::cnt = 0;
    memset(tree::f, 0, sizeof(tree::f)), memset(tree::len, 0, sizeof(tree::len)), memset(tree::dep, 0, sizeof(tree::dep));
    return;
}
void solve() {
    cin >> n;
    rep (i, 1, n) cin >> node[i].ox >> node[i].oy, node[i].id = i;
    init();
    rep (i, 1, 8) {
        memset(seg::mi, 0x3f, sizeof(seg::mi));
        rep (j, 1, n) {
            node[j].x = node[j].ox * changex[i], node[j].y = node[j].oy * changey[i];
            if (changec[i]) swap(node[j].x, node[j].y);
            bk[node[j].id][0] = node[j].x, bk[node[j].id][1] = node[j].y, node[j].dif = node[j].y - node[j].x, node[j].sum = node[j].x + node[j].y, mem[node[j].id] = node[j].sum;
        }
        sort(node + 1, node + 1 + n, cop1);
        rep (j, 1, n) node[j].rk = j, val[j] = node[j].dif, who[j] = node[j].id;
        sort(node + 1, node + 1 + n, cop3);
        dwn (j, n, 1) {
            seg::update(1, n, 1, node[j].rk);
            int l = lower_bound(val + 1, val + 1 + n, node[j].dif) - val;
            fuck point1 = seg::qnum(1, n, 1, l, node[j].rk - 1), point2 = seg::qnum(1, n, 1, node[j].rk + 1, n), point;
            if (point1.fi < point2.fi) point = point1;
            else point = point2;
            int u = point.se, v = node[j].id;
            if (!u || !v || point.fi == inf) continue;
            if (u > v) swap(u, v);
            if (u == v) continue;
            tree::con[++tree::tot].u = u, tree::con[tree::tot].v = v, tree::con[tree::tot].w = get_dis(point.se, node[j].id);
        }
    }
    int res = tree::span();
    cout << res << '\n';
    lop (i, 0, ans.size()) cout << ans[i].first << ' ' << ans[i].second << '\n';
    return;
}
signed main() {
	iosfst;
    int t;
    t = 1;
    while (t--) solve();
    return 0;
}
```
常数有点大，可将线段树改为 BIT
