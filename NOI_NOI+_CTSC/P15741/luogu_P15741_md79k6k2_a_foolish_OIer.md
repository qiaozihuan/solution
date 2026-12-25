第一眼肯定往最大值上想，不妨先把区间 $\max$ 拿出来组成一个集合，剩下的再组成一个集合。

但是有一个 Hack：$a=[10,10,5,9]$，此时划分成 $\{10,10,5\},\{9\}$ 可以更加优秀。

于是我们再把严格次大值考虑进去，将把最大值 / 严格次大值单独划分的方案价值取 $\max$，证明这个就是对的：

直接划分出最大值贡献是最大值的值，如果这两个都不单独划分由 $\gcd$ 性质知至少减半，所以此时贡献是小于等于最大加上严格次大的一半肯定更劣。

线段树合并两个区间的信息即可，这样实现比较简单，时间复杂度 $O(n\log n \log V)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'

const int N = 2e5 + 10;
const int inf = 2e18;
const int mod = 998244353;

int n,q;
int a[N];
struct node{ int mx,semx,g1,g2,g; };
node t[N << 2];

int gcd (int x,int y){
    if (!y) return x;
    return gcd(y,x % y); 
}
node merge (node ls,node rs){
    node tmp = {0,0,0,0,0};
    tmp.g = gcd(ls.g,rs.g);
    if (ls.mx > rs.mx){
        tmp.mx = ls.mx; 
        tmp.g1 = gcd(ls.g1,rs.g);
        if (ls.semx > rs.mx){
            tmp.semx = ls.semx;
            tmp.g2 = gcd(ls.g2,rs.g);
        }else if (ls.semx < rs.mx){
            tmp.semx = rs.mx;
            tmp.g2 = gcd(ls.g,rs.g1);
        }else{
            tmp.semx = ls.semx;
            tmp.g2 = gcd(ls.g2,rs.g1);
        }
    }else if (ls.mx < rs.mx){
        tmp.mx = rs.mx;
        tmp.g1 = gcd(rs.g1,ls.g);
        if (rs.semx > ls.mx){
            tmp.semx = rs.semx;
            tmp.g2 = gcd(rs.g2,ls.g);
        }else if (rs.semx < ls.mx){
            tmp.semx = ls.mx;
            tmp.g2 = gcd(rs.g,ls.g1);
        }else{
            tmp.semx = rs.semx;
            tmp.g2 = gcd(rs.g2,ls.g1);
        }
    }else{
        tmp.mx = ls.mx;
        tmp.g1 = gcd(ls.g1,rs.g1);
        if (ls.semx > rs.semx){
            tmp.semx = ls.semx;
            tmp.g2 = gcd(ls.g2,rs.g);
        }else if (ls.semx < rs.semx){
            tmp.semx = rs.semx;
            tmp.g2 = gcd(rs.g2,ls.g);
        }else{
            tmp.semx = ls.semx;
            tmp.g2 = gcd(ls.g2,rs.g2);
        }
    }
    return tmp;
}
void build (int o,int l,int r){
    if (l == r) return t[o] = {a[l],-inf,0,a[l],a[l]},void();
    int mid = (l + r) >> 1;
    build(o << 1,l,mid);
    build(o << 1 | 1,mid + 1,r);
    t[o] = merge(t[o << 1],t[o << 1 | 1]);
}
node query (int o,int l,int r,int ql,int qr){
    if (ql <= l && r <= qr) return t[o];
    int mid = (l + r) >> 1;
    if (ql > mid) return query(o << 1 | 1,mid + 1,r,ql,qr);
    else if (qr <= mid) return query(o << 1,l,mid,ql,qr);
    else return merge(query(o << 1,l,mid,ql,qr),query(o << 1 | 1,mid + 1,r,ql,qr));
}
void solve(){
    cin >> n;
    for (int i = 1 ; i <= n ; i++) cin >> a[i];
    build(1,1,n);
    cin >> q;
    while (q--){
        int l,r;
        cin >> l >> r;
        node tmp = query(1,1,n,l,r);
        cout << max(tmp.mx + tmp.g1,tmp.semx + tmp.g2) << endl;
    }
}
signed main(){
    #ifndef ONLINE_JUDGE
        freopen("test.in","r",stdin);
        freopen("test.out","w",stdout);
    #endif 
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    int T = 1; //cin >> T;
    while (T--) solve();
    return 0;
}
```
