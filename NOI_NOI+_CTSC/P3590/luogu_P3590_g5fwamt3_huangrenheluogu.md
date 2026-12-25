根本没有观察力，想不到题解区的神秘 $\mathcal{O}(n)$ 做法，于是拼暴力。

首先进行一个转化，记 $c_{B,i}$ 表示 $1\sim i$ `Ｂ` 的数量，其余同理。对于一个点，搞出一个三元组 $(c_{B,i}-c_{C,i},c_{B,i}-c_{S,i},c_{C,i}-c_{S,i})$。然后 $[l,r]$ 合法等价于 $l-1$ 和 $r$ 的三元组有 $1$ 个相等。不妨第 $i$ 个位置的值是 $(a_i,b_i,c_i)$。

考虑分治处理，把 $a$ 排序，然后在组内把 $b$ 排序。左边的 $b$ 和尝试右边 $\lt b$ 的地方匹配；右边同理。匹配相当于是维护前面这些地方编号的左右端点，以及次端点。处理 $a$ 的时候注意不一定是完全偏序的，可能存在一段相等的情况，因此需要分两部分处理。复杂度 $\mathcal{O}(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define mid (l + r >> 1)
using namespace std;
const int N = 1e6 + 5, inf = 0x3f3f3f3f;
int cnt[N][3], n, ans;
char s[N];
int mna;
struct node{
    int a, b, c, id;
    inline void print(){
        printf("%d %d %d %d\n", id, a, b, c);
    }
}a[N], b[N];
inline void chkmax(int &x, int y){
    if(x < y) x = y;
}
inline void chkmin(int &x, int y){
    if(x > y) x = y;
}
inline bool chkin(int l, int r, int x){
    return l <= x && x <= r;
}
struct info{
    int l, r, ll, rr, cl, cr;
    inline void init(){
        l = ll = inf, r = rr = -inf;
        cl = cr = inf;
    }
    inline void ins(int x, int c){
        if(x < l){
            if(c != cl) ll = l;
            cl = c, l = x;
        }
        else if(x < ll && c != cl){
            ll = x;
        }
        if(x > r){
            if(c != cr) rr = r;
            cr = c, r = x;
        }
        else if(x > rr && c != cr){
            rr = x;
        }
    }
    inline void query(int x, int c){
        if(c ^ cl) chkmax(ans, x - l);
        else chkmax(ans, x - ll);
        if(c ^ cr) chkmax(ans, r - x);
        else chkmax(ans, rr - x);
        // if(ans == 4){
        //     printf("%d %d %d %d %d %d %d %d\n", l, ll, cl, r, rr, cr, x, c);
        //     exit(0);
        // }
    }
}L, R;
inline void calc(int l, int r, int Ll, int Lr, int Rl, int Rr){
    int i = l, j = mid + 1;
    L.init(), R.init();
    int ki, kj, mn, mni, mnj;
    while(i <= mid || j <= r){
        mni = (i <= mid) ? a[i].b : inf;
        mnj = (j <= r) ? a[j].b : inf;
        mn = min(mni, mnj);
        for(ki = i - 1; ki < mid && a[ki + 1].b == mn; ki++) ;
        for(kj = j - 1; kj < r && a[kj + 1].b == mn; kj++) ;
        for(int k = i; k <= ki; k++){
            if(!chkin(Ll, Lr, a[k].a)) continue ;
            R.query(a[k].id, a[k].c);
        }
        for(int k = j; k <= kj; k++){
            if(!chkin(Rl, Rr, a[k].a)) continue ;
            L.query(a[k].id, a[k].c);
        }
        for(int k = i; k <= ki; k++){
            if(!chkin(Ll, Lr, a[k].a)) continue ;
            L.ins(a[k].id, a[k].c);
        }
        for(int k = j; k <= kj; k++){
            if(!chkin(Rl, Rr, a[k].a)) continue ;
            R.ins(a[k].id, a[k].c);
        }
        i = ki + 1, j = kj + 1;
    }
}
inline void solve(int l, int r){
    if(l == r) return ;
    solve(l, mid), solve(mid + 1, r);
    mna = inf;
    for(int i = mid + 1; i <= r; i++){
        chkmin(mna, a[i].a);
    }
    calc(l, r, -inf, mna - 1, mna, inf);
    calc(l, r, -inf, mna, mna + 1, inf);
    int i = l, j = mid + 1, k = l;
    while(k <= r){
        if(i <= mid && (j > r || a[i].b <= a[j].b)){
            b[k++] = a[i++];
        }
        else{
            b[k++] = a[j++];
        }
    }
    for(int i = l; i <= r; i++){
        a[i] = b[i];
    }
}
inline void debug(){
    a[1] = {0, 1, 1, 99998};
    a[0] = {1, 1, 0, 1};
    solve(0, 1);
    printf("%d\n", ans);
    exit(0);
}
int main(){
    // freopen("fragment.in", "r", stdin);
    // freopen("fragment.out", "w", stdout);
    scanf("%d%s", &n, s + 1);
    for(int i = 1, j; i <= n; i = j){
        for(j = i; j <= n && s[j] == s[i]; j++);
        chkmax(ans, j - i);
    }
    for(int i = 1; i <= n; i++){
        cnt[i][0] = cnt[i - 1][0];
        cnt[i][1] = cnt[i - 1][1];
        cnt[i][2] = cnt[i - 1][2];
        if(s[i] == 'B') cnt[i][0]++;
        if(s[i] == 'C') cnt[i][1]++;
        if(s[i] == 'S') cnt[i][2]++;
        a[i] = {cnt[i][0] - cnt[i][1], cnt[i][0] - cnt[i][2], cnt[i][1] - cnt[i][2], i};
    }
    // for(int i = 0; i <= n; i++){
    //     a[i].print();
    // }
    sort(a, a + n + 1, [&](node x, node y){
        if(x.a ^ y.a) return x.a < y.a;
        if(x.b ^ y.b) return x.b < y.b;
        if(x.c ^ y.c) return x.c < y.c;
        return x.id < y.id;
    });
    solve(0, n);
    printf("%d\n", ans);
    return 0;
}
```
