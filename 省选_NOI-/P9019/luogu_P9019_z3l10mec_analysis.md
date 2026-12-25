模拟赛题目，奇奇怪怪的大无语题目又增加了。

我们分点实现。

## Inputs $2-3$

（吐槽一下教练的神奇绑点，把 $2$、$3$、$16$ 绑在一起了）

发现 $O(NQ)$ 可以过。

容易想到一个贪心策略：每步尽可能走更多的拖拉机得到的一定为最短路（仔细看看题就知道了）。

所以处理出每步能到的编号最大的拖拉机。

暴力处理即可。

（我直接想到下个做法了，所以这里没有代码）

## Inputs $4-7$

（考场出现了脑残情况，导致这点也挂了）

一个个跳过于缓慢了，考虑倍增优化。

处理出从 $i$ 点出发走 $2^j$ 步能到的编号最大的拖拉机。

然后就可以很快处理出第一问了。

第二问暴力。

对于特殊拖拉机 $k$，若

$$
dis(i,k) + dis(k,j) = dis(i,j)
$$

则 $k$ 在 $(i,j)$ 最短路上。

## 42pts in Lougu

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, q;
struct qj {
    int l, r, zy;
    qj(int l = 0, int r = 0, int zy = 0) : l(l), r(r), zy(zy) {}
} a[200005];
int ts[200005], cnt, f[200005][20];
int dis(int a, int b) {
    if (a > b)
        return -0x3f3f3f3f;
    if (a == b)
        return 0;
    int k = 0, pos = a;
    for (int i = 18; i >= 0; i--) {
        if (f[pos][i] < b) {
            pos = f[pos][i];
            k += (1 << i);
        }
    }
    return k + 1;
}
int getfr(int a) {
    int l = 1, r = cnt;
    while (l < r) {
        int mid = (l + r) >> 1;
        if (ts[mid] < a)
            l = mid + 1;
        else
            r = mid;
    }
    return l;
}
signed main() {
    cin >> n >> q;
    int lpos, rpos;
    lpos = rpos = 0;
    for (int i = 1; i <= 2 * n; i++) {
        char x;
        cin >> x;
        if (x == 'L') {
            a[++lpos].l = i;
        } else {
            a[++rpos].r = i;
            a[rpos].zy = lpos;
        }
    }
    for (int i = 1; i <= n; i++) {
        char x;
        cin >> x;
        if (x == '1')
            ts[++cnt] = i;
    }
    for (int i = 1; i <= n; i++) {
        f[i][0] = a[i].zy;
    }
    for (int j = 1; j <= 18; j++) {
        for (int i = 1; i <= n; i++) {
            f[i][j] = f[f[i][j - 1]][j - 1];
        }
    }
    while (q--) {
        int _1, _2;
        cin >> _1 >> _2;
        int aa = dis(_1, _2);
        cout << aa << " ";
        int fr = getfr(_1), tp = 0;
        for (fr; ts[fr] <= _2 && fr <= cnt; fr++) {
            if (dis(_1, ts[fr]) + dis(ts[fr], _2) == aa)
                tp++;
        }
        cout << tp << "\n";
    }
    return 0;
}
```

## All Inputs

接下来要考虑的就是优化第二问的处理。

显然（但其实我没想到），原来慢是在于大量特殊拖拉机都被遍历了，所以我们要分区块完成。

假设从起点 $i$ 出发，可以通过 $L$ 步到达一些特殊拖拉机。

那显然，在这些特殊拖拉机 $k$ 中所有满足

$$
L + dis(k,j) = dis(i,j)
$$

即从 $k$ 出发，走 $dis(i,j) - L$ 步可以到达大于等于 $j$ 的拖拉机。

我们可以维护 $fs_{i,j}$ 表示区间

$$
[1,i],[1,i+1],···,[1,i+2^j]
$$

的特殊拖拉机个数和。

$gs_{i,j}$ 表示区间

$$
[1,j],[1,i-1],···,[1,i-2^j]
$$

的特殊拖拉机个数和。

此外多处理一个 $g$，定义与 $f$ 类似，只是反过来了。

则 $ans = \sum_{j=1}^{18}fs_{x,j}-gs_{x,j}$

然后就没了。

时间复杂度：预处理 $O(N\log N)$，查询 $O(Q\log N)$

【代码】

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,q;
struct qj
{
    int l, r, zy;

    int fzy;

    qj(int l = 0, int r = 0, int zy = 0,int fzy=0) : l(l), r(r), zy(zy),fzy(fzy) {}
} a[200005];
int ts[200005],fts[200005], cnt,f[200005][20];

int g[200005][20],fs[200005][20],gs[200005][20],sum[200005];

int dis(int a,int b)
{
    if(a > b)return -0x3f3f3f3f;
    if(a==b)return 0;
    int k = 0,pos = a;
    for(int i=18;i>=0;i--)
    {
        if(f[pos][i] < b)
        {
            pos = f[pos][i];
            k += (1<<i);
        }
    }
    return k+1;
}
int getfr(int a)
{
    int l = 1,r=cnt;
    while(l < r)
    {
        int mid = (l+r)>>1;
        if(ts[mid] < a)l = mid+1;
        else r = mid;
    }
    return l;
}
signed main()
{
    cin >> n >> q;
    int lpos, rpos;
    lpos = rpos = 0;
    for (int i = 1; i <= 2 * n; i++)
    {
        char x;
        cin >> x;
        if (x == 'L')
        {
            a[++lpos].l = i;
        }
        else
        {
            a[++rpos].r = i;
            a[rpos].zy = lpos;
            if(a[lpos].fzy == 0)a[lpos].fzy = rpos;
        }
    }
    a[1].fzy = 1;sum[0] = 0;
    for(int i=n;i>1;i--)if(a[i-1].fzy == 0)a[i-1].fzy = a[i].fzy;
    
    for (int i = 1; i <= n; i++)
    {
        char x;
        cin >> x;
        if (x == '1')
            ts[++cnt] = i,fts[i]=1;
        sum[i] = sum[i-1] + fts[i];
    }
    for(int i=1;i<=n;i++)
    {
        f[i][0] = a[i].zy;
        
        g[i][0] = a[i].fzy;
        fs[i][0] = sum[a[i].zy];
        gs[i][0] = sum[a[i].fzy-1];
    }
    for(int j=1;j<=18;j++)
    {
        for(int i=1;i<=n;i++)
        {
            f[i][j] = f[f[i][j-1]][j-1];

            fs[i][j] = fs[i][j-1] + fs[f[i][j-1]][j-1];
        }
    }
    for(int j=1;j<=18;j++)
    {
        for(int i=n;i>=1;i--)
        {
            g[i][j] = g[g[i][j-1]][j-1];
            gs[i][j] = gs[i][j-1] + gs[g[i][j-1]][j-1];
        }
    }

    while(q--)
    {
        int _1,_2;
        cin>>_1>>_2;
        int aa = dis(_1,_2),tp=fts[_1] + fts[_2];
        cout<<aa<<" ";
        // int fr = getfr(_1),tp=0;
        // for(fr;ts[fr]<=_2 && fr <= cnt;fr++)
        // {
        //     if(dis(_1,ts[fr]) + dis(ts[fr],_2) == aa)tp++;
        // }
        for (int i=18;i>=0;--i)
            if ((aa-1)&(1<<i)) tp+=fs[_1][i],_1=f[_1][i];
        for (int i=18;i>=0;--i)
            if ((aa-1)&(1<<i)) tp-=gs[_2][i],_2=g[_2][i];
        cout<<tp<<"\n";
    }
    return 0;
}
```
