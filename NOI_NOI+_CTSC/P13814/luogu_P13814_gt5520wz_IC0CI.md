# 题面分析

先把题意转换一下。

给出一个序列 $a$。

每次询问给出一个区间 $[l,r]$，要求最大化一个数 $x$ 使在 $a_i \leftarrow a_i - x$ 的情况下对该区间求得的前缀和数组中全部非负。

于是我非常自然地维护一个前缀和，再用线段树维护前缀和最小值，噼里啪啦写完发现在求最小值的情况下维护不了区间加等差数列。

回头再看一下，发现一个东西：前面每天的多余可以给到后面。

于是转换一下，变成下图这个东西。

![666](https://s21.ax1x.com/2025/08/25/pVyZu6g.png)

结合这个图就可以发现区间内可能是最小值的一定在这样一个图的下凸包上（不包括原点）。

于是我们线段树维护这个下凸包，每次查 $[l,r]$ 的时候二分找到以下标 $l - 1$ 的点为原点凸包上与该点连线斜率最小的点 $pos$ 判断 $a_{pos} - a_{l - 1}$ 是不是非负。

## 关于具体实现

注意除法精度问题。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pii pair<int,int>

int rd()
{
    int x = 0,w = 1;
    char ch = 0;
    while(ch < '0' || ch > '9')
    {
        if(ch == '-') w = -1;
        ch = getchar();
    }
    while(ch >= '0' && ch <= '9')
    {
        x = x * 10 + (ch - '0');
        ch = getchar();
    }
    return x * w;
}

const int N = 2e5 + 5;
int n,m;
int a[N],s[N];

#define ls (p << 1)
#define rs (ls | 1)
#define mid ((pl + pr) >> 1)

vector<pii> t[N << 2];

void build(int p,int pl,int pr)
{
    if(pl == pr) return (void)(t[p].push_back({s[pl],pl}));
    build(ls,pl,mid);
    build(rs,mid + 1,pr);
    t[p] = t[ls];
    for(auto v : t[rs])
    {
        while(t[p].size() >= 2)
        {
            if((__int128)(v.first - t[p][t[p].size() - 1].first) * (__int128)(v.second - t[p][t[p].size() - 2].second) <= (__int128)(v.first - t[p][t[p].size() - 2].first) * (__int128)(v.second - t[p][t[p].size() - 1].second)) t[p].pop_back();
            else break;
        }
        t[p].push_back(v);
    }
}

int check(vector<pii> &vec,int x)
{
    int pl = 0,pr = vec.size() - 1,pos = 0;
    while(pl <= pr)
    {
        if(mid == 0)
        {
            pos = 0,pl = 1;
            continue;
        }
        if((__int128)(vec[mid].first - s[x - 1]) * (__int128)(vec[mid - 1].second - x + 1) <= (__int128)(vec[mid - 1].first - s[x - 1]) * (__int128)(vec[mid].second - x + 1)) pos = mid,pl = mid + 1;
        else pr = mid - 1;
    }
    if(vec[pos].first - s[x - 1] >= 0) return (vec[pos].first - s[x - 1]) / (vec[pos].second - x + 1);
    else return -1;
}

int qry(int p,int pl,int pr,int l,int r)
{
    if(l <= pl && pr <= r) return check(t[p],l);
    if(r <= mid) return qry(ls,pl,mid,l,r);
    if(l > mid) return qry(rs,mid + 1,pr,l,r);
    return min(qry(ls,pl,mid,l,r),qry(rs,mid + 1,pr,l,r));
}

signed main()
{
    n = rd(),m = rd();
    for(int i = 1;i <= n;i++) a[i] = rd(),s[i] = a[i] + s[i - 1];
    build(1,1,n);
    while(m--)
    {
        int x = rd(),y = x + rd() - 1;
        int ans = qry(1,1,n,x,y);
        if(ans >= 0) cout << ans << '\n';
        else cout << "stay with parents" << '\n';
    }
    return 0;
}
```
