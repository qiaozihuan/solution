## 一、题意
很浅显易懂，不多赘述。
## 二、分析
考虑前四个操作是可以用树链剖分做完的，我们考虑第五个操作翻转。  
平衡树可以做翻转这个东西，我们直接把线段树换成平衡树。然后题目给的从点到点的祖先（包括父亲）这样的形式使得我们可以直接把序列拼起来翻转，然后在挨个分出来丢回去就好了。
## 三、实现要点
树剖和平衡树比较模版，不是难点。主要看翻转这个东西。先取出所有链挨个合起来，打个翻转标记，再挨个分出去。
```cpp
int cnt = 0;
if (dep[u] < dep[v])
    std::swap(u, v);
for (; begin[u] != begin[v]; u = fa[begin[u]]) {
    Node x, y, z, w;
    split(root, dfn[u], x, y);
    split(x, dfn[begin[u]] - 1, z, w);
    cnt++;
    rt[cnt] = w, len[cnt] = dfn[u] - dfn[begin[u]] + 1; // rt 存放分出来的每一段，len 存放每一段的长度。
    root = z, rsub[cnt] = y; // rsub 存放右子树（因为一直分的都是左子树）
}
Node x, y, z, w;
split(root, dfn[u], x, y);
split(x, dfn[v] - 1, z, w);
cnt++;
root = z, rt[cnt] = w, len[cnt] = dfn[u] - dfn[v] + 1, rsub[cnt] = y; // 最后 u 还要跳一下到 v
for (int i = cnt; i >= 1; i--) rt[0] = merge(rt[0], rt[i]); // 从上往下合起来
rt[0]->update({ 1, 0 }); // 打个翻转标记
for (int i = cnt; i >= 1; i--) {
    Node x, y;
    split(rt[0], len[i], x, y); // 挨个分出去
    rt[i] = x, rt[0] = y;
}
for (int i = cnt; i >= 1; i--) root = merge(root, merge(rt[i], rsub[i])); // 再全部合起来。
```
对此感到不够形象的可以手画一下。
## 四、Code
```cpp
#include <cstdio>
#include <algorithm>
#include <random>
typedef long long ll;
const int N = 50005, INF = 1000000005;
std::mt19937 rnd(731126);
struct TagType {
    int rev, add;
    TagType& operator+=(const TagType& rhs) {
        rev ^= rhs.rev, add += rhs.add;
        return *this;
    }
};
const TagType EmptyTag = { 0, 0 };
struct NodeBase {
    NodeBase* ch[2];
    int siz, priority;
    ll val, mx, mn, sum;
    TagType tag;
    NodeBase(int _val) {
        ch[0] = ch[1] = nullptr;
        siz = 1, priority = rnd();
        sum = mx = mn = val = _val;
        tag = EmptyTag;
    }
    void maintain() {
        siz = 1, sum = mx = mn = val;
        if (ch[0] != nullptr) {
            sum += ch[0]->sum;
            mx = std::max(mx, ch[0]->mx);
            mn = std::min(mn, ch[0]->mn);
            siz += ch[0]->siz;
        }
        if (ch[1] != nullptr) {
            sum += ch[1]->sum;
            mx = std::max(mx, ch[1]->mx);
            mn = std::min(mn, ch[1]->mn);
            siz += ch[1]->siz;
        }
    }
    void update(TagType t) {
        if (t.rev)
            std::swap(ch[0], ch[1]);
        val += t.add, mx += t.add, mn += t.add;
        sum += (ll)siz * t.add;
        tag += t;
    }
    void pushdown() {
        if (ch[0] != nullptr)
            ch[0]->update(tag);
        if (ch[1] != nullptr)
            ch[1]->update(tag);
        tag = EmptyTag;
    }
};
typedef NodeBase* Node;
Node root = nullptr;
void split(Node u, int k, Node& x, Node& y) {
    if (u == nullptr) {
        x = y = nullptr;
        return;
    }
    u->pushdown();
    int left = (u->ch[0] == nullptr ? 0 : u->ch[0]->siz);
    if (k <= left)
        y = u, split(u->ch[0], k, x, y->ch[0]);
    else
        x = u, split(u->ch[1], k - left - 1, x->ch[1], y);
    u->maintain();
}
Node merge(Node x, Node y) {  // x all less than y;
    if (x == nullptr)
        return y;
    if (y == nullptr)
        return x;
    x->pushdown(), y->pushdown();
    if (x->priority <= y->priority) {
        x->ch[1] = merge(x->ch[1], y);
        x->maintain();
        return x;
    } else {
        y->ch[0] = merge(x, y->ch[0]);
        y->maintain();
        return y;
    }
}
void push(int x) {
    Node p = new NodeBase(x);
    if (root == nullptr)
        root = p;
    else
        root = merge(root, p);
}
ll sum, mx, mn;
void query(int l, int r) {
    Node x, y, z, w;
    split(root, r, x, y);
    split(x, l - 1, z, w);
    sum += w->sum, mx = std::max(mx, w->mx), mn = std::min(mn, w->mn);
    root = merge(merge(z, w), y);
}
void add(int l, int r, int _add) {
    Node x, y, z, w;
    split(root, r, x, y);
    split(x, l - 1, z, w);
    w->update({ 0, _add });
    root = merge(merge(z, w), y);
}
// FHQ;
int n, m, TreeRoot;
struct Edge {
    int to, nxt;
};
Edge e[N << 1];
int head[N], ecnt = 1;
void add_edge(int u, int v, bool direct = 0) {
    e[++ecnt] = { v, head[u] };
    head[u] = ecnt;
    if (!direct)
        add_edge(v, u, 1);
}
int heavy[N];
int dep[N], fa[N], begin[N], siz[N];
void dfs(int u, int _fa) {
    siz[u] = 1;
    for (int i = head[u]; i; i = e[i].nxt) {
        int v = e[i].to;
        if (v == _fa)
            continue;
        dep[v] = dep[u] + 1;
        fa[v] = u;
        dfs(v, u);
        siz[u] += siz[v];
        if (siz[heavy[u]] < siz[v])
            heavy[u] = v;
    }
}
int dfn[N], pfnt = 0;
void TwiceDfs(int u, int _fa) {
    dfn[u] = ++pfnt;
    if (heavy[u])
        begin[heavy[u]] = begin[u], TwiceDfs(heavy[u], u);
    for (int i = head[u]; i; i = e[i].nxt) {
        int v = e[i].to;
        if (v == _fa || v == heavy[u])
            continue;
        begin[v] = v;
        TwiceDfs(v, u);
    }
}
char op[10];
void QueryLime(int u, int v) {
    sum = 0, mx = -INF, mn = INF;
    for (; begin[u] != begin[v]; u = fa[begin[u]]) {
        if (dep[begin[u]] < dep[begin[v]])
            std::swap(u, v);
        query(dfn[begin[u]], dfn[u]);
    }
    if (dep[u] > dep[v])
        std::swap(u, v);
    query(dfn[u], dfn[v]);
}
Node rt[30], rsub[30];
int len[30];
int main() {
    // qwq
    scanf("%d%d%d", &n, &m, &TreeRoot);
    for (int i = 2, u, v; i <= n; i++) scanf("%d%d", &u, &v), add_edge(u, v);
    dfs(TreeRoot, 0), begin[TreeRoot] = TreeRoot, TwiceDfs(TreeRoot, 0);
    for (int i = 1; i <= n; i++) push(0);
    // input
    for (int rep = 1, u, v, w; rep <= m; rep++) {
        scanf(" %s%d%d", op, &u, &v);
        if (op[2] == 'c') {
            scanf("%d", &w);
            if (dep[u] < dep[v])
                std::swap(u, v);
            for (; begin[u] != begin[v]; u = fa[begin[u]]) add(dfn[begin[u]], dfn[u], w);
            add(dfn[v], dfn[u], w);
        } else if (op[2] == 'v') {
            int cnt = 0;
            if (dep[u] < dep[v])
                std::swap(u, v);
            for (; begin[u] != begin[v]; u = fa[begin[u]]) {
                Node x, y, z, w;
                split(root, dfn[u], x, y);
                split(x, dfn[begin[u]] - 1, z, w);
                cnt++;
                rt[cnt] = w, len[cnt] = dfn[u] - dfn[begin[u]] + 1;
                root = z, rsub[cnt] = y;
            }
            Node x, y, z, w;
            split(root, dfn[u], x, y);
            split(x, dfn[v] - 1, z, w);
            cnt++;
            root = z, rt[cnt] = w, len[cnt] = dfn[u] - dfn[v] + 1, rsub[cnt] = y;

            for (int i = cnt; i >= 1; i--) rt[0] = merge(rt[0], rt[i]);
            rt[0]->update({ 1, 0 });
            for (int i = cnt; i >= 1; i--) {
                Node x, y;
                split(rt[0], len[i], x, y);
                rt[i] = x, rt[0] = y;
            }
            for (int i = cnt; i >= 1; i--) root = merge(root, merge(rt[i], rsub[i]));
        } else {
            QueryLime(u, v);
            printf("%lld\n", op[2] == 'm' ? sum : (op[2] == 'j' ? mx : mn));
        }
    }
    return 0;
}
```
丑陋的代码啊。
