思路简单全是套路但是写起来史杉题。首先相当于求一个最小生成树的权值，但是每条边有一个出现的时间。哎呦动态维护 MST 我会写 LCT，但是 LCT 只能加边不太支持撤销。咋整？每条边一个出现的时间段，我线段树分治先。所以说是线段树分治套 LCT。

* LCT 咋动态维护 MST 的？容易想到如果我们加入一条边 $(u, v, w)$，如果 $u, v$ 在一个环上，找出目前 MST 上 $u, v$ 路径上最大的边 $(mu, mv, mw)$，如果 $w < mw$ 就把 $(mu, mv)$ 断开连上 $(u, v)$。问题来了，怎么维护路径上最大边？如果你会 LCT 的话你发现 ```makepath(u, v)``` 一下那么 $u, v$ 路径上最大边就变成了 $v$ 子树内最大边。子树内最大边怎么维护？LCT 不好维护边的信息，我们**化边为点**。对于编号为 $id$ 的边 $(u, v, w)$，我们将其转化为编号为 $id + n$，权值为 $w$ 的点。然后维护子树内最大点权即可。

  有一些小细节问题，就是说你怎么知道你断的是哪条边。所以我们实际上维护的是子树内点权最大的点的编号，然后记录一下每个编号对应的那条边的信息：$u, v, w$。由于我的写丑了蒯的其他题的代码所以其实结构体里面的那个 $id$ 没必要存（我对边没有排序没有改变边的顺序所以不需要记录 $id$ 捏）。

* 线段树分治我会，但是怎么撤销的？众所周知，线段树分治有一个撤销这一段时间内所加的边的操作。我们把这些操作存进一个 vector，然后撤回的时候把边倒序弹出来就可以了。

* 虽然问的是最小生成树权值之和，但是我们不需要在 LCT 上额外维护这个东西。我们直接记录一个 $sum$ 表示目前 MST 上边权和，加边删边的时候改一下 $sum$ 就好了。

丢一个丑陋的代码，它常数过大甚至跑不过 P3206，大家谨慎食用。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define pii pair<int, int>
#define mr make_pair
#define fi first
#define se second
using namespace std;
const int N = 3e5 + 5;
int n, m, q;
bool qr[N];
ll sum;
struct Ed{
    int u, v, w, id;
}e[N];

namespace LCT{
    int fa[N], ch[N][2], ma[N], val[N], tag[N], stk[N];
    void pushup(int p) {
        ma[p] = val[p];
        int ls = ma[ch[p][0]], rs = ma[ch[p][1]];
        if(e[ma[p]].w < e[ls].w) ma[p] = ls; 
        if(e[ma[p]].w < e[rs].w) ma[p] = rs;
        return ; 
    }
    int child(int x) {
        return (ch[fa[x]][1] == x);
    }
    bool notroot(int x) {
        return (ch[fa[x]][0] == x || ch[fa[x]][1] == x);
    }
    void reverse(int x) {
        swap(ch[x][0], ch[x][1]), tag[x] ^= 1;
        return ;
    }
    void pushdown(int x) {
        if(tag[x]) {
            if(ch[x][0]) reverse(ch[x][0]);
            if(ch[x][1]) reverse(ch[x][1]);
            tag[x] = 0;
        }
        return ;
    }
    void rotate(int x) {
        int y = fa[x], z = fa[y], k = child(x), w = ch[x][k ^ 1];
        if(notroot(y)) ch[z][child(y)] = x;
        ch[x][k ^ 1] = y, ch[y][k] = w;
        if(w) fa[w] = y;
        fa[y] = x, fa[x] = z;
        pushup(y); return ;
    }
    void splay(int x) {
        int top = 0, y = x, z;
        stk[++top] = y;
        while(notroot(y)) stk[++top] = (y = fa[y]);
        while(top) pushdown(stk[top--]);
        while(notroot(x)) {
            y = fa[x], z = fa[y];
            if(notroot(y)) {
                if(child(x) == child(y)) rotate(y);
                else rotate(x);
            }
            rotate(x);
        }
        pushup(x); return ;
    }
    void access(int x) {
        for (int y = 0; x; y = x, x = fa[y]) {
            splay(x), ch[x][1] = y, pushup(x);
        }
        return ;
    }
    void makeroot(int x) {
        access(x), splay(x);
        reverse(x); return ;
    }
    int findroot(int x) {
        access(x), splay(x);
        while(ch[x][0]) pushdown(x), x = ch[x][0];
        splay(x); return x;
    }
    void makepath(int x, int y) {
        makeroot(x), access(y), splay(y);
        return ;
    }
    void link(int x, int y) {
        makeroot(x);
        if(findroot(y) != x) fa[x] = y;
    }
    void cut(int x, int y) {
        makeroot(x);
        if(findroot(y) == x && fa[y] == x && (!ch[y][0])) {
            fa[y] = ch[x][1] = 0, pushup(x);
        }
    }
} using namespace LCT;

vector <int> tr[N << 2];
vector <pii> del;

void modify(int p, int l, int r, int x, int y, int v) {
    if(x <= l && r <= y) {
        tr[p].emplace_back(v); return ;
    }
    int mid = (l + r) >> 1;
    if(x <= mid) modify(p << 1, l, mid, x, y, v);
    if(y > mid) modify(p << 1 | 1, mid + 1, r, x, y, v);
    return ;
}

void insert(int d) {
    int u = e[d].u, v = e[d].v, w = e[d].w, id = e[d].id;
    makeroot(u);
    if(findroot(v) != u) {
        sum += w;
        link(u, id + n), link(v, id + n);
        del.emplace_back(mr(id, -1));
        return ;
    }
    makepath(u, v);
    int mx = ma[v];
    if(w < e[mx].w) {
        sum -= e[mx].w, sum += w;
        cut(e[mx].u, e[mx].id + n), cut(e[mx].v, e[mx].id + n);
        del.emplace_back(mr(mx, 1));
        link(u, id + n), link(v, id + n);
        del.emplace_back(mr(id, -1));
    }
    return ;
}

void undo() {
    int id = del.back().fi, op = del.back().se;
    if(op == 1) {
        link(e[id].u, e[id].id + n), link(e[id].v, e[id].id + n);
    } 
    else {
        cut(e[id].u, e[id].id + n), cut(e[id].v, e[id].id + n);
    }
    del.pop_back(); return ;
}

void dele(int cnt) {
    while(del.size() > cnt) undo();
    return ;
}

void query(int p, int l, int r) {
    ll summ = sum; int cnt = del.size();
    for (int i : tr[p]) insert(i);
    if(l == r) {
        printf("%lld\n", sum + 1ll);
        sum = summ, dele(cnt);
        return ;
    }
    int mid = (l + r) >> 1;
    query(p << 1, l, mid), query(p << 1 | 1, mid + 1, r);
    sum = summ, dele(cnt);
    return ;
}

int main() {
    scanf("%d", &n);
    int mm = 0, t = 32766;
    for (int i = 1; i < n; ++i) {
        int u, v, w; scanf("%d %d %d", &u, &v, &w);
        e[++mm] = {u, v, w, mm};
        val[mm + n] = mm;
        modify(1, 1, t, 1, t, mm);
    }
    scanf("%d", &m);
    for (int i = 1; i <= m; ++i) {
        int u, v, w, l, r; scanf("%d %d %d %d %d", &u, &v, &w, &l, &r);
        e[++mm] = {u, v, w, mm};
        val[mm + n] = mm;
        modify(1, 1, t, l, r, mm);
    }
    m = mm;
    query(1, 1, t);
    return 0;
}
```
