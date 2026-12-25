这是一个又臭又长的线段树题解，但思路一点也不复杂。

### 思路

首先只保留 $b_j<c_j$ 的优惠券，这是显然的。

考虑把所有 $a_i$ 丢进一个大根堆里，每次取权值最大的。

然后注意到，$b_j\ge a_i$ 的优惠券给 $a_i$ 用了绝对不优，故必定用 $b_j<a_i$ 的优惠券。由于优惠券可以用在买别的优惠券上，于是转换为：耗费 $\max(0,a_i-c_j)$，把 $a_i$ 降到 $b_j$。

设此时堆顶的最大元素为 $u$，产生的新元素只会比 $u$ 更小，故后续不会存在比 $u$ 更大的元素，此时把 $b_j<u$ 的优惠券中，$c_j$ 最大的用在 $u$ 上是不劣的。如果目前没有满足要求的优惠券，那以后也不会有满足要求的，剩余的全部原价购买。

于是离散化后拿堆维护目前最大元素，线段树维护单点修、前缀最大值的下标即可。

$n,m$ 同阶，时间复杂度 $O(n\log n)$。

### 代码

```cpp
#include<bits/stdc++.h>
#define cin_fast ios::sync_with_stdio(false) , cin.tie(0) , cout.tie(0)
//#define int long long
#define in(a) a = read()
#define PII pair<int , int>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5 , mod = 998244353 , inf = 0x3f3f3f3f;
const long long INF = 0x3f3f3f3f3f3f3f3f;
inline int read() {
    int x = 0 , ch = getchar() , f = 0;
    while('9' < ch || ch < '0') f |= ch == '-' , ch = getchar();
    while('0' <= ch && ch <= '9') x = (x << 3) + (x << 1) + ch - '0' , ch = getchar();
    return f ? -x : x;
}
int a[N] , b[N] , c[N] , n , m , S[N] , tot , t[N << 2];
priority_queue<int>q;
vector<int>s[N];
#define cl(i) (i << 1)
#define cr(i) (i << 1 | 1)
int merge(int x , int y) {
    return s[x].back() > s[y].back() ? x : y;
}
void push_up(int i) {
    t[i] = merge(t[cl(i)] , t[cr(i)]);
}
void build(int i , int l , int r) {
    if(l == r) {
        t[i] = s[l].empty() ? 0 : l;
        return;
    }
    int mid = (l + r) >> 1;
    build(cl(i) , l , mid) , build(cr(i) , mid + 1 , r);
    push_up(i);
}
void update(int i , int l , int r , int q , int v) {
    if(l == r) {
        t[i] = v;
        return;
    }
    int mid = (l + r) >> 1;
    if(q <= mid) update(cl(i) , l , mid , q , v);
    else update(cr(i) , mid + 1 , r , q , v);
    push_up(i);
}
int query(int i , int l , int r , int ql , int qr) {
    if(qr < l || r < ql) return 0;
    if(ql <= l && r <= qr) return t[i];
    int mid = (l + r) >> 1;
    return merge(query(cl(i) , l , mid , ql , qr) , query(cr(i) , mid + 1 , r , ql , qr));
}
void solve() {
    for(int i = 1 ; i <= tot ; i ++) s[i].clear();
    tot = 0;
    in(n) , in(m);
    for(int i = 1 ; i <= n ; i ++) in(a[i]) , S[++ tot] = a[i];
    for(int i = 1 ; i <= m ; i ++) in(b[i]);
    for(int i = 1 ; i <= m ; i ++) in(c[i]);
    for(int i = 1 ; i <= m ; i ++) if(b[i] < c[i]) S[++ tot] = b[i];
    sort(S + 1 , S + tot + 1) , tot = unique(S + 1 , S + tot + 1) - S - 1;
    for(int i = 1 ; i <= n ; i ++) {
        a[i] = lower_bound(S + 1 , S + tot + 1 , a[i]) - S;
        q.push(a[i]);
    }
    for(int i = 1 ; i <= m ; i ++) {
        if(b[i] < c[i]) {
            b[i] = lower_bound(S + 1 , S + tot + 1 , b[i]) - S;
            s[b[i]].emplace_back(c[i]);
        }
    }
    for(int i = 1 ; i <= tot ; i ++) sort(s[i].begin() , s[i].end());
    build(1 , 1 , tot);
    ll ans = 0;
    while(!q.empty()) {
        int u = q.top() , v = query(1 , 1 , tot , 1 , u);
        q.pop();
        if(!v) {
            ans += S[u];
            while(!q.empty()) ans += S[q.top()] , q.pop();
        } else {
            ans += max(0 , S[u] - s[v].back());
            q.push(v) , s[v].pop_back();
            update(1 , 1 , tot , v , s[v].empty() ? 0 : v);
        }
    }
    cout << ans << '\n';
}
signed main() {
    //cin_fast;
    s[0].emplace_back(-inf);
    int T;
    in(T);
    while(T --) solve();
    return 0;
}

```
