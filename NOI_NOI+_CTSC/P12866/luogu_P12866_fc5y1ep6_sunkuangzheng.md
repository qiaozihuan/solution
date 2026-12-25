最简单的一集。

先考虑单组询问怎么做，直接贪心似乎比较复杂，于是想到二分答案 $0 \le mid \le \min(x_i + y_i)$。对于每个袋子，我们先贪心地取 $v = \min(x_i,mid)$ 个红球，然后取 $y_i - v$ 个蓝球。如果 $v < mid \cdot n / 2$ 那么显然无解，否则依次去调整，不难发现只要 $\sum \min(y_i,mid) \ge mid \cdot n/2$ 就肯定有解。

也就是说，对于一个 $mid$ 判断条件可以简化为：

- $mid \le \min(x_i + y_i)$。
- $\sum \min(x_i,mid) \ge mid \cdot n/2$。
- $\sum \min(y_i,mid) \ge mid \cdot n/2$。

容易主席树判断做到 $\mathcal O(n \log n + q \log V \log n)$，可以获得 $77$ 分。

这个二分过程可以直接放在主席树上，于是复杂度可以做到 $\mathcal O((n+q) \log V)$。

细节好像挺多的，尤其注意二分的值域是 $[0,2 \cdot 10^9]$，如果主席树值域只开 $10^9$ 的话需要特判答案在 $(10^9,2\cdot 10^9]$ 的情况。

```cpp
/**
 *    author: sunkuangzheng
 *    created: 16.06.2025 14:26:32
**/
#include<bits/stdc++.h>
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#endif
using ll = long long;
const int N = 2e5+5;
using namespace std;
int T,n,q,a[2][N],b[N],st[20][N]; ll s[2][N];
struct tree{
    int rt[N]; int X; ll Y;
    struct nd{int v,l,r; ll s;}t[N*32]; int tot;
    int upd(int s,int l,int r,int x){
        int p = ++tot,mid = (l + r) / 2; t[p] = t[s],t[p].v ++,t[p].s += x;
        if(l == r) return p;
        x <= mid ? t[p].l = upd(t[p].l,l,mid,x) : t[p].r = upd(t[p].r,mid+1,r,x);
        return p;
    }
    // pair<int,ll> qry(int u,int v,int l,int r,int x){
    //     if(l == r) return {t[v].v - t[u].v,t[v].s - t[u].s};
    //     int mid = (l + r) / 2;
    //     if(x <= mid) return qry(t[u].l,t[v].l,l,mid,x);
    //     else{
    //         auto [a,y] = qry(t[u].r,t[v].r,mid+1,r,x);
    //         return {a + t[t[v].l].v - t[t[u].l].v,y + t[t[v].l].s - t[t[u].l].s};
    //     } 
    // }
    bool F(int x,ll y,int mid,int n){
        y += 1ll * mid * (n - x);
        return y >= 1ll * mid * n / 2; 
    }int sol(int u,int v,int l,int r,int &a,ll &b,int n){
        int mid = (l + (ll)r) / 2,x = t[v].v - t[u].v; ll y = t[v].s - t[u].s;
        if(l == r) return F(x+a,y+b,l,n) ? l : -1;
        a += t[t[v].l].v - t[t[u].l].v,
        b += t[t[v].l].s - t[t[u].l].s;
        if(F(a,b,mid,n)){
            int p = sol(t[u].r,t[v].r,mid+1,r,a,b,n);
            return p == -1 ? mid : p;
        }a -= t[t[v].l].v - t[t[u].l].v,
        b -= t[t[v].l].s - t[t[u].l].s;
        return sol(t[u].l,t[v].l,l,mid,a,b,n);
    }
    void build(int *a){
        for(int i = 1;i <= n;i ++) rt[i] = upd(rt[i-1],0,1e9,a[i]);
    }auto qry(int l,int r){return X = Y = 0,sol(rt[l-1],rt[r],0,1e9,X,Y,r-l+1);}
}t[2];
int rmq(int l,int r){
    int k = __lg(r - l + 1);
    return min(st[k][l],st[k][r-(1<<k)+1]);
}void init(int N,int q,vector<int> X,vector<int> Y){
    n = N;
    for(int i = 1;i <= n;i ++) a[0][i] = X[i-1],a[1][i] = Y[i-1];
    for(int j : {0,1}) for(int i = 1;i <= n;i ++) s[j][i] = s[j][i-1] + a[j][i];
    for(int j : {0,1}) t[j].build(a[j]);
    for(int i = 1;i <= n;i ++) st[0][i] = b[i] = a[0][i] + a[1][i];
    for(int j = 1;j <= __lg(n);j ++) for(int i = 1;i + (1 << j) - 1 <= n;i ++)
        st[j][i] = min(st[j-1][i],st[j-1][i+(1<<j-1)]);
}
int max_prize(int l, int r){
    l ++,r ++;
    int ans = min({t[0].qry(l,r),t[1].qry(l,r),rmq(l,r)});
    if(ans == 1e9){
        ll t = min(s[0][r] - s[0][l-1],s[1][r] - s[1][l-1]);
        t /= (r - l + 1) / 2;
        ans = min((int)t,rmq(l,r));
    }return ans;
}
// int main() {
//   int N, Q;
//   assert(scanf("%d %d", &N, &Q) == 2);

//   std::vector<int> X(N), Y(N);
//   for (int i = 0; i < N; i++) { assert(scanf("%d", &X[i]) == 1); }
//   for (int i = 0; i < N; i++) { assert(scanf("%d", &Y[i]) == 1); }

//   init(N, Q, X, Y);

//   for (int k = 0; k < Q; k++) {
//     int L, R;
//     assert(scanf("%d %d", &L, &R) == 2);
//     printf("%d\n", max_prize(L, R));
//     fflush(stdout);
//   }
// }
```
