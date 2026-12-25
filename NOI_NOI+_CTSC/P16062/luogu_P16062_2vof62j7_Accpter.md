给一个不用珂朵莉树的做法。

考虑直接使用线段树，每个节点存储以下几个值。为了方便编码，我定义了一个常量`NO`，值为 $2\times 10^9$。

1. 区间内当前占用的程序：`NO`表示区间内有存在未被占用的位置，或两个位置占用的程序不同。这个在代码里用`now`表示。这个值为`0`表示所有位置都没有没占用，`-NO`表示所有位置都已经被删除。
2. 区间上一次占用的程序：`NO`表示区间内有没有上一次占用的位置，或两个上一次占用的程序不同。这个在代码里用`lst`表示。这个值为`0`表示所有位置都没有上一个占用的程序。
3. 值：表示当这个区间被占用时，这个区间上的值，这个只在叶子结点有用，非叶子结点没用。这个在代码里用`val`表示。
4. 懒标记：有三种懒标记，一种表示修改区间内当前占用的程序，一种表示修改区间上一次占用的程序，一种表示修改区间上的值。懒标记为`NO`表示没有懒标记

接下来考虑如何修改，我先是定义了一个函数`void update(int u, int l, int r, int op, int x)//1:now,2:lst,3:val`，表示修改 $l\sim r$ 区间所有位置上的数据，其中`op`表示修改的类型，`x`表示修改的值。

这个比较好处理，像普通线段树一样`pushup`和`pushdown`即可。

我们发现：题目中操作 0 需要依次从 $l$ 到 $r$ 查询最远能填到哪个。因此我们需要定义一个`getr`函数，表示查询最远能填到哪个位置。具体实现就是递归两边去查找最远能到哪里，在左子树停了就返回左边的答案，否则返回右边的答案。

对于操作 1 和 2 需要写一个查询函数，表示查询区间内当前占用的程序或上一次占用的程序，像普通线段树一样写就行。

操作 3 就写个函数查询一个位置上的值即可。

因为 $m\le 10^9$，所以需要使用动态开点线段树。代码实现有很多细节，需要注意。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define ls tr[u].lc
#define rs tr[u].rc
#define NO (int)(2e9)
using namespace std;
typedef long long ll;

const int N = 2e7 + 10;
int n, m, k, tot, root;
struct node{
    int l, r, lc, rc;
    int lst, now, val;
    int lzlst, lznow, lzval;
    inline void clslz(){
        lzlst = lznow = lzval = NO;
    }
}tr[N];
inline void pushup(int u){
    if (tr[u].l == tr[u].r)return;
    if (tr[ls].lst == NO || tr[rs].lst == NO)tr[u].lst = NO;
    else if (tr[ls].lst == tr[rs].lst)tr[u].lst = tr[ls].lst;
    else tr[u].lst = NO;
    if (tr[ls].now == NO || tr[rs].now == NO)tr[u].now = NO;
    else if (tr[ls].now == tr[rs].now)tr[u].now = tr[ls].now;
    else tr[u].now = NO;
    tr[u].val=tr[ls].val;
}
inline void newnode(int &u, int l, int r){
    u = ++tot;
    tr[u] = {l, r, 0, 0, 0, 0, 0, NO, NO, NO};
    tr[u].clslz();
}
inline void newlr(int u){
    if (tr[u].l == tr[u].r)return;
    int mid = (tr[u].l + tr[u].r) >> 1;
    if (!ls)newnode(ls, tr[u].l, mid);
    if (!rs)newnode(rs, mid + 1, tr[u].r);
}
inline void tolst(int u, int k){
    tr[u].lst = k;
    tr[u].lzlst = k;
}
inline void tonow(int u, int k){
    tr[u].now = k;
    tr[u].lznow = k;
}
inline void toval(int u, int k){
    tr[u].val = k;
    tr[u].lzval = k;
}
inline void pushdown(int u){
    if (tr[u].l == tr[u].r){
        tr[u].clslz();
        return;
    }
    newlr(u);
    if (NO != tr[u].lzlst){
        int k = tr[u].lzlst;
        tolst(ls, k);
        tolst(rs, k);
    }
    if (NO != tr[u].lzval){
        int k = tr[u].lzval;
        toval(ls, k);
        toval(rs, k);
    }
    if (NO != tr[u].lznow){
        int k = tr[u].lznow;
        tonow(ls, k);
        tonow(rs, k);
    }
    tr[u].clslz();
}
int query(int u, int l, int r, int op){//1:lst,2:now
    if (l <= tr[u].l && tr[u].r <= r){
        int k = 0;
        if (op == 1)k = tr[u].lst;
        if (op == 2)k = tr[u].now;
        if (k == 0)return NO;
        return k;
    }
    pushdown(u);
    int lans = 0, rans = 0;
    if (l <= tr[ls].r)lans = query(ls, l, r, op);
    if (r >= tr[rs].l)rans = query(rs, l, r, op);
    if (l > tr[ls].r)return rans;
    if (r < tr[rs].l)return lans;
    if (lans == NO || rans == NO)return NO;
    else if (lans == rans)return lans;
    return NO;
}
int queryno(int u, int l, int r){//1:lst,2:now
    if (l <= tr[u].l && tr[u].r <= r){
        int k = tr[u].now;
        if (k != -NO)return NO;
        return k;
    }
    pushdown(u);
    int lans = -NO, rans = -NO;
    if (l <= tr[ls].r)lans = queryno(ls, l, r);
    if (r >= tr[rs].l)rans = queryno(rs, l, r);
    if (lans == NO || rans == NO)return NO;
    return -NO;
}
int getr(int u, int l, int r, int id){
    pushdown(u);
    if (l <= tr[u].l && tr[u].r <= r){
        if (tr[u].now == -NO || tr[u].now == 0 || tr[u].now == id)
            return tr[u].r;
        if (tr[u].l == tr[u].r)return NO;
        int lans = getr(ls, l, r, id);
        if (lans == NO)return NO;
        if (lans < tr[ls].r)return lans;
        int rans = getr(rs, l, r, id);
        if (NO != rans)return rans;
        return lans;
    }
    int lans = 0, rans = 0;
    if (l <= tr[ls].r)lans = getr(ls, l, r, id);
    if (l <= tr[ls].r && lans < tr[ls].r)return lans;
    if (l <= tr[ls].r && lans == NO)return lans;
    if (r >= tr[rs].l)rans = getr(rs, l, r, id);
    if (l <= tr[ls].r){
        if (r >= tr[rs].l){
            if (rans == NO)return lans;
            return rans;
        }
        return lans;
    }
    return rans;
}
void queryans(int u, int x){
    if (tr[u].l == tr[u].r){
        if (tr[u].now && tr[u].now != -NO)printf("%d %d\n", tr[u].now,tr[u].val);
        else printf("0 0\n");
        return;
    }
    pushdown(u);
    if (x <= tr[ls].r)queryans(ls, x);
    else queryans(rs, x);
}
void update(int u, int l, int r, int op, int x){//1:now,2:lst,3:val
    if (l <= tr[u].l && tr[u].r <= r){
        if (op == 1)tonow(u, x);
        if (op == 2)tolst(u, x);
        if (op == 3)toval(u, x);
        return;
    }
    pushdown(u);
    if (l <= tr[ls].r)update(ls,l,r,op,x);
    if (r >= tr[rs].l)update(rs,l,r,op,x);
    pushup(u);
}
void run(){
    while (k--){
        int op, id, l, r, x;
        cin >> op;
        if (op != 3) cin >> id >> l >> r;
        if (!op){
            cin >> x;
            int rans = getr(root, l, r, id);
            if (rans != NO)printf("%d\n", rans);
            else printf("-1\n");
            if (NO != rans){
                update(root, l, rans, 1, id);
                update(root, l, rans, 3, x);
            }
        }
        if (op == 1){
            int qans = query(root, l, r, 2);
            if (qans == id){
                printf("OK\n");
                update(root, l, r, 1, -NO);
                update(root, l, r, 2, id);
            }
            else printf("FAIL\n");
        }
        if (op == 2){
            int nowans = queryno(root, l, r);
            int lstans = query(root, l, r, 1);
            if (nowans == -NO && lstans == id){
                printf("OK\n");
                update(root, l, r, 1, id);
            }
            else printf("FAIL\n");
        }
        if (op == 3){
            cin >> x;
            queryans(root, x);
        }
    }
}
int main(){
    cin >> n >> m >> k;
    newnode(root, 1, m);
    run();
    return 0;
}
```

:::
