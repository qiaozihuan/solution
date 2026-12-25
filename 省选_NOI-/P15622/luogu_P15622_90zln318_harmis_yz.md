## 分析

枚举众数为 $c$。记 $cnt_c(i)$ 为 $[1,i]$ 中 $c$ 的数量。那么区间 $[l,r]$ 合法，当且仅当对所有 $x\ne c$，$cnt_c(r)-cnt_c(l-1)>cnt_x(r)-cnt_x(l-1)$。

由此得到 $3$ 个数组 $a,b,c$。条件为 $r$ 完全偏序 $l-1$。

对每个 $r$ 找到最小的 $l$ 即可，用树套树。时间复杂度 $O(n\log^2 n)$。

## 代码

```cpp
#define ls(x) (tr[x].ch[0])
#define rs(x) (tr[x].ch[1])

bool f1;
const int N = 1e5 + 10, inf = 1e9 + 7;
int n, a[N];
int res;
int cnt[4][N];
struct node{ int a, b, c, id; } p[N];
int xx[5], len;
int len_;
int b[N];
int d[N];
struct Tr1{
    struct Tree{
        int ch[2];
        int mi;
    } tr[N * 22 * 22];
    int idx;

    il void up(int u){
        tr[u].mi = inf;
        if(ls(u)) tr[u].mi = min(tr[u].mi, tr[ls(u)].mi);
        if(rs(u)) tr[u].mi = min(tr[u].mi, tr[rs(u)].mi);
        return ;
    }
    il void M(int &u, int l, int r, int x, int y){
        if(!u){
            u = ++idx;
            ls(u) = rs(u) = 0;
            tr[u].mi = inf;
        }
        if(l == r){
            tr[u].mi = min(tr[u].mi, y);
            return ;
        }
        int mid = l + r >> 1;
        if(x <= mid) M(ls(u), l, mid, x, y);
        else M(rs(u), mid + 1, r, x, y);
        up(u);
        return ;
    }
    il int Q(int u, int l, int r, int L, int R){
        if(L > R) return inf;
        if(!u) return inf;
        if(L <= l && r <= R) return tr[u].mi;
        int mid = l + r >> 1;
        if(L <= mid && mid < R) return min(Q(ls(u), l, mid, L, R), Q(rs(u), mid + 1, r, L, R));
        if(L <= mid) return Q(ls(u), l, mid, L, R);
        return Q(rs(u), mid + 1, r, L, R);
    }
} T1;
struct Tr2{
    struct Tree{
        int ch[2];
        int root;
    } tr[N * 30];
    int root, idx;

    il void M(int &u, int l, int r, int x, int y, int val){
        if(!u){
            u = ++idx;
            ls(u) = rs(u) = tr[u].root = 0;
        }
        T1.M(tr[u].root, 1, len_, y, val);
        if(l == r) return ;
        int mid = l + r >> 1;
        if(x <= mid) M(ls(u), l, mid, x, y, val);
        else M(rs(u), mid + 1, r, x, y, val);
        return ;
    }
    il int Q(int u, int l, int r, int L, int R, int LL, int RR){
        if(L > R) return inf;
        if(!u) return inf;
        if(L <= l && r <= R) return T1.Q(tr[u].root, 1, len_, LL, RR);
        int mid = l + r >> 1;
        if(L <= mid && mid < R) return min(Q(ls(u), l, mid, L, R, LL, RR), Q(rs(u), mid + 1, r, L, R, LL, RR));
        if(L <= mid) return Q(ls(u), l, mid, L, R, LL, RR);
        return Q(rs(u), mid + 1, r, L, R, LL, RR);
    }
} T2;
bool f2;

il void solve(){
    // cout << (&f1 - &f2)/1024/1024;
    n = rd;
    U(i, 1, n) a[i] = rd;
    U(i, 1, n){
        U(j, 0, 3) cnt[j][i] = cnt[j][i - 1];
        ++ cnt[a[i]][i];
    }
    U(c, 0, 3){ 
        res = 0;
        U(i, 0, n){
            len = 0;
            U(x, 0, 3) if(x != c) xx[++ len] = cnt[c][i] - cnt[x][i];
            p[i] = {xx[1], xx[2], xx[3], i};
        }
        len = 0, len_ = 0;
        U(i, 0, n){
            b[++ len ] = p[i].b;
            d[++ len_] = p[i].c;
        }
        sort(b + 1, b + len + 1), len = unique(b + 1, b + len + 1) - (b + 1);
        sort(d + 1, d + len_ + 1), len_ = unique(d + 1, d + len_ + 1) - (d + 1);
        U(i, 0, n){
            p[i].b = lower_bound(b + 1, b + len + 1, p[i].b) - b;
            p[i].c = lower_bound(d + 1, d + len_ + 1, p[i].c) - d;
        }
        sort(p, p + n + 1, [](node x, node y){
            return x.a < y.a;
        });
        {
            T1.idx = 0;
            T2.root = T2.idx = 0;
        }
        for(re int i = 0; i <= n; ){
            int j = i;
            while(j + 1 <= n && p[j + 1].a == p[i].a) ++j;
            U(u, i, j){
                int v1 = p[u].b - 1, v2 = p[u].c - 1;
                res = max(res, p[u].id - T2.Q(T2.root, 1, len, 1, v1, 1, v2));
            }
            U(u, i, j){
                int v1 = p[u].b, v2 = p[u].c;
                T2.M(T2.root, 1, len, v1, v2, p[u].id);
            }
            i = j + 1;
        }
        cout << res << " ";
    }
    return;
}
```
