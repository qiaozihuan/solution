**观察 $1$**：对于一张 DAG，从 $1$ 号点出发能到达所有点的充要条件是 $1$ 号点入度为 $0$ 且其它点入度均不为 $0$。

> - 必要性显然：如果存在边 $u \to 1$ 那 $1$ 号点一定到不了 $u$；如果点 $u(u \ne 1)$ 没有入度那 $1$ 显然到不了 $u$。
> - 充分性证明：考虑设 $f_u = 0/1$ 表示 $1$ 能否到达 $u$。如果 $u$ 有入度并且 $f_u = 0$，那么其所有入点 $v$ 都要有 $f_v = 0$。由于图没有环，一直推下去一定会到一个没有入度的点。

**观察 $2$**：合法区间有单调性，即如果 $[l,r]$ 合法所有包含 $[l,r]$ 的区间都合法。

至此 $x_i = 0$ 的部分分已经可以解决：将所有边按照 $c_i$ 排序，考虑双指针求出 $l_i$ 表示最大的 $l$ 满足 $[l,i]$ 是合法区间。根据第一条观察，只需要维护入度为 $0$ 的点的数量，容易在加入和删除边的时候 $\mathcal O(1)$ 维护。

我们希望求出使得 $[l,r]$ 变得合法的最小代价，显然 $l$ 只会变小 $r$ 只会变大。特判掉 $l,r$ 中某一个不改变的情况后，$[l,r]$ 一定只会变成 $\mathcal O(n)$ 个极小区间中的某一个。相当于要求 $l' \le l,r' \ge r$ 的有用区间里，$r' - r + l - l'$ 的最小值。随着 $r'$ 的增加 $l'$ 也增加，因此满足上述条件的有用区间在序列上也是一个区间，可以直接 RMQ 维护 $r' - l'$ 的最小值。

颜色的值域比较大，在离散化的时候可能有一些细节需要注意。

总复杂度 $\mathcal O((n + m + q) \log m)$。


```cpp
/**
 *    author: sunkuangzheng
 *    created: 03.02.2025 11:20:53
**/
#include<bits/stdc++.h>
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#endif
using ll = long long;
const int N = 5e5+5;
using namespace std;
template <class S,S (*op)(S,S)> struct rmq{
    /*
        init : time O(n log n) memory O(n log n)
        query: O(1)
    */
    private:
        vector<vector<S>> st; int n,lg;
    public:
        rmq() : rmq(0){}
        rmq(int _n){
            n = _n,lg = __lg(n),st.resize(lg + 1,vector<S>(n + 1));
        }void init(vector<S> a){ // 1-indexd
            for(int i = 1;i <= n;i ++) st[0][i] = a[i];
            for(int j = 1;j <= lg;j ++) for(int i = 1;i + (1 << j) - 1 <= n;i ++)
                st[j][i] = op(st[j-1][i],st[j-1][i+(1<<j-1)]);
        }void init(S *a){
            vector<S> tmp(n + 1);
            for(int i = 1;i <= n;i ++) tmp[i] = a[i];
            init(tmp);
        }S qry(int l,int r){
            int k = __lg(r - l + 1);
            return op(st[k][l],st[k][r-(1<<k)+1]);
        }
};
int T,n,m,p,u,v,w,a[N],c[N],d[N],l[N],q,L,R,x,t[N]; 
int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    cin >> n >> m >> p; vector<int> b; vector<pair<int,int>> g;
    for(int i = 1;i <= m;i ++) cin >> u >> v >> w,g.emplace_back(w,v),b.push_back(w);
    sort(g.begin(),g.end()),sort(b.begin(),b.end()),b.erase(unique(b.begin(),b.end()),b.end());
    for(int i = 0;i < m;i ++) c[i+1] = g[i].first,a[i+1] = g[i].second;
    int j = 1,cnt = 0;
    auto upd = [&](int v,int p){
        if(p == 1 && !(d[v] ++)) cnt ++;
        if(p == -1 && !(-- d[v])) cnt --;
    }; c[0] = -1e9;
    rmq<int,[](int x,int y){return min(x,y);}> st(m);
    for(int i = 1;i <= m;i ++){
        upd(a[i],1);
        while(cnt == n - 1) upd(a[j],-1),j ++;
        l[i] = c[j - 1],t[i] = c[i] - l[i];
    }st.init(t);
    for(cin >> q;q --;){
        cin >> L >> R >> x; int mc = 2e9;
        int pos = upper_bound(c+1,c+m+1,R) - c - 1;
        if(pos && l[pos] >= L) {cout << "Yes\n"; continue;}
        if(pos) mc = L - l[pos];
        int sop = lower_bound(l+1,l+m+1,L) - l;
        if(pos + 1 != sop) mc = min(mc,st.qry(pos + 1,sop - 1) - R + L);
        if(sop <= m) mc = min(mc,c[sop] - R);
        cout << (mc <= x ? "Yes\n" : "No\n");
    }
}
```
