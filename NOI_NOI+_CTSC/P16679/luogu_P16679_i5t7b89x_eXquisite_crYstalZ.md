对于操作 1 先把颜色段均摊的板子敲上去。

操作 2 要求合并两个颜色，直接将两个颜色对应的并查集合并即可，而颜色 $x$ 需要在合并之后重新开一个新的并查集节点。

操作 3 直接交换两个集合对应的颜色。

操作 4，在做上面的操作的时候同时维护每种颜色的票数，操作 5，将维护的票数存进 `std::set` 即可。

时间复杂度 $O((m+q)\log (m+q))$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <set>

using namespace std;

const int M = 100010, Q = 100010;

int n, m, q;
int fa[M + Q], col[M + Q];
int root[M], tot;
int find(int x){
    if(fa[x] == x) return x;
    return fa[x] = find(fa[x]);
}
int newdsu(int x){
    int u = ++tot;
    fa[u] = u;
    col[u] = x;
    root[x] = u;
    return u;
}

struct Work{
    int cnt, id;
    bool operator< (const Work &b) const {
        if(cnt != b.cnt) return cnt > b.cnt;
        return id < b.id;
    }
};
set<Work> s;
int cnt[M];

void add(int x, int v){
    if(x && cnt[x]) s.erase((Work){cnt[x], x});
    cnt[x] += v;
    if(x && cnt[x]) s.insert((Work){cnt[x], x});
}

struct Node{
    int l, r;
    int id;
    bool operator< (const Node &B) const {
        return l < B.l;
    }
};
set<Node> ODT;
typedef set<Node>::iterator It;
It split(int x){
    It it = --ODT.upper_bound((Node){x, 0, 0});
    if(it->l == x) return it;
    Node nl = {it->l, x - 1, it->id};
    Node nr = {x, it->r, it->id};
    ODT.erase(it);
    ODT.insert(nl);
    return ODT.insert(nr).first;
}
void cover(int l, int r, int x){
    It itr = split(r + 1);
    It itl = split(l);
    for(It it = itl; it != itr; it++)
        add(col[find(it->id)], -(it->r - it->l + 1));
    ODT.erase(itl, itr);
    add(x, r - l + 1);
    ODT.insert((Node){l, r, root[x]});
}

int main(){
    scanf("%d%d%d", &n, &m, &q);
    for(int i = 1; i <= m; i++)
        newdsu(i);
    ODT.insert({1, n, 0});
    cnt[0] = n;
    while(q--){
        int op;
        scanf("%d", &op);
        if(op == 1){
            int l, r, x;
            scanf("%d%d%d", &l, &r, &x);
            cover(l, r, x);
        }else if(op == 2){
            int x, w;
            scanf("%d%d", &x, &w);
            int t = cnt[x];
            add(x, -t);
            add(w, t);
            fa[root[x]] = root[w];
            newdsu(x);
        }else if(op == 3){
            int x, y;
            scanf("%d%d", &x, &y);
            int a = cnt[x], b = cnt[y];
            add(x, b - a);
            add(y, a - b);
            swap(col[root[x]], col[root[y]]);
            swap(root[x], root[y]);
        }else if(op == 4){
            int w;
            scanf("%d", &w);
            printf("%d\n", cnt[w]);
        }else
            printf("%d\n", s.empty() ? 0 : s.begin()->id);
    }
    return 0;
}
```
