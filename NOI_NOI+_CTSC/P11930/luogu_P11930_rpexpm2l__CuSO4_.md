## 题意简述

有两个序列 $a$，$v$。

$a$ 是读入给定的，$v$ 初始全为 $0$。

有两种操作/询问：

1. $\forall i\in [1,p_j],v_i\gets v_i+w_j$。
2. $\sum_{i=1}^{p_j}{v_i*[a_i\ge d_j]}$（即对 $1$ 到 $p_j$ 范围内 $a_i\ge d_j$ 对应的 $v_j$ 求和）。

记 $q=m+z$，则 $n \le 10^6，q=m+z\le 2\times 10^6$。

## 关键点

需要注意本题不同寻常的 时间 / 空间限制：

> 时间限制：$25.00$ 秒。
> 空间限制：$3.81$ GB。

这意味这我们每个测试点可以接受 $2\times 10^9$ 次运算，可以开 $3\times 10^9$ 个 `long long`。

我们需要根据这个特殊条件设计算法。

## 算法一

纯暴力，按照题意模拟即可，每次从 $1$ 到 $p_j$ 循环更新，时间复杂度 $O(n\cdot q)$，期望得分 $10$ 分。

注意点：开 `long long`。


``` cpp
#include <bits/stdc++.h>
#define N 1000005
#define ll long long
using namespace std;

int n, m, z;
//开long long
ll a[N], v[N];

int main()
{
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> n >> m >> z;
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1; i <= m+z; i++)
    {
        int op, x, y;
        cin >> op >> x >> y;
        if (op == 1)
        {
            for (int i = 1; i <= x; i++) v[i] += y;
        }
        else
        {
            ll sum = 0;
            for (int i = 1; i <= x; i++)
                if (a[i] >= y) sum += v[i];
            cout << sum << '\n';
        }
    }
    return 0;
}
```

## 算法二

要做的两个操作都很难用常规的数据结构进行优化，于是考虑使用优雅的暴力——分块。

首先有一个很直接的做法：每个块内按照 $a$ 从小到大排序，维护其对应 $v$ 的后缀和，修改暴力做，打标记，查询时二分出每个块内 $a$ 符合条件的最后一个位置（第一个 $a_i\ge d$ 的位置）累加答案，时间复杂度 $O(q\cdot \sqrt n\cdot \log n)$，空间复杂度 $O(n)$。

这一档部分分保证 $n\cdot m\cdot z \le 10^{14}$，再加上 $1 \leq n, m, z \leq 10^6$ 的限制条件与本题极为宽松的时空限制，发现复杂度是可以被接受的。

事实上，只要当 $n$ 较小时，这种做法都能在宽松的时间限制下通过，期望得分 $50$ 分左右。

``` cpp
#include <bits/stdc++.h>
#define N 1000005
#define ll long long
#define pii pair<ll,ll>
#define fi first
#define se second
#define cl(x) ((x-1)*L+1)
#define cr(x) min(n,x*L)
using namespace std;

//fread实现快速读入
char buf[1<<20], *p1, *p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
int rd() { int x=0,c=gc();for(;!isdigit(c);c=gc());for(;isdigit(c);c=gc())x=x*10+(c^48);return x;}

//first:a[i]的值 second:a[i]的下标
pii a[N];
//v:按a排序后的v数组 tg:块标记 s:块后缀和
//注意：v数组的下标与排序后a数组的下标对应！
ll v[N], tg[N], s[N];
int n, m, z, blk[N], oid;
int L = 0;

int main()
{
    n = rd(), m = rd(), z = rd();
    L = sqrt(n);
    for (int i = 1; i <= n; i++) a[i] = {rd(), i};
    for (int i = 1; i <= n; i++) blk[i] = (i - 1) / L + 1;
    for (int i = 1; i <= n; i += L) sort(a+i, a+min(n+1,i+L));//每个块内提前按a[i]排序
    for (int _ = 1; _ <= m+z; _++)
    {
        int op = rd(), x = rd(), y = rd();
        if (op == 1)
        {
            int b = blk[x];
            for (int i = 1; i < b; i++) tg[i] += y;//块标记
            //散块暴力更新v与后缀和
            for (int i = cl(b); i <= cr(b); i++) if (a[i].se <= x) v[i] += y;
            s[cr(b)] = v[cr(b)];
            for (int i = cr(b)-1; i >= cl(b); i--)
                s[i] = s[i+1] + v[i];
        }
        else
        {
            oid++;
            ll sum = 0;
            int b = blk[x];
            for (int i = 1; i < b; i++)
            {
                //二分查找第一个a[i]>=y的位置
                int pos = lower_bound(a+cl(i), a+cr(i)+1, pii{y, 0}) - a;
                //利用后缀和与标记计算贡献
                if (pos <= cr(i)) sum += s[pos] + 1ll * (cr(i) - pos + 1) * tg[i];
            }
            //散块暴力累加答案
            for (int i = cl(b); i <= cr(b); i++)
                if (a[i].fi >= y && a[i].se <= x) sum += v[i] + tg[b];
            cout << sum << '\n';
        }
    }
    return 0;
}
```

## 算法三

上一档部分分的复杂度瓶颈就在于二分查找的 $\log$ 拉低了总复杂度，于是考虑优化这一部分。

空间限制是 $3.81$ GB，我们可以想着在这上面动点手脚，用空间换时间。

我们二分查找查询的是第一个 $a_i\ge d$ 的位置，而 $d$ 是 $10^6$ 范围内的，于是可以提前预处理出来每个块内对于每个 $d$ 的位置，就把这个 $\log$ 给优化掉了。

于是时间和空间复杂度都为 $O(n\sqrt n)$，可以把块长调长一点避免空间爆炸，经过卡常后可以通过。

代码实现和上面类似，只是为了卡常对代码实现上的细节做了更改。

``` cpp
#include <bits/stdc++.h>
#define N 1000005
#define ll long long
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;

// #define gc() getchar()
//fread快读
char buf[1<<20], *p1, *p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
int rd() { int x=0,c=gc();for(;!isdigit(c);c=gc());for(;isdigit(c);c=gc())x=x*10+(c^48);return x;}

//first:a[i]的值 second:a[i]的下标
pii a[N];
//v:原顺序的v数组 tg:块标记 s:块后缀和
ll v[N], tg[N], s[N];
short pos[N][505];//pos[j][i]:第i块中第一个a[i]>=j的位置
int n, m, z, blk[N], cl[N], cr[N], oid;
int tt[N], aa[N];//tt:原顺序的a数组 aa:排序后的a数组下标
int L = 0;

int main()
{
    n = rd(), m = rd(), z = rd();
    L = 2 * pow(n, 0.5);
    for (int i = 1; i <= n; i++) a[i] = {rd(), i}, tt[i] = a[i].fi;
    for (int i = 1; i <= n; i++)
        blk[i] = (i - 1) / L + 1, cl[blk[i]] = (blk[i] - 1) * L + 1, cr[blk[i]] = min(n, blk[i] * L);
    for (int i = 1; i <= n; i += L)
    {
        sort(a+i, a+min(n+1,i+L));//每个块内提前按a[i]排序
        int b = blk[i];
        //预处理pos数组
        for (int j = cl[b]; j <= cr[b]; j++)
            for (int k = (j==cl[b]?1:a[j-1].fi+1); k <= a[j].fi; k++)
                pos[k][b] = j-cl[b];
    }
    for (int i = 1; i <= n; i++) aa[i] = a[i].se;
    for (int _ = 1; _ <= m+z; _++)
    {
        int op = rd(), x = rd(), y = rd();
        if (op == 1)
        {
            int b = blk[x];
            for (int i = 1; i < b; i++) tg[i] += y;//整块打标记
            //散块暴力更新v与后缀和
            for (int i = cl[b]; i <= x; i++) v[i] += y;
            s[cr[b]] = v[aa[cr[b]]];
            for (int i = cr[b]-1; i >= cl[b]; i--)
                s[i] = s[i+1] + v[aa[i]];
        }
        else
        {
            oid++;
            ll sum = 0;
            int b = blk[x];
            for (int i = 1; i < b; i++)
            {
                //找不到就continue
                if (y > a[cr[i]].fi) continue;
                //直接利用预处理的pos数组找到第一个a[i]>=y的位置
                int p = pos[y][i] + cl[i];
                //利用后缀和与标记计算答案
                sum += s[p] + 1ll * (cr[i] - p + 1) * tg[i];
            }
            //散块暴力累加答案
            for (int i = cl[b]; i <= x; i++) if (tt[i] >= y) sum += v[i] + tg[b];
            cout << sum << '\n';
        }
    }
    return 0;
}
```
