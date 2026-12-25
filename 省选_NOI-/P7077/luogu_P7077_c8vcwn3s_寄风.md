## $\texttt{call}$

### $10\texttt{pts}$

考虑没有 $3$ 操作，直接上线段树 $2$ 维护即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int a[1000005] , n , m , mod;
namespace seg{  
    int d[1000005] , add[1000005] , mul[1000005];
    #define lson (p << 1)
    #define rson (p << 1 | 1)
    #define mid ((l + r) >> 1)
    inline void pushup(int p){
        d[p] = d[lson] + d[rson];
    }
    inline void build(int p , int l , int r){
        add[p] = 0;
        mul[p] = 1;
        if(l > r) return ;
        if(l == r){
            d[p] = a[l];
            add[p] = 0;
			mul[p] = 1;
            return ;
        }
        build(lson , l , mid);
        build(rson , mid + 1 , r);
        pushup(p);
    }
    inline void pushdown(int p , int l , int r){
        (((d[lson] *= mul[p]) %= mod) += (mid - l + 1) * add[p]) %= mod;
        (((d[rson] *= mul[p]) %= mod) += (r - mid) * add[p]) %= mod;
        (mul[lson] *= mul[p]) %= mod;
        (mul[rson] *= mul[p]) %= mod;
        (((add[lson] *= mul[p]) %= mod) += add[p]) %= mod;
        (((add[rson] *= mul[p]) %= mod) += add[p]) %= mod;
        add[p] = 0;
        mul[p] = 1;
    }
    inline void updateadd(int p , int v , int s , int t , int l , int r){
        if(s <= l && r <= t){
            (d[p] += (r - l + 1) * v) %= mod;
            (add[p] += v) %= mod;
            return ;
        }
        pushdown(p , l , r);
        if(s <= mid) updateadd(lson , v , s , t , l , mid);
        if(t > mid) updateadd(rson , v , s , t , mid + 1 , r);
        pushup(p);
    }
    inline void updatemul(int p , int v , int s , int t , int l , int r){
        if(s <= l && r <= t){
            (d[p] *= v) %= mod;
            (add[p] *= v) %= mod;
            (mul[p] *= v) %= mod;
            return ;
        }
        pushdown(p , l , r);
        if(s <= mid) updatemul(lson , v , s , t , l , mid);
        if(t > mid) updatemul(rson , v , s , t , mid + 1 , r);
        pushup(p);
    }
    inline int query(int p , int s , int t , int l , int r){
        // cerr<<"JC: "<<p<<' '<<d[p]<<' '<<s<<' '<<t<<' '<<l<< ' '<<r<<'\n';
        if(s <= l && r <= t){
            return d[p];
        }
        pushdown(p , l , r);
        int ans = 0;
        if(s <= mid) (ans += query(lson , s , t , l , mid)) %= mod;
        if(t > mid) (ans += query(rson , s , t , mid + 1 , r)) %= mod;
        return ans;
    }
    inline void updateadd(int s , int t , int v){
        updateadd(1 , v , s , t , 1 , n);
    }
    inline void updatemul(int s , int t , int v){
        updatemul(1 , v , s , t , 1 , n);
    }
    inline int query(int s , int t){
        return query(1 , s , t , 1 , n);
    }
    #undef lson
    #undef rson
}
using namespace seg;
int q[1000005] , op[1000005] , p[1000005] , v[1000005];
signed main(){
    freopen("call.in" , "r" , stdin);
    freopen("call.out" , "w" , stdout);
    cin >> n;
    mod = 998244353;
    for(int i = 1;i <= n;i++){
        cin >> a[i];
    }
    cin >> m;
    build(1 , 1 , n);
    // for(int i = 1;i <= n;i++){
    //     cout << query(i , i) << ' ';
    // }
    // cout << '\n';
    for(int i = 1;i <= m;i++){
        cin >> op[i] >> p[i];
        if(op[i] == 1){
            cin >> v[i];
            // updateadd(p , p , v);
        }
        if(op[i] == 2){
            // updateadd(1 , n , v);
        }
    }
    int q;
    cin >> q;
    while(q--){
        int x;
        cin >> x;
        if(op[x] == 1){
            updateadd(p[x] , p[x] , v[x]);
        }
        else{
            updatemul(1 , n , p[x]);
        }
    }
    for(int i = 1;i <= n;i++){
        cout << query(i , i) << ' ';
    }
}
```

### $70\texttt{pts}$

暴力递归 $3$ 操作，直接执行即可。

预计得分 $70$ ~ $75\texttt{pts}$。

```cpp

#include <bits/stdc++.h>
using namespace std;
#define int long long
int a[1000005] , n , m , mod;
namespace seg{  
    int d[1000005] , add[1000005] , mul[1000005];
    #define lson (p << 1)
    #define rson (p << 1 | 1)
    #define mid ((l + r) >> 1)
    inline void pushup(int p){
        d[p] = d[lson] + d[rson];
    }
    inline void build(int p , int l , int r){
        add[p] = 0;
        mul[p] = 1;
        if(l > r) return ;
        if(l == r){
            d[p] = a[l];
            add[p] = 0;
			mul[p] = 1;
            return ;
        }
        build(lson , l , mid);
        build(rson , mid + 1 , r);
        pushup(p);
    }
    inline void pushdown(int p , int l , int r){
        (((d[lson] *= mul[p]) %= mod) += (mid - l + 1) * add[p]) %= mod;
        (((d[rson] *= mul[p]) %= mod) += (r - mid) * add[p]) %= mod;
        (mul[lson] *= mul[p]) %= mod;
        (mul[rson] *= mul[p]) %= mod;
        (((add[lson] *= mul[p]) %= mod) += add[p]) %= mod;
        (((add[rson] *= mul[p]) %= mod) += add[p]) %= mod;
        add[p] = 0;
        mul[p] = 1;
    }
    inline void updateadd(int p , int v , int s , int t , int l , int r){
        if(s <= l && r <= t){
            (d[p] += (r - l + 1) * v) %= mod;
            (add[p] += v) %= mod;
            return ;
        }
        pushdown(p , l , r);
        if(s <= mid) updateadd(lson , v , s , t , l , mid);
        if(t > mid) updateadd(rson , v , s , t , mid + 1 , r);
        pushup(p);
    }
    inline void updatemul(int p , int v , int s , int t , int l , int r){
        if(s <= l && r <= t){
            (d[p] *= v) %= mod;
            (add[p] *= v) %= mod;
            (mul[p] *= v) %= mod;
            return ;
        }
        pushdown(p , l , r);
        if(s <= mid) updatemul(lson , v , s , t , l , mid);
        if(t > mid) updatemul(rson , v , s , t , mid + 1 , r);
        pushup(p);
    }
    inline int query(int p , int s , int t , int l , int r){
        // cerr<<"JC: "<<p<<' '<<d[p]<<' '<<s<<' '<<t<<' '<<l<< ' '<<r<<'\n';
        if(s <= l && r <= t){
            return d[p];
        }
        pushdown(p , l , r);
        int ans = 0;
        if(s <= mid) (ans += query(lson , s , t , l , mid)) %= mod;
        if(t > mid) (ans += query(rson , s , t , mid + 1 , r)) %= mod;
        return ans;
    }
    inline void updateadd(int s , int t , int v){
        updateadd(1 , v , s , t , 1 , n);
    }
    inline void updatemul(int s , int t , int v){
        updatemul(1 , v , s , t , 1 , n);
    }
    inline int query(int s , int t){
        return query(1 , s , t , 1 , n);
    }
    #undef lson
    #undef rson
}
using namespace seg;
int q[1000005] , op[1000005] , p[1000005] , v[1000005];
vector<int>xx[1000005];
inline void zx(int id){
    if(op[id] == 1){
        updateadd(p[id] , p[id] , v[id]);
        return ;
    }
    if(op[id] == 2){
        updatemul(1 , n , p[id]);
        return ;
    }
    for(auto V : xx[id]){
        zx(V);
    }
}
signed main(){
    // freopen("call.in" , "r" , stdin);
    // freopen("call.out" , "w" , stdout);
    cin >> n;
    mod = 998244353;
    for(int i = 1;i <= n;i++){
        cin >> a[i];
    }
    cin >> m;
    build(1 , 1 , n);
    // for(int i = 1;i <= n;i++){
    //     cout << query(i , i) << ' ';
    // }
    // cout << '\n';
    for(int i = 1;i <= m;i++){
        cin >> op[i] >> p[i];
        if(op[i] == 1){
            cin >> v[i];
            // updateadd(p , p , v);
        }
        if(op[i] == 2){
            // updateadd(1 , n , v);
        }
        if(op[i] == 3){
            for(int j = 1 , tp;j <= p[i];j++){
                cin >> tp;
                xx[i].push_back(tp);
            }
        }
    }
    int q;
    cin >> q;
    while(q--){
        int x;
        cin >> x;
        zx(x);
    }
    for(int i = 1;i <= n;i++){
        cout << query(i , i) << ' ';
    }
}
```

### $100\texttt{pts}$

注意到一个乘法操作其实影响的只是原数值和在这个操作之前的加法操作。

考虑把乘法操作转换为加法操作。

所以你可以先在 DAG 上拓扑排序或者搜索一遍得到这个乘法系数对吧，然后你就可以拓扑排序把所有乘法操作的影响全都算出来。

那么最后直接单点执行加法操作即可。

那就做完了。

```cpp

#include <bits/stdc++.h>
using namespace std;
#define int long long
int matt = 1;
int n , m , q;
//dp[i]代表
int dat[1000005] , add[1000005] , dp[1000005] , f[10000005] , mul[10000005] , op[1000005] , p[10000005] , v[1000005] , c[1000005] , in[1000005];
constexpr int mod = 998244353;
vector <int> a[1000005];
bool vis[1000005];
inline void dfs(int now){
    vis[now] = true;
    if(op[now] == 2){
        mul[now] = v[now];
    }
    else{
        mul[now] = 1;
    }
    for(auto v : a[now]){
        if(!vis[v]) dfs(v);
        mul[now] *= mul[v];
        mul[now] %= mod;
    }
}
int cheng = 1;
inline void topo(){
    queue <int> q;
    for(int i = 1;i <= m;i++){
        if(!in[i]) q.push(i);
    }
    while(q.size()){
        int f = q.front();
        q.pop();
        if(op[f] == 1){
            add[p[f]] += dp[f] * v[f];
        }
        if(op[f] == 3){
            int tmp = dp[f];   
            reverse(a[f].begin() , a[f].end());
            for(auto v : a[f]){
                dp[v] += tmp;
                dp[v] %= mod;
                tmp *= mul[v];
                tmp %= mod;
                in[v]--;
                if(!in[v]) q.push(v);
            }
        }
    }
}
signed main(){
    cin >> n;
    for(int i = 1;i <= n;i++) cin >> dat[i];
    cin >> m;
    for(int i = 1;i <= m;i++){
        cin >> op[i];
        if(op[i] == 1) cin >> p[i] >> v[i];
        else if(op[i] == 2) cin >> v[i];
        else{
            cin >> c[i];
            for(int j = 1;j <= c[i];j++){
                int val;
                cin >> val;
                a[i].push_back(val);
                in[val]++;
            }
        }
    }
    for(int i = 1;i <= m;i++){
        if(!vis[i] && !in[i]) dfs(i);
    }
    cin >> q;
    for(int i = 1;i <= q;i++){
        cin >> f[i];
    }
    for(int i = q;i;i--){
        int now = f[i];
        if(op[now] == 1) dp[now] += cheng , dp[now] %= mod;
        if(op[now] == 2) cheng *= v[now] , cheng %= mod;
        if(op[now] == 3) dp[now] += cheng , cheng *= mul[now] , cheng %= mod;
    }
    topo();
    for(int i = 1;i <= n;i++) dat[i] *= cheng , dat[i] += add[i] , dat[i] %= mod;
    for(int i = 1;i <= n;i++) cout << dat[i] << ' ';
    return 0;
}
```
