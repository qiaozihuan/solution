[Blog](https://www.cnblogs.com/zhr0102/p/19248362)

显然这个信息**不具有可差分性**。但是当区间内的最小值 $a_{mid}$ 确定了的时候，就是**可差分**的了。具体而言，我们分三部分计算贡献：
- 跨过最小值的区间，最小值一定为 $a_{mid}$。
- 左右端点在最小值左侧的区间，我们可以定义 $dp_{i}$ 表示 $i\sim n$ 的后缀，**以 $\bm i$ 为左端点的区间最小值之和**，转移的时候维护一个**单调栈**，在弹出的过程中区间推平成自己的贡献即可，然后再继承最终栈顶的 DP 值。注意到在右端点跨过了 $mid$ 之后所有的 DP 值都可以从 $dp_{mid}$ 处继承，因此就被转化为了一个可差分的形式 $dp_{l} - dp_{mid}$，然后**前缀和**求一下即可。
- 左右端点在最小值右侧的区间，同理，不再赘述。

时间复杂度 $O(n\log n + q)$，瓶颈在于 RMQ，如果使用笛卡尔树 + 01RMQ 四毛子可以做到 $O(n+q)$，当然也可以直接写状压的线性 RMQ。但是我懒了直接写的 ST 表。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ldb;
using pi = pair<int, int>;
namespace gen {
	typedef unsigned long long ull;
	ull s, a, b, c, lastans = 0;
	ull rand() {
		return s ^= (a + b * lastans) % c;
	}
};
const int N = 100005;
int n, q, a[N], cintyp;
int getmn(int x, int y)
{
    if(a[x] < a[y]) return x;
    return y;
}
struct ST{
    int st[N][20], lg2[N];
    void build()
    {
        for(int i = 1; i <= n; i++) st[i][0] = i;
        for(int j = 1; j < 20; j++)
            for(int i = 1; i + (1 << j) - 1 <= n; i++)
                st[i][j] = getmn(st[i][j - 1], st[i + (1 << (j - 1))][j - 1]);
        for(int i = 2; i < N; i++) lg2[i] = lg2[i >> 1] + 1;
    }
    int query(int l, int r)
    {
        int len = r - l + 1;
        return getmn(st[l][lg2[len]], st[r - (1 << lg2[len]) + 1][lg2[len]]);
    }
} st1;
ll f[N], g[N], pref[N], sufg[N];
int stk[N], tp;
void init()
{
    tp = 0;
    stk[0] = 0;
    for(int i = 1; i <= n; i++)
    {
        while(tp && a[stk[tp]] >= a[i]) tp--;
        f[i] = f[stk[tp]] + 1ll * (i - stk[tp]) * a[i];
        stk[++tp] = i;
    }
    for(int i = 1; i <= n; i++)
        pref[i] = pref[i - 1] + f[i];
    tp = 0;
    stk[0] = n + 1;
    for(int i = n; i >= 1; i--)
    {
        while(tp && a[stk[tp]] >= a[i]) tp--;
        g[i] = g[stk[tp]] + 1ll * (stk[tp] - i) * a[i];
        stk[++tp] = i;
    }    
    for(int i = n; i >= 1; i--)
        sufg[i] = sufg[i + 1] + g[i];
}
ull totans;
void solve(int l, int r)
{
    ll ans = 0;
    int mnp = st1.query(l, r);
    ans += 1ll * (mnp - l + 1) * (r - mnp + 1) * a[mnp];
    ans += (pref[r] - pref[mnp]) - 1ll * f[mnp] * (r - mnp);
    ans += (sufg[l] - sufg[mnp]) - 1ll * g[mnp] * (mnp - l);
    gen::lastans = ans;
    totans ^= ans;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> q >> cintyp;
    for(int i = 1; i <= n; i++) cin >> a[i];
    st1.build();    
    init();
    if(cintyp == 1)
        cin >> gen::s >> gen::a >> gen::b >> gen::c;
    while(q--)
    {
        int l, r;
        if(cintyp == 0)
            cin >> l >> r;
        else
        {
            l = gen::rand() % n + 1;
            r = gen::rand() % n + 1;
            if(l > r) std::swap(l, r);
        }
        solve(l, r);
    }
    cout << totans;
    return 0;
}
```
