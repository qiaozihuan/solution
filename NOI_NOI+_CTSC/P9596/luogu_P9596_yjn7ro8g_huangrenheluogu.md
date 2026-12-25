这种题能在模拟赛中被出 $2$ 遍？

考虑一次扫描，就是把一个数前面一个恰好比其大的数弄到它后面。记 $c_i$ 为 $i$ 前面比它大的数，答案就是 $\max c_i$。

如果没有相同的数字，就可以看全局有几个比 $a_i$ 大的。于是可以维护一个二元组 $(a_i,i)$，就变成维护一个位置的贡献是全局有多少个值比他大。这个可以用线段树简单维护。

复杂度是 $\mathcal{O}(n\log n)$。

因为第一次遇到这个题的时候题目名字是 sequence，所以没有删掉 freopen。

```cpp
#include<bits/stdc++.h>
#define pii pair<int, int>
#define fir first
#define sec second
#define mid (l + r >> 1)
#define ls (p << 1)
#define rs (p << 1 | 1)
using namespace std;
const int N = 5e5 + 5, inf = 0x3f3f3f3f;
bool f1;
int n, q, tot, tag[N << 3], maxn[N << 3], x;
pii aa[N << 1], opt[N], a[N];
bool f2;
inline void addtag(int p, int v){
    tag[p] += v, maxn[p] += v;
}
inline void modify(int p, int l, int r, int x, int y, int v){
    if(x <= l && r <= y){
        addtag(p, v);
        return ;
    }
    if(mid >= x) modify(ls, l, mid, x, y, v);
    if(mid < y) modify(rs, mid + 1, r, x, y, v);
    maxn[p] = max(maxn[ls], maxn[rs]) + tag[p];
}
inline void build(int p, int l, int r){
    maxn[p] = -inf;
    if(l == r){
        return ;
    }
    build(ls, l, mid);
    build(rs, mid + 1, r);
}
inline void upd(int p, int l, int r, int x, int v){
    if(l == r){
        maxn[p] = v + tag[p];
        return ;
    }
    if(mid >= x) upd(ls, l, mid, x, v);
    else upd(rs, mid + 1, r, x, v);
    maxn[p] = max(maxn[ls], maxn[rs]) + tag[p];
}
inline void gettim(){
    cerr << clock() * 1000 / CLOCKS_PER_SEC << "ms\n";
}
inline void read(int &x){
    x = 0;
    char c = getchar();
    while(c < '0' || c > '9') c = getchar();
    while('0' <= c && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
}
int main(){
    // printf("%.2lfMB\n", (&f2 - &f1) / 1024.0 / 1024.0);
    // freopen("sequence.in", "r", stdin);
    // freopen("sequence.out", "w", stdout);
    read(n), read(q);
    for(int i = 1; i <= n; i++){
        read(a[i].fir);
        a[i].sec = i;
        aa[++tot] = a[i];
    }
    for(int i = 1; i <= q; i++){
        read(opt[i].sec), read(opt[i].fir);
        opt[i].sec++;
        aa[++tot] = opt[i];
    }
    sort(aa + 1, aa + tot + 1);
    tot = unique(aa + 1, aa + tot + 1) - aa - 1;
    for(int i = 1; i <= n; i++) a[i].fir = lower_bound(aa + 1, aa + tot + 1, a[i]) - aa;
    for(int i = 1; i <= q; i++) opt[i].fir = lower_bound(aa + 1, aa + tot + 1, opt[i]) - aa;
    build(1, 1, tot);
    for(int i = 1; i <= n; i++){
        upd(1, 1, tot, a[i].fir, i);
        modify(1, 1, tot, a[i].fir, tot, -1);
    }
    for(int i = 1; i <= q; i++){
        x = opt[i].sec;
        if(a[x] == opt[i]){
            printf("%d\n", maxn[1]);
            continue ;
        }
        if(a[x].fir < opt[i].fir) modify(1, 1, tot, a[x].fir, opt[i].fir - 1, 1);
        if(a[x].fir > opt[i].fir) modify(1, 1, tot, opt[i].fir, a[x].fir - 1, -1);
        upd(1, 1, tot, a[x].fir, -inf);
        // modify(1, 1, tot, a[x].fir, tot, 1);
        a[x] = opt[i];
        // modify(1, 1, tot, a[x].fir, tot, -1);
        upd(1, 1, tot, a[x].fir, x);
        printf("%d\n", maxn[1]);
    }
    // gettim();
    return 0;
}
```
