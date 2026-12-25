# 神秘空间线性做法大全

这是从[加强版](https://www.luogu.com.cn/article/94etkt4d)薅过来的。

以下默认讨论加强版，代码自己微调。

空间感觉和主席树没什么区别，但是学校 OJ $n=2\times10^5$ 只用了 $9.54MB$。

具体来说，有一个显然的性质。

对于一个区间，$k$ 次冒泡排序后的前 $r$ 个数的和等于前 $k+r$ 个数中的前 $r$ 小的数的和。

证明很简单，就是每轮冒泡每个数字最多往前挪一位，所以只用考虑前 $k+r$ 个数，而排序后显然前 $r$ 个数就是原来前 $k+r$ 个数中的前 $r$ 小的数。

问题就被转换为了区间前 $k$ 小和。

但是我不会主席树啊。

### 62 分做法

当然是学校的 $2\times10^5$ 的数据啦。

考虑先求出来区间第 $k$ 小，再求区间小于等于某个数的和。

也就是[由乃打扑克](https://www.luogu.com.cn/problem/P5356)拼上[教主的魔法](https://www.luogu.com.cn/problem/P2801)。

:::warning[注意]
注意有相同数要特判，否则只有 $22$ 分，给出一个笨比方法。

求出第 $k$ 大后，设对应的数为 $x$，前 $k$ 小的和就等于小于 $x$ 的数的和（设有 $y$ 个）加上 $x(k-y)$。
:::

然后支持区间修改，望加强卡掉主席树。

复杂度为 $O(n\sqrt n\log^2n)$，要不是学校机子跑得飞快，$62$ 分都没有。

优势在于支持修改。

:::info[Code]

模拟赛时想打这个，但是跟 $4$ 个二分大战让我左右头大小脑打架，结果调出来只有 $62$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll

#ifndef ONLINE_JUDGE
template <typename T>
void _debug(const T &t) { cerr << t << '\n'; }
template <typename T, typename... Args>
void _debug(const T &t, const Args &...rest)
{
    cerr << t << ' ';
    _debug(rest...);
}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
#define D debug
#define Rg Range
#define ifD(cond, ...)      \
    if (cond)               \
    {                       \
        debug(__VA_ARGS__); \
    }

const int N = 1e6 + 10;
const int INF = 1e18;
const int MOD = 998244353;
using it2 = array<int, 2>;

int n, m, bcnt, blen;
int a[N], l[N], r[N], of[N], b[N], s[N];

void build()
{
    blen = sqrt(n);
    bcnt = n / blen + !!(n % blen);
    for (int i = 1; i <= n; ++i)
    {
        of[i] = (i - 1) / blen + 1;
        b[i] = a[i];
    }
    for (int i = 1; i <= bcnt; ++i)
    {
        l[i] = (i - 1) * blen + 1, r[i] = i * blen;
    }
    r[bcnt] = n;

    for (int i = 1; i <= bcnt; ++i)
    {
        sort(b + l[i], b + r[i] + 1);
        s[l[i]] = b[l[i]];
        for (int j = l[i] + 1; j <= r[i]; ++j)
        {
            s[j] = s[j - 1] + b[j];
        }
    }
}

int getmin(int x, int y)
{
    int ofx = of[x], ofy = of[y];
    int res = INF;
    if (ofx == ofy)
    {
        for (int i = x; i <= y; ++i)
        {
            res = min(res, a[i]);
        }
        return res;
    }
    for (int i = ofx + 1; i < ofy; ++i)
    {
        res = min(res, b[l[i]]);
    }
    for (int i = x; i <= r[ofx]; ++i)
    {
        res = min(res, a[i]);
    }
    for (int i = l[ofy]; i <= y; ++i)
    {
        res = min(res, a[i]);
    }
    return res;
}

int getmax(int x, int y)
{
    int ofx = of[x], ofy = of[y];
    int res = -INF;
    if (ofx == ofy)
    {
        for (int i = x; i <= y; ++i)
        {
            res = max(res, a[i]);
        }
        return res;
    }
    for (int i = ofx + 1; i < ofy; ++i)
    {
        res = max(res, b[r[i]]);
    }
    for (int i = x; i <= r[ofx]; ++i)
    {
        res = max(res, a[i]);
    }
    for (int i = l[ofy]; i <= y; ++i)
    {
        res = max(res, a[i]);
    }
    return res;
}

int check(int x, int y, int z)
{
    int ofx = of[x], ofy = of[y];
    int cnt = 0;
    if (ofx == ofy)
    {
        for (int i = x; i <= y; ++i)
        {
            cnt += a[i] <= z;
        }
        return cnt;
    }
    for (int i = ofx + 1; i < ofy; ++i)
    {
        if (b[l[i]] > z)
        {
            continue;
        }
        if (b[r[i]] <= z)
        {
            cnt += r[i] - l[i] + 1;
            continue;
        }
        int L = l[i], R = r[i];
        while (L < R)
        {
            int mid = (L + R) / 2 + 1;
            if (b[mid] <= z)
            {
                L = mid;
            }
            else
            {
                R = mid - 1;
            }
        }
        if (b[L] <= z)
        {
            cnt += L - l[i] + 1;
        }
    }
    for (int i = x; i <= r[ofx]; ++i)
    {
        cnt += a[i] <= z;
    }
    for (int i = l[ofy]; i <= y; ++i)
    {
        cnt += a[i] <= z;
    }
    return cnt;
}

int kth(int x, int y, int z)
{
    if (z < -1 || y - x + 1 < z)
    {
        return -1;
    }
    int res = -1;
    int L = getmin(x, y), R = getmax(x, y);
    while (L <= R)
    {
        int mid = (L + R) / 2;
        if (check(x, y, mid) < z)
        {
            L = mid + 1;
        }
        else
        {
            R = mid - 1;
            res = mid;
        }
    }
    return res;
}

it2 count(int i, int x)
{
    int k = upper_bound(b + l[i], b + r[i] + 1, x) - b - 1;
    return {k - l[i] + 1, s[k] * (k >= l[i])};
}

it2 ask(int ql, int qr, int x)
{
    it2 res{0, 0};
    if (of[ql] == of[qr])
    {
        for (int i = ql; i <= qr; ++i)
        {
            if (a[i] <= x)
            {
                ++res[0];
                res[1] += a[i];
            }
        }
        return res;
    }
    for (int i = ql; i <= r[of[ql]]; ++i)
    {
        if (a[i] <= x)
        {
            ++res[0];
            res[1] += a[i];
        }
    }
    for (int i = l[of[qr]]; i <= qr; ++i)
    {
        if (a[i] <= x)
        {
            ++res[0];
            res[1] += a[i];
        }
    }
    for (int i = of[ql] + 1; i < of[qr]; ++i)
    {
        it2 g = count(i, x);
        res[0] += g[0], res[1] += g[1];
    }
    return res;
}

int query(int ql, int qr, int rnk)
{
    if (rnk == 0)
    {
        return 0;
    }
    int i = kth(ql, qr, rnk);
    it2 g = ask(ql, qr, i - 1);
    // D(ql, qr, rnk, i, g[0], g[1]);
    return g[1] + (rnk - g[0]) * i;
}

signed main()
{
#ifndef ONLINE_JUDGE
    freopen("data2_11.in", "r", stdin);
    freopen("data2_11.out", "w", stdout);
#endif

    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    assert(cin >> n >> m);
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
    }
    build();
    for (int ql, qr, k, x, y; m--;)
    {
        cin >> ql >> qr >> k >> x >> y;
        cout << query(ql, min(qr, ql - 1 + y + k), y) - query(ql, min(qr, ql - 1 + x - 1 + k), x - 1) << '\n';
    }

    return 0;
}
```
:::

### 100 分做法

直接莫队加分块，洛谷过不了，qoj 能过，具体不会，由同学实现。

甚至拿了学校 OJ 的最优解……

复杂度：小常数 $O(n\sqrt n)$。

没准可以拼一个带修莫队。

:::info[Code]

By [CiesL](https://www.luogu.com.cn/user/1016852).

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
namespace IO_fast{
    char bufin[1<<20],*fs,*ft;
    char getc(){
        return (fs==ft&&(ft=(fs=bufin)+fread(bufin,1,1<<20,stdin)),fs==ft)?EOF:*fs++;
    }
    int read(){
        int x=0;
        char ch=getc();
        while(ch<48||ch>57)
            ch=getc();
        while(ch>=48&&ch<=57) x=(x<<3)+(x<<1)+(ch^48),ch=getc();
        return x;
    }
    char bufout[1<<21];
    int fp=-1;
    __attribute((destructor)) void flush(){
        fwrite(bufout,1,fp+1,stdout);
        fp=-1;
    }
    int Num[20];
    void write(ll x,char Endpos){
        int len=0;
        do Num[++len]=x%10;
        while(x/=10);
        do bufout[++fp]=Num[len]+'0';
        while(--len);
        bufout[++fp]=Endpos;
        if(fp&(1<<20)) flush();
    }
}
using namespace IO_fast;
const int N=200005,B1=512,B2=512;
int tp,n,q;
int val[N];
int a[N];
struct Query{
    int l,r,x;
    char val;
    ll *res;
}Q[N];
ll res[N>>1];
bool cmp(Query x,Query y){
    int nx=x.l/B1,ny=y.l/B1;
    if(nx==ny) return (nx&1)^(x.r<y.r);
    return nx<ny;
}
struct Ds{
    int cnt[N];
    int tot[N/B2+5];
    ll sum[N/B2+5];
    void update(int x,int y){
        int nx=(x-1)/B2+1;
        cnt[x]+=y;
        tot[nx]+=y;
        sum[nx]+=y*val[x];
    }
    ll query(int k){
        ll res=0;
        for(int i=1,l=1,r=B2;i<=((n-1)/B2+1);i++,l+=B2,r+=B2){
            if(tot[i]<=k){
                res+=sum[i];
                k-=tot[i];
                continue;
            }
            r=min(r,n);
            for(int j=l;j<=r;j++){
                if(cnt[j]<=k){
                    res+=1ll*val[j]*cnt[j];
                    k-=cnt[j];
                    continue;
                }
                res+=1ll*val[j]*k;
                k=0;
                break;
            }
            break;
        }
        return res;
    }
}G;
int main(){
    tp=read(),n=read(),q=read();
    for(int i=1;i<=n;i++){
        a[i]=read();
        val[i]=a[i];
    }
    sort(val+1,val+n+1);
    for(int i=1;i<=n;i++)
        a[i]=lower_bound(val+1,val+n+1,a[i])-val;
    int m=0;
    for(int i=1,l,r,k,x,y;i<=q;i++){
        l=read(),r=read(),k=read(),x=read(),y=read();
        Q[++m]=(Query){l,min(l+y+k-1,r),y,1,&res[i]};
        Q[++m]=(Query){l,min(l+x+k-2,r),x-1,-1,&res[i]};
    }
    sort(Q+1,Q+m+1,cmp);
    int l=1,r=0;
    for(int i=1;i<=m;i++){
        while(r<Q[i].r)
            G.update(a[++r],1);
        while(l>Q[i].l)
            G.update(a[--l],1);
        while(r>Q[i].r)
            G.update(a[r--],-1);
        while(l<Q[i].l)
            G.update(a[l++],-1);
        *Q[i].res+=Q[i].val*G.query(Q[i].x);
    }
    for(int i=1;i<=q;i++)
        write(res[i],'\n');
}
```
:::

### 90 分做法

考虑先整体二分出区间第 $k$ 小，再求区间小于等于某个数的和。

区间小于等于某个数的和可以看作二维求和，为了空间线性，打了个 kdt。

因为常数挂掉了。

:::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll

#ifndef ONLINE_JUDGE
template <typename T>
void _debug(const T &t) { cerr << t << '\n'; }
template <typename T, typename... Args>
void _debug(const T &t, const Args &...rest)
{
    cerr << t << ' ';
    _debug(rest...);
}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
#define D debug
#define ifD(cond, ...)      \
    if (cond)               \
    {                       \
        debug(__VA_ARGS__); \
    }

const int N = 1e6 + 10;
const int INF = 1e18;
const int MOD = 998244353;
using it2 = array<int, 2>;
using it3 = array<int, 3>;
using it4 = array<int, 4>;
using it5 = array<int, 5>;

bool cmpx(const it3 &a, const it3 &b) { return a[0] < b[0]; }
bool cmpy(const it3 &a, const it3 &b) { return a[1] < b[1]; }

it2 operator+(const it2 &x, const it2 &y)
{
    return {x[0] + y[0], x[1] + y[1]};
}
struct KDT
{
#define tu t[u]
#define lu t[tu.ls]
#define ru t[tu.rs]
#define ALPHA 0.6
    int tot, rt;
    struct nde
    {
        int ls, rs, lx, rx, ly, ry, siz;
        it3 f;
        int sum;
        nde() : ls(0), rs(0), lx(INF), rx(-INF), ly(INF), ry(-INF), siz(0), sum(0) {}
    } t[N];
    void pushup(int u)
    {
        int L = tu.ls, R = tu.rs;
        tu.lx = min({t[L].lx, t[R].lx, tu.f[0]});
        tu.ly = min({t[L].ly, t[R].ly, tu.f[1]});
        tu.rx = max({t[L].rx, t[R].rx, tu.f[0]});
        tu.ry = max({t[L].ry, t[R].ry, tu.f[1]});
        tu.siz = t[L].siz + t[R].siz + 1;
        tu.sum = lu.sum + ru.sum + tu.f[2];
    }
    int newNode()
    {
        return ++tot;
    }
    it3 vec[N];
    int build(int l, int r, int dep)
    {
        if (l > r)
        {
            return 0;
        }
        int mid = (l + r) >> 1;
        int u = newNode();
        if (dep)
        {
            nth_element(vec + l, vec + mid, vec + r + 1, cmpx);
        }
        else
        {
            nth_element(vec + l, vec + mid, vec + r + 1, cmpy);
        }
        tu.f = vec[mid];
        tu.ls = build(l, mid - 1, dep ^ 1);
        tu.rs = build(mid + 1, r, dep ^ 1);
        pushup(u);
        return u;
    }
    bool in(int x, int y, int x1, int x2, int y1, int y2)
    {
        return x >= x1 && x <= x2 && y >= y1 && y <= y2;
    }
    bool out(int x, int y, int l, int r)
    {
        return y < l || x > r;
    }
    it2 query(int u, int x1, int x2, int y1, int y2)
    {
        if (!u)
        {
            return {0, 0};
        }
        if (in(tu.lx, tu.ly, x1, x2, y1, y2) && in(tu.rx, tu.ry, x1, x2, y1, y2))
        {
            return {tu.sum, tu.siz};
        }
        if (out(tu.lx, tu.rx, x1, x2) || out(tu.ly, tu.ry, y1, y2))
        {
            return {0, 0};
        }
        it2 res{0, 0};
        if (in(tu.f[0], tu.f[1], x1, x2, y1, y2))
        {
            res = {tu.f[2], 1};
        }
        return res + query(tu.ls, x1, x2, y1, y2) + query(tu.rs, x1, x2, y1, y2);
    }
} kdt;

int n, q;
int a[N], b[N], res[N];
it5 in[N];
struct fnw
{
    int val[N];
    void clear() { memset(val, 0, sizeof(val)); }
    void add(int x, int k)
    {
        while (x < N)
        {
            val[x] += k;
            x += x & -x;
        }
    }
    int query(int x)
    {
        int res = 0;
        while (x)
        {
            res += val[x];
            x -= x & -x;
        }
        return res;
    }
    int query(int l, int r) { return query(r) - query(l - 1); }
} t;

void solve(int l, int r, vector<it2> &num, vector<it4> &qry)
{
    int m = (l + r) / 2;
    if (l == r)
    {
        for (unsigned i = 0, siz = qry.size(); i < siz; ++i)
        {
            res[qry[i][3]] = l;
        }
        return;
    }
    vector<it2> numl, numr;
    vector<it4> qryl, qryr;
    for (unsigned i = 0, siz = num.size(); i < siz; ++i)
    {
        if (num[i][1] <= m)
        {
            numl.push_back(num[i]), t.add(num[i][0], 1);
        }
        else
        {
            numr.push_back(num[i]);
        }
    }
    for (unsigned i = 0, siz = qry.size(); i < siz; ++i)
    {
        if (qry[i][1] < qry[i][0])
        {
            continue;
        }
        int tmp = t.query(qry[i][1]) - t.query(qry[i][0] - 1);
        if (qry[i][2] <= tmp)
        {
            qryl.push_back(qry[i]);
        }
        else
        {
            qry[i][2] -= tmp, qryr.push_back(qry[i]);
        }
    }
    for (auto &p : numl)
    {
        t.add(p[0], -1);
    }
    return solve(l, m, numl, qryl), solve(m + 1, r, numr, qryr);
}
int query(int i, int ql, int qr, int rnk)
{
    if (rnk == 0)
    {
        return 0;
    }
    int f = res[i];
    it2 g = kdt.query(kdt.rt, ql, qr, 0, f - 1);
    D(ql, qr, rnk, b[f], g[1], g[0]);
    return g[0] + (rnk - g[1]) * b[f];
}

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    cin >> n >> q;
    for (int i = 1; i <= n; ++i)
    {
        cin >> b[i], a[i] = b[i];
    }
    sort(b + 1, b + 1 + n);
    vector<it2> num(n);
    for (int i = 1; i <= n; ++i)
    {
        a[i] = lower_bound(b + 1, b + 1 + n, a[i]) - b;
        num[i - 1] = {i, a[i]};
        kdt.vec[i] = {i, a[i], b[a[i]]};
    }
    kdt.rt = kdt.build(1, n, 0);
    vector<it4> qry;
    qry.reserve(2 * q);
    for (int i = 1; i <= q; ++i)
    {
        auto &[ql, qr, k, x, y] = in[i];
        cin >> ql >> qr >> k >> x >> y;
        qry.push_back({ql, min(qr, ql - 1 + y + k), y, 2 * i - 1});
        if (x - 1)
        {
            qry.push_back({ql, min(qr, ql - 1 + x - 1 + k), x - 1, 2 * i});
        }
    }
    solve(1, n, num, qry);
    for (int i = 1; i <= q; ++i)
    {
        auto &[ql, qr, k, x, y] = in[i];
        cout << query(2 * i - 1, ql, min(qr, ql - 1 + y + k), y) - query(2 * i, ql, min(qr, ql - 1 + x - 1 + k), x - 1) << '\n';
    }

    return 0;
}
```
:::

### 真正的 100 分做法

考虑二次离线？似乎不是。

用 cdq 二维求和代替 kdt 就可以在洛谷上 AC。

:::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 1e6 + 10;
const ll INF = 1e18;

using it2 = array<ll, 2>;
using it4 = array<int, 4>;
using it5 = array<int, 5>;

int n, q;
int a[N], b[N], res[N];
it5 inq[N];

template <typename T>
struct fnw
{
    T val[N];
    void clr() { memset(val, 0, sizeof(val)); }
    void add(T x, T k)
    {
        while (x < N)
        {
            val[x] += k;
            x += x & -x;
        }
    }
    T qry(T x)
    {
        T r = 0;
        while (x)
        {
            r += val[x];
            x -= x & -x;
        }
        return r;
    }
    T qry(T l, T r)
    {
        if (l > r)
        {
            return 0;
        }
        return qry(r) - qry(l - 1);
    }
};
fnw<int> tcnt, bitc;
fnw<ll> bits;

void sol(int l, int r, vector<it2> &num, vector<it4> &qry)
{
    int m = (l + r) >> 1;
    if (l == r)
    {
        for (unsigned i = 0, sz = qry.size(); i < sz; ++i)
        {
            res[qry[i][3]] = l;
        }
        return;
    }
    vector<it2> numl, numr;
    vector<it4> qryl, qryr;
    for (unsigned i = 0, sz = num.size(); i < sz; ++i)
    {
        if (num[i][1] <= m)
        {
            numl.push_back(num[i]);
            tcnt.add((int)num[i][0], 1);
        }
        else
        {
            numr.push_back(num[i]);
        }
    }
    for (unsigned i = 0, sz = qry.size(); i < sz; ++i)
    {
        if (qry[i][1] < qry[i][0])
        {
            continue;
        }
        int tmp = tcnt.qry(qry[i][0], qry[i][1]);
        if (qry[i][2] <= tmp)
        {
            qryl.push_back(qry[i]);
        }
        else
        {
            it4 cur = qry[i];
            cur[2] -= tmp;
            qryr.push_back(cur);
        }
    }
    for (auto &p : numl)
    {
        tcnt.add((int)p[0], -1);
    }
    sol(l, m, numl, qryl);
    sol(m + 1, r, numr, qryr);
}

struct Num
{
    int pos, val;
    ll w;
};
struct Q
{
    int thr, l, r, id;
};

int cans[2 * N];
ll sans[2 * N];

signed main()
{
    cin.tie(0)->sync_with_stdio(0), cout.setf(ios::fixed), cout.precision(10);

    cin >> n >> q;
    for (int i = 1; i <= n; ++i)
    {
        cin >> b[i];
        a[i] = b[i];
    }
    sort(b + 1, b + 1 + n);
    vector<it2> num;
    num.reserve(n);
    for (int i = 1; i <= n; ++i)
    {
        a[i] = lower_bound(b + 1, b + 1 + n, a[i]) - b;
        num.push_back({i, a[i]});
    }
    vector<it4> qry;
    qry.reserve(2 * q);
    vector<int> sub_l(2 * q + 5, 0), sub_r(2 * q + 5, -1);
    for (int i = 1; i <= q; ++i)
    {
        auto &cur = inq[i];
        int ql, qr, k, x, y;
        cin >> ql >> qr >> k >> x >> y;
        cur = {ql, qr, k, x, y};
        int id1 = 2 * i - 1;
        int id2 = 2 * i;
        int r1 = min(qr, ql - 1 + y + k);
        qry.push_back({ql, r1, y, id1});
        sub_l[id1] = ql;
        sub_r[id1] = r1;
        if (x - 1)
        {
            int r2 = min(qr, ql - 1 + x - 1 + k);
            qry.push_back({ql, r2, x - 1, id2});
            sub_l[id2] = ql;
            sub_r[id2] = r2;
        }
    }
    sol(1, n, num, qry);
    vector<Num> nbv;
    nbv.reserve(n);
    for (int i = 1; i <= n; ++i)
    {
        nbv.push_back({i, a[i], b[a[i]]});
    }
    sort(nbv.begin(), nbv.end(), [](const Num &A, const Num &B)
         {
        if (A.val != B.val) {
            return A.val < B.val;
        }
        return A.pos < B.pos; });
    vector<Q> qrys;
    qrys.reserve(2 * q);
    for (int id = 1; id <= 2 * q; ++id)
    {
        int thr = res[id];
        qrys.push_back({thr - 1, sub_l[id], sub_r[id], id});
    }
    vector<int> ord(qrys.size());
    iota(ord.begin(), ord.end(), 0);
    sort(ord.begin(), ord.end(), [&](int i, int j)
         { return qrys[i].thr < qrys[j].thr; });
    int ptr = 0;
    for (int idx : ord)
    {
        Q fq = qrys[idx];
        int mx = fq.thr;
        while (ptr < (int)nbv.size() && nbv[ptr].val <= mx)
        {
            bitc.add(nbv[ptr].pos, 1);
            bits.add(nbv[ptr].pos, nbv[ptr].w);
            ++ptr;
        }
        int id = fq.id;
        if (fq.l <= fq.r && fq.l >= 1)
        {
            cans[id] = bitc.qry(fq.l, fq.r);
            sans[id] = bits.qry(fq.l, fq.r);
        }
        else
        {
            cans[id] = 0;
            sans[id] = 0;
        }
    }
    for (int i = 1; i <= q; ++i)
    {
        auto &cur = inq[i];
        int x = cur[3], y = cur[4];
        int id1 = 2 * i - 1;
        int id2 = 2 * i;
        auto calc = [&](int id, int rnk) -> ll
        {
            if (rnk == 0)
            {
                return 0;
            }
            int f = res[id];
            if (f <= 0)
            {
                return 0;
            }
            ll s = sans[id];
            int c = cans[id];
            return s + (ll)(rnk - c) * b[f];
        };
        ll v1 = calc(id1, y);
        ll v2 = calc(id2, x - 1);
        cout << (v1 - v2) << '\n';
    }

    return 0;
}
```
:::
