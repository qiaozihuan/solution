## $\tt{Solution}$

可以使用点分治套树状数组解决问题。

对于一条长度为 $l$ 的链，其价值 $w$ 为所经过的边的权值的**最大值**，题目要求满足条件 $w - l \geq k$ 的链的条数，相当于是 $w - l - k \geq 0$。首先将存下来的链根据 $w$ 从小到大排序，我们去考虑有多少条链能够与之合并，相当于去查找此前的链中满足 $l' \le w - l - k$ 的个数，可以使用树状数组维护。

这样就是一个二维偏序问题，第一维 $w$ 排序处理，第二维在树状数组中查找满足条件的链的个数。

注意处理同一个子树里计算重复的情况，需要单独在统计一个子树内的链时减去。

题目要求**有序数对** $(x,y)$ 的个数，最后答案乘 $2$ 即可。

```cpp
#include <bits/stdc++.h>

#define int long long
#define ll long long
#define ull unsigned long long
#define rep(i,l,r) for (int i = (int)(l); i <= (int)(r); ++ i )
#define rep1(i,l,r) for (int i = (int)(l); i >= (int)(r); -- i )
#define il inline
#define fst first
#define snd second
#define ptc putchar
#define Yes ptc('Y'),ptc('e'),ptc('s'),puts("")
#define No ptc('N'),ptc('o'),puts("")
#define YES ptc('Y'),ptc('E'),ptc('S'),puts("")
#define NO ptc('N'),ptc('O'),puts("")
#define pb emplace_back
#define sz(x) (int)(x.size())
#define all(x) x.begin(),x.end()
#define debug() puts("------------------")

using namespace std;
typedef pair<int,int> PII;
typedef pair<int,PII> PIII;
namespace szhqwq {
    template<class T> il void read(T &x) {
        x = 0; T f = 1; char ch = getchar();
        while (ch < '0' || ch > '9') { if (ch == '-') f = -1; ch = getchar(); }
        while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
        x *= f;
    }
    template<class T,class... Args> il void read(T &x,Args &...x_) { read(x); read(x_...); }
    template<class T> il void print(T x) {
        if (x < 0) ptc('-'), x = -x; 
        if (x > 9) print(x / 10); ptc(x % 10 + '0');
    }
    template<class T,class T_> il void write(T x,T_ ch) { print(x); ptc(ch); }
    template<class T,class T_> il void chmax(T &x,T_ y) { x = max(x,y); }
    template<class T,class T_> il void chmin(T &x,T_ y) { x = min(x,y); }
    template<class T,class T_,class T__> il T qmi(T a,T_ b,T__ p) {
        T res = 1; while (b) {
            if (b & 1) res = res * a % p;
            a = a * a % p; b >>= 1;
        } return res;
    }
    template<class T> il int getinv(T x,T p) { return qmi(x,p - 2,p); }
} using namespace szhqwq;
const int N = 2e5 + 10,inf = 1e9,mod = 998244353;
const ll inff = 1e18;
int n,k,rt,sum;
int h[N],e[N],ne[N],w[N],idx;
PII dd[N]; int cnt;
int mx[N],siz[N],dist[N]; 
bool vis[N]; int res;
PII aa[N]; int cc;
struct BIT {
    int tr[N];
    il int lowbit(int x) { return x & -x; }

    il void add(int x,int k) {
        for (; x <= 100000; x += lowbit(x)) tr[x] += k;
    }

    il int ask(int x) {
        if (x < 0) x = 0;
        int res = 0;
        for (; x; x -= lowbit(x)) res += tr[x];
        return res;
    }
} bit;

il void add(int a,int b,int c) {
    e[idx] = b;
    w[idx] = c;
    ne[idx] = h[a];
    h[a] = idx ++;
}

il void calcsiz(int u,int fa) {
    siz[u] = 1;
    mx[u] = 0;
    for (int i = h[u]; ~i; i = ne[i]) {
        int j = e[i];
        if (j == fa || vis[j]) continue;
        calcsiz(j,u);
        chmax(mx[u],siz[j]);
        siz[u] += siz[j];
    }
    chmax(mx[u],sum - siz[u]);
    if (mx[u] < mx[rt]) rt = u;
}

il void calcdist(int u,int fa,int nowdis) {
    dd[++ cnt] = {dist[u],nowdis};
    for (int i = h[u]; ~i; i = ne[i]) {
        int j = e[i];
        if (j == fa || vis[j]) continue;
        dist[j] = max(dist[u],w[i]);
        calcdist(j,u,nowdis + 1);
    }
}

il void calcans(int u) {
    cc = 0;
    for (int i = h[u]; ~i; i = ne[i]) {
        int j = e[i];
        if (vis[j]) continue;
        cnt = 0; dist[j] = w[i]; calcdist(j,u,1);
        sort(dd + 1,dd + cnt + 1);
        rep(i,1,cnt) {
            res -= bit.ask(dd[i].fst - dd[i].snd - k);
            bit.add(dd[i].snd,1);
        }
        rep(i,1,cnt) bit.add(dd[i].snd,-1),aa[++ cc] = dd[i];
    }
    sort(aa + 1,aa + cc + 1);
    rep(i,1,cc) {
        res += bit.ask(aa[i].fst - aa[i].snd - k);
        bit.add(aa[i].snd,1);   
    }
    rep(i,1,cc) {
        if (aa[i].fst - aa[i].snd >= k) ++ res;
        bit.add(aa[i].snd,-1);
    }
}

il void dfz(int u) {
    vis[u] = 1;
    calcans(u);
    for (int i = h[u]; ~i; i = ne[i]) {
        int j = e[i];
        if (vis[j]) continue;
        mx[0] = inff;
        rt = 0; sum = siz[j];
        calcsiz(j,0);
        dfz(rt);
    }
}

il void solve() {
    //------------code------------
    memset(h,-1,sizeof h);
    read(n,k);
    rep(i,1,n - 1) {
        int a,b,c; read(a,b,c);
        add(a,b,c); add(b,a,c);
    }
    vis[0] = 1; mx[0] = n; rt = 0; sum = n;
    calcsiz(1,0);
    dfz(rt);
    write(res << 1ll,'\n');
    return ;
}

il void init() {
    return ;
}

signed main() {
    // init();
    int _ = 1;
    // read(_);
    while (_ -- ) solve();
    return 0;
}
```
