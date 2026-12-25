## $\textup{P3778 [APIO2017] 商旅}$

[$\textup{Link}$](https://www.luogu.com.cn/problem/P3778) | [更好体验](https://www.cnblogs.com/Fall-wendywan/p/23565026) | $\textup{Tag: }$图论&分数规划。

---

## $\textup{Description}$

给定带权任意图，每个点 $2K$ 个权值代表 $K$ 种物品在这里的买入价格和卖出价格。

求图中所有环里 $\large\lfloor\frac{\textup{买卖收益}}{\textup{行走时间}}\rfloor$（效率）的最大值。

---

## $\textup{Solution}$

$\textup{Step1}$：观察数据范围，考虑转化哪些有贡献的物品？

> 欸欸，数据范围很小哎！于是发现可以暴力枚举点对和品种，计算它们之间最优买卖的方式可以赚多少。
>
> 定义 $cnt_{i, j}$ 表示点 $i$ 买点 $j$ 卖的最大收益，注意这里暂时不计算多次买卖的收益。

$\textup{Step2}$：观察答案形式，考虑如何计算最优答案？

> 用二分来分数规划。
>
> 设每次二分出来的值为 $r$，那么令 $w_{i,j}$ 表示 $cnt_{i,j} - r \cdot dis_{i,j}$。
>
> 值如果是正的，说明有某个环是可以达到这个效率的，即该效率满足条件。

$\textup{Step3}$：实现与细节。

> 首先是预处理出最短路以及 $cnt$，这个直接 $\operatorname{Floyd}$ 即可。
>
> $\color{#ff0000}{\textup{有趣的是，Floyd 要写 kij 喵}}$。
>
> 二分上界即买入价最大的位置，也就是 $10^9$。
>
> 时间复杂度：$O(N^3 \log S)$。

## $\textup{Code}$

[$\textup{Submission.}$](https://www.luogu.com.cn/record/308183705)

```cpp
int N, M, K;
int b[MAXN][MAXN], s[MAXN][MAXN], cnt[MAXN][MAXN], dis[MAXN][MAXN], w[MAXN][MAXN];

bool chk( int x ){
    for( int i = 1; i <= N; i ++ )
        for( int j = 1; j <= N; j ++ ){
            if( i == j || dis[i][j] == inf ) w[i][j] = -inf;
            else w[i][j] = cnt[i][j] - x * dis[i][j];
        }
    for( int k = 1; k <= N; k ++ ) for( int i = 1; i <= N; i ++ ) for( int j = 1; j <= N; j ++ )
        w[i][j] = max( w[i][k] + w[k][j], w[i][j] );
    for( int i = 1; i <= N; i ++ ) if( w[i][i] >= 0 ) return 1;
    return 0;
}

void slove(){
    cin >> N >> M >> K;
    for( int i = 1; i <= N; i ++ ) 
        for( int j = 1; j <= K; j ++ )
        cin >> b[i][j] >> s[i][j];
    for( int i = 1; i <= N; i ++ ) for( int j = 1; j <= N; j ++ ) for( int k = 1; k <= K; k ++ )
        if( b[i][k] != -1 && s[j][k] != -1 ) cnt[i][j] = max( cnt[i][j], s[j][k] - b[i][k] );
    
    memset( dis, 0x3f, sizeof dis );
    for( int i = 1; i <= M; i ++ ){
        int v, w, t;
        cin >> v >> w >> t;
        dis[v][w] = t;
    }
    for( int i = 1; i <= N; i ++ ) dis[i][i] = 0;
    
    for( int k = 1; k <= N; k ++ ) for( int i = 1; i <= N; i ++ ) for( int j = 1; j <= N; j ++ )
        dis[i][j] = min( dis[i][k] + dis[k][j], dis[i][j] );
    
    int l = 0, r = 1e9, ans = 0;
    while( l <= r ){
        int mid = ( l + r ) >> 1;
        if( chk( mid ) ) ans = mid, l = mid + 1;
        else r = mid - 1;
    }
    cout << ans;
}
```

---

## $\textup{Last}$

审核管理员辛苦了，如果您有所疑惑或我有所错漏，请您在评论区指出或[找我](https://www.luogu.com.cn/chat?uid=1357680)，我会一定解答并且修改本题解。

如果您觉得本文写的还不错，那可以留个赞吗？

谢谢你看到这里~
