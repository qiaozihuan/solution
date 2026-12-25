首先我们发现一个~~诈骗~~性质，设给出的球总个数为 $n$，其中位置完全不同的个数为 $cnt$，当所有的球按距离间隔为 $1$ 排列(即全部相邻)，且每一组询问的起点和终点分别位于最左侧和最右侧的球上。容易发现此时所需时间最少，且为 $n+\sum_{i=2}^{cnt}i$。而询问时限 $t$ 又不超过 $2 \times 10^5 $，将求和展开后解二次不等式，能求出 $cnt$ 的有解上界约为 $998.5$。因此读入数据后去重，$cnt$ 高于 $1000$ 直接不可以总司令即可。

现在考虑正解是长什么样子的，因为每一个球拿起后不能放下，经过时可以不拿，最终的答案是自己走的每一段路拿了多少球再 $+1$。所以可以得出我们不能带着很多球走远路。进一步地，我们会优先选择两端的球。

那么做法很简单了，设 $f_{2,i,j,2}$ 表示我在选球的第一步优先选了最左边还是最右边的球，经过若干次操作使得仅有区间 $[l,r]$ 之间的球没有被捡，当前我在区间 $[l,r]$ 的哪一个端点，值就是最短时间。

dp 的初始值、转移、统计答案有点长，放到代码里了。


```cpp
const long long INF = 0x3f3f3f3f3f3f3f3f, N = 5e5 + 10, M = N, _N = 2024;
void to_min(ll &x, ll y)
{
    x = min(x, y);
}

ll n, m, q;
ll a[N];
ll cnt = 0;
ll b[M];

ll qz[M];
ll get_sum(ll l, ll r) //求区间中球的个数
{
    if (l > r)
        swap(l, r);
    if (l == 0)
        return qz[r];
    return qz[r] - qz[l - 1];
}

ll f[2][_N][_N][2]; //从全局的最左侧/最右侧开始走，经过若干次操作使得仅有区间l~r之间的球没有被捡，且当前我站在l/r点
signed main()
{
    // freopen("run.in", "r", stdin);
    // freopen("run.out", "w", stdout);
    csf;

    cin >> n >> m;
    f(i, 1, n)
    {
        cin >> a[i];
        b[a[i]]++;
    }
    f(i, 0, m)
    {
        qz[i] = qz[i - 1] + b[i];
        cnt += (bool)b[i];
    }
    cin >> q;

    if (cnt > 1e3)
    {
        while (q--)
            puts("No"); //去重后，若所有的球按距离间隔为1排列(即全部相邻)，且起点终点位于两端的球上，我们能在最短的时间内捡完所有的球，此时最短用时为 (cnt + (2 + 3 +……+ n)) = cnt + (2 + cnt) * (cnt - 1) / 2，而限时的最大值为5e5，解二次不等式可的cnt上限为998.5，即cnt>998.5时一定无解。
        return 0;
    }

    sort(a + 1, a + n + 1);
    unique(a + 1, a + n + 1);
    memset(f, 0x3f, sizeof f);
    f[0][1][cnt][0] = 0;
    f[1][1][cnt][1] = 0;
    for (ll len = cnt; len; len--)
    {
        f(l, 1, cnt)
        {
            ll r = l + len - 1;
            if (r > cnt)
                break;
            ll summ = n - get_sum(a[l], a[r]) + 1;
            to_min(f[0][l][r][0], f[0][l - 1][r][0] + summ * (a[l] - a[l - 1]));
            to_min(f[0][l][r][0], f[0][l][r + 1][1] + summ * (a[r + 1] - a[l]));
            to_min(f[0][l][r][1], f[0][l - 1][r][0] + summ * (a[r] - a[l - 1]));
            to_min(f[0][l][r][1], f[0][l][r + 1][1] + summ * (a[r + 1] - a[r]));

            to_min(f[1][l][r][0], f[1][l - 1][r][0] + summ * (a[l] - a[l - 1]));
            to_min(f[1][l][r][0], f[1][l][r + 1][1] + summ * (a[r + 1] - a[l]));
            to_min(f[1][l][r][1], f[1][l - 1][r][0] + summ * (a[r] - a[l - 1]));
            to_min(f[1][l][r][1], f[1][l][r + 1][1] + summ * (a[r + 1] - a[r]));
        }
    }
    a[0] = 0;       //如果没有找到终点左侧的球，那么令这个被找到的假球位置在全场的最左侧
    a[cnt + 1] = m; //如果没有找到终点右侧的球，那么令这个被找到的假球位置在全场的最右侧
    while (q--)
    {
        ll u, v, t, ans = INF;
        cin >> u >> v >> t;
        ll x2 = lower_bound(a + 1, a + cnt + 1, v) - a;                              //终点右侧的球
        ll x1 = x2 - 1;                                                              //终点左侧的球
        to_min(ans, n + abs(u - a[1]) + f[0][x1][x1][0] + (n + 1) * abs(v - a[x1])); //捡起所有的球需要耗费n的时间，走到全局最左侧需要耗费abs(u - a[1])的时间，经过若干次操作需要耗费f[0][x1][x1][0]的时间，带着所有的球走到终点需要耗费(n + 1) * abs(v - a[x1])的时间。
        to_min(ans, n + abs(u - a[1]) + f[0][x2][x2][0] + (n + 1) * abs(v - a[x2]));
        to_min(ans, n + abs(u - a[cnt]) + f[1][x1][x1][0] + (n + 1) * abs(v - a[x1]));
        to_min(ans, n + abs(u - a[cnt]) + f[1][x2][x2][0] + (n + 1) * abs(v - a[x2]));
        if (ans <= t)
            puts("Yes");
        else
            puts("No");
    }
    return 0;
}
```
