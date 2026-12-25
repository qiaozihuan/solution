尝试去考察冒泡排序 $k$ 轮后的序列和原序列的关系，根据部分分提示~~和百度搜索结果~~可以发现：

> **观察**
>
> 设冒泡排序 $k$ 轮后的序列是 $a'$，则 $a'_i$ 是 $a_1 \sim a_{\min(n,i+k)}$ 中**未在 $a'_{1 \sim i-1}$ 中出现过的**最小值。

证明大概就是考虑 $k$ 轮后 $[1,i+k]$ 在前缀 $i$ 的交换范围内，而这个范围内所有值都可能被换过来。

于是首先计算出 $u = \min(l-1+k,n),v = \min(r+k,n)$，我们要求 $[1,v]$ 中除去 $[1,u]$ 中前 $l-1$ 小后的前 $len$ 小的和。

考虑先忽略 $k-1$ 的限制，二分出最小的 $mid$ 满足值域 $[1,mid]$ 中前缀 $[1,v]$ 恰好比 $[1,u]$ 多 $len$ 个数。如果此时 $[1,u]$ 中已经出现大于等于 $l$ 个元素，说明 $[1,v]$ 的前 $len$ 小完全包含 $[1,u]$ 的前 $l-1$ 小，直接作差即可。

以上所有步骤都可以通过主席树二分完成，复杂度 $\mathcal O(n \log n)$。

```cpp
/**
 *    author: sunkuangzheng
 *    created: 16.06.2025 16:21:56
**/
#include<bits/stdc++.h>
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#endif
using ll = long long;
const int N = 5e5+5;
using namespace std;
int T,n,a[N],rt[N],q,k,op,l,r,fn;
struct nd{int v,l,r; ll s;}t[N*32]; int tot;
int upd(int s,int l,int r,int x){
    int p = ++tot,mid = (l + r) / 2; t[p] = t[s],t[p].v ++,t[p].s += x;
    if(l == r) return p;
    x <= mid ? t[p].l = upd(t[p].l,l,mid,x) : t[p].r = upd(t[p].r,mid+1,r,x);
    return p;
}ll sol(int u,int v,int l,int r,int k){
    if(t[v].v - t[u].v < k) return -1;
    if(l == r) return fn += t[v].v,1ll * l * k;
    int mid = (l + r) / 2,lf = t[t[v].l].v - t[t[u].l].v;
    if(k <= lf) return sol(t[u].l,t[v].l,l,mid,k);
    return fn += t[t[v].l].v,t[t[v].l].s - t[t[u].l].s + sol(t[u].r,t[v].r,mid+1,r,k-lf);
}ll qry(int s,int l,int r,int k){
    if(l == r) return 1ll * l * k;
    int mid = (l + r) / 2,lf = t[t[s].l].v;
    if(k <= lf) return qry(t[s].l,l,mid,k);
    return t[t[s].l].s + qry(t[s].r,mid+1,r,k-lf); 
}int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    cin >> n;
    for(int i = 1;i <= n;i ++) cin >> a[i],rt[i] = upd(rt[i-1],1,1e9,a[i]);
    cin >> q;
    for(int i = 1;i <= q;i ++){
        if(cin >> op,op == 1) k ++;
        else{
            cin >> l >> r;
            int u = min(l - 1 + k,n),v = min(r + k,n); fn = -1;
            ll x = sol(rt[u],rt[v],1,1e9,r-l+1);
            if(fn >= r || x == -1)
                cout << qry(rt[v],1,1e9,r) - qry(rt[u],1,1e9,l-1) << "\n";
            else cout << x << "\n";
        }
    }
}
```
