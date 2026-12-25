二分答案，设当前答案为 $mid$。

每只兔子就要跳 $mid$ 步，就需要 $\max(0, mid - p_i)$ 的胡萝卜能量，分到消耗完自己能量后的每一步，对胡萝卜能量的要求是：

- 第 $1$ 步，从 $x_i + p_i$ 跳，在 $[x_i, x_i + p_i]$ 需要吃一单位胡萝卜能量。
- 第 $2$ 步，从 $x_i + p_i + 1$ 跳，在 $[x_i, x_i + p_i + 1]$ 需要吃一单位胡萝卜能量。
- ……
- 最后一步，从 $x_i + mid - 1$ 跳，在 $[x_i, x_i + mid - 1]$ 需要吃一单位胡萝卜能量。

从而形成了左端点为 $x_i$，右端点为 $[x_i + p_i, x_i + mid - 1]$ 的需求区间，要求每个区间恰好对应一单位胡萝卜能量，且每单位胡萝卜能量只能使用一次。这就是其它题解说的二分图的完美匹配。

贪心地，按位置顺序遍历每根胡萝卜 $i$，将覆盖了 $y_i$ 的需求区间找出来，删掉右端点前 $t_i$ 小的区间（相当于这根胡萝卜拿来给这些需求区间使用）。如果某一时刻，存在需求区间的右端点在当前胡萝卜 $i$ 的左边，或到了最后还剩下需求区间，这些区间就无法被满足，判定当前答案 $mid$ 不合法。

具体实现上，用双指针 $i, j$ 找对应胡萝卜与区间，我们以右端点代替区间，并把右端点区间 $[x_j + p_j, x_j + mid - 1]$ 加入线段树里；线段树上二分，判断还在的需求区间的最小右端点 $t$ 是否小于 $i$ 以判断答案是否合法；全局删掉前 $t_i$ 小的区间；在循环结束后，判断 $j$ 指针是否到了末尾，以判断是否还有区间剩余。

时间复杂度 $\mathcal{O}(n \log ^ 2 n)$。

注意：删区间的实现过程不需要打懒标记，直接把要删的线段树节点的儿子指针赋值成 $0$，以删掉子树，否则 `Pushdown` 过程太繁杂容易错也会超时。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
template<typename T> inline void read(T &x){
    T s = 0; int st = 1; char c = getchar();
    while(c < '0' || c > '9') (c == '-') && (st = -1), c = getchar();
    while(c >= '0' && c <= '9') s = (s << 3) + (s << 1) + (c ^ 48), c = getchar();
    x = s * st;
}
template<typename T, typename ...Args> inline void read(T &x, Args &...args){
    read(x), read(args...);
}
template<typename T> inline void write(T x){
    if(x < 0) putchar('-'), x = -x;
    if(x > 9) write(x / 10);
    putchar(x % 10 + 48);
}
#define LL long long 
#define PII pair<int, int> 
// #define int long long 
const int N = 1e5 + 5;
const LL V = 1e15;
struct node{
    int x, p;
    bool operator<(const node &i){
        return x < i.x;
    }
}a[N], b[N];
int n, m, cntd, root;
struct SEG{
    int ls, rs;
    LL sum, lz1;
    SEG(int i = 0, int j = 0, LL k = 0, LL ii = 0): ls(i), rs(j), sum(k), lz1(ii){}
}tree[N * 100];
#define lson (tree[rt].ls)
#define rson (tree[rt].rs)
inline void Pushup(int rt){
    tree[rt].sum = tree[lson].sum + tree[rson].sum;
}
inline void Pushdown(int rt, LL ln, LL rn){
    if(tree[rt].lz1){
        if(lson == 0) tree[lson = ++cntd] = SEG();
        if(rson == 0) tree[rson = ++cntd] = SEG();
        tree[lson].sum += tree[rt].lz1 * ln;
        tree[rson].sum += tree[rt].lz1 * rn;
        tree[lson].lz1 += tree[rt].lz1;
        tree[rson].lz1 += tree[rt].lz1;
        tree[rt].lz1 = 0;
    }
}
void Update(LL L, LL R, int &rt, LL l, LL r){
    if(rt == 0) tree[rt = ++cntd] = SEG();
    if(L <= l && r <= R){
        tree[rt].sum += (r - l + 1);
        ++tree[rt].lz1;
        return;
    }
    LL mid = l + r >> 1;
    Pushdown(rt, mid - l + 1, r - mid);
    if(L <= mid) Update(L, R, lson, l, mid);
    if(mid < R) Update(L, R, rson, mid + 1, r);
    Pushup(rt);
}
LL Query(int rt, LL l, LL r){
    while(l != r){
        if(rt == 0 || tree[rt].sum == 0) return -1;
        LL mid = l + r >> 1;
        Pushdown(rt, mid - l + 1, r - mid);
        if(tree[lson].sum > 0) rt = lson, r = mid;
        else rt = rson, l = mid + 1;
    }
    return l;
}
void Del(int L, int &rt, LL l, LL r){
    if(rt == 0 || L == 0 || tree[rt].sum == 0) return;
    if(tree[rt].sum <= L){
        rt = 0;
        return;
    }
    if(l == r){
        tree[rt].sum -= L;
        return;
    }
    LL mid = l + r >> 1;
    Pushdown(rt, mid - l + 1, r - mid);
    if(tree[lson].sum > L) Del(L, lson, l, mid);
    else{
        Del(L - tree[lson].sum, rson, mid + 1, r);
        lson = 0;
    }
    Pushup(rt);
}
inline bool check(LL mid){
    cntd = root = 0;
    int j = 1;
    for(int i = 1; i <= m; ++i){
        while(j <= n && a[j].x <= b[i].x){
            if(a[j].p < mid){
                Update(a[j].x + a[j].p, a[j].x + mid - 1, root, 0, V);
            }
            ++j;
        }
        LL t = Query(root, 0, V);
        if(t != -1 && t < b[i].x) return false;
        Del(b[i].p, root, 0, V);
    }
    
    for(; j <= n; ++j){
        if(a[j].p < mid) return false;
    }
    return root == 0 || tree[root].sum == 0;
}
int main(){
    LL l = 0, r = 0, mid, ans = 0;
    read(n, m);
    for(int i = 1, p; i <= n; ++i){
        read(a[i].x, a[i].p);
        r = max(r, (LL)a[i].p);
    }
    for(int i = 1; i <= m; ++i){
        read(b[i].x, b[i].p);
        r += b[i].p;
    }
    sort(a + 1, a + 1 + n);
    sort(b + 1, b + 1 + m);
    while(l <= r){
        mid = l + r >> 1;
        if(check(mid)){
            ans = mid;
            l = mid + 1;
        }
        else r = mid - 1;
    }
    write(ans);
    return 0;
}
```
::::
