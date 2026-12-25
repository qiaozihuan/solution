## 问候

滚木礌石。这代价预处理太史了。

## 析

我们先王钦石分治去掉 $k$ 的限制。

然后考虑 $cost_i$ 表示 $i$ 承接 $i + 1$ 的落雪，贡献多少接雪量（不包括稳定树木的惩戒值）。考虑 $c0st_i$ 表示 $i$ 承接 $i - 1$ 的落雪，贡献多少接雪量（不包括稳定树木的惩戒值）。

这个怎么做呢？我们考虑对于每一棵承接树，枚举她的从下往上的前缀最长（带符号，但是以承接方向为正）树枝，然后对于被承接树高度介于当前枚举树枝（不含）与下一根前缀最长树枝（含）的所有树枝处理接雪量（掉到当前枚举接雪枝或等效于掉到当前枚举接雪枝上）。然后有点石。

看图解。

![](https://cdn.luogu.com.cn/upload/image_hosting/x9uzuutu.webp)

定义 $f_{i ,0/1}$ 表示到了 $i$ 这棵树，固定否，最大的落雪存留量（包括接雪量，直接固定保有量，稳定树木的惩戒值）。

转移：

$$
f_{i ,0} = \max (f_{i - 1 ,0} ,f_{i - 1 ,1} + cost_{i - 1})\\

f_{i ,1} = \max (f_{i - 1 ,0} + c0st_{i} ,f_{i - 1 ,1}) + sum_i - punish
$$

其中 $sum_i$ 表示一棵树的直接固定保有量，$punish$ 表示当前稳定树木的惩戒值。

## 码

::::info[Code.]
```cpp
#include<bits/stdc++.h>
#define int long long
#define y1 qht_yjx
#define hash ZhaoAk
#define maxn 100005
#define endl "\n"
#define nullptr 0
#define rep(i ,a ,b) for (int i = a ;i <= b ;i ++)
#define per(i ,a ,b) for (int i = b ;i >= a ;i --)
#define vt vector
#define pb push_back
#define pii pair <int ,int>
#define I ios :: sync_with_stdio (nullptr);
#define AK cin.tie (nullptr);
#define CSP cout.tie (nullptr);


using namespace std;


int n ,k ,ps[maxn] ,s[maxn] ,f[maxn][2] ,g[maxn][2] ,cost[maxn] ,cost_[maxn] ,sum[maxn] ,ans;


vt <pii > b[maxn];


void chkmin (int &x ,int y)
{
    x = min (x ,y);
    return ;
}


void chkmax (int &x ,int y)
{
    x = max (x ,y);
    return ;
}


bool ck (int punish)
{
    memset (f ,- 127 ,sizeof f);
    memset (g ,- 127 ,sizeof g);
    f[0][0] = g[0][0] = 0;
    rep (i ,1 ,n)
    {
        if (f[i - 1][0] >= f[i - 1][1] + cost_[i])
            f[i][0] = f[i - 1][0] ,chkmax (g[i][0] ,g[i - 1][0]);
        if (f[i - 1][0] <= f[i - 1][1] + cost_[i])
            f[i][0] = f[i - 1][1] + cost_[i] ,chkmax (g[i][0] ,g[i - 1][1]);
        if (f[i - 1][0] + sum[i] + cost[i - 1] >= f[i - 1][1] + sum[i])
            f[i][1] = f[i - 1][0] + sum[i] + cost[i - 1] ,chkmax (g[i][1] ,g[i - 1][0]);
        if (f[i - 1][0] + sum[i] + cost[i - 1] <= f[i - 1][1] + sum[i])
            f[i][1] = f[i - 1][1] + sum[i] ,chkmax (g[i][1] ,g[i - 1][1]);
        f[i][1] -= punish ,g[i][1] ++;
    }
    
    int yz = - 1e16;
    if (f[n][0] >= f[n][1])
        ans = f[n][0] ,chkmax (yz ,g[n][0]);
    if (f[n][0] <= f[n][1])
        ans = f[n][1] ,chkmax (yz ,g[n][1]);

    return (yz >= k);
}


void QinshiWang ()
{
    int pos = 0;
    per (i ,0 ,55)
        if (ck (pos + (1ll << i)))
            pos += (1ll << i);

    ck (pos);
    cout << ans + k * pos << endl;

    return ;
}


void ycl ()
{
    rep (i ,1 ,n - 1)
    {
        int pos = s[i + 1] ,mxm = 0 ,res = 0;
        per (j ,1 ,s[i])
        {
            while (pos && b[i + 1][pos].first < b[i][j].first)
            {
                if (b[i + 1][pos].second < 0)
                    mxm = max (mxm ,- b[i + 1][pos].second);
                pos --;
            }
            if (b[i][j].second > 0)
                res += max (0ll ,b[i][j].second + mxm - ps[i + 1] + ps[i] + 1);
        }
        cost[i] = res;
    }
    rep (i ,2 ,n)
    {
        int pos = s[i - 1] ,mxm = 0 ,res = 0;
        per (j ,1 ,s[i])
        {
            while (pos && b[i - 1][pos].first < b[i][j].first)
            {
                if (b[i - 1][pos].second > 0)
                    mxm = max (mxm ,b[i - 1][pos].second);
                pos --;
            }
            if (b[i][j].second < 0)
                res += max (0ll ,- b[i][j].second + mxm - ps[i] + ps[i - 1] + 1);
        }
        cost_[i] = res;
    }
    rep (i ,1 ,n)
        for (pii x : b[i])
            sum[i] += abs (x.second);
    
    return ;
}


signed main()
{
	I AK CSP

    cin >> n >> k;
    rep (i ,1 ,n)
        cin >> ps[i];
    rep (i ,1 ,n)
        cin >> s[i];
    rep (i ,1 ,n)
    {
        b[i].push_back ({0ll ,0ll});
        rep (j ,1 ,s[i])
        {
            int x;
            cin >> x;
            b[i].push_back ({x ,0ll});
        }
        rep (j ,1 ,s[i])
        {
            int x;
            cin >> x;
            b[i][j].second = x;
        }
    }
    rep (i ,1 ,n)
        sort (b[i].begin () + 1 ,b[i].end () ,greater <pii > ());

    ycl ();

    QinshiWang ();
        
	return !!!!! ("ShZhao" && "SHzhao");
}
//Code by Lyyq.
//wage.



```

::::
