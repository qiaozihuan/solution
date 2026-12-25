# $\textup{[ATjoisc2018c] テント (Tents)}$ 

半年前的题，今天才发现双倍，搬了。

[$\textup{Luogu}$](https://www.luogu.com.cn/problem/AT_joisc2018_c) | [$\textup{Atcoder}$](https://atcoder.jp/contests/joisc2018/submit?taskScreenName=joisc2018_c)

知识点：dp，组合数学。

# $\textup{\textup{Solution}}$

首先，有一个显然的性质：同一行或一列不能有三个字母。

因为如果有大于两个字母，两两成对，必定会有一个字母不满足条件 $2$ 和 $3$。

那么我们一行只有三种情况：不放，放一个，放两个。

考虑 dp。

设置状态 $dp_{i, j}$ 表示 $i$ 行 $j$ 列的矩阵方案。

**注意**，此处是任意矩阵，要与前 $i$ 行前 $j$ 列区分开。

容易发现，没有字母不需转移，因为我们是任意的矩阵。

1. 当第 $i$ 行有 $1$ 个字母时，我们有两种情况。分别是同一列已经有字母，与没有，容易得出转移。

$$dp_{i, j} = \begin{cases} dp_{i - 2, j - 1} \times ( i - 1 ) \times j\\dp_{i - 1, j - 1} \times j \times 4 \end{cases}$$
  

2. 当第 $i$ 行有 $2$ 个字母时，有
  
$$dp_{i, j} = dp_{i - 1, j - 2} \times C_{j} ^ 2$$
  

答案：

$$ans = \sum_{i = 1} ^ n \sum_{j = 1} ^ m dp_{i, j} \times C_n^i \times C_m^j$$

初始化：

$$dp_{0, 0} = 1$$

需要注意常数的处理，取模哦。

---

# $\textup{\textup {Code}}$

```cpp
int H, W;
int dp[MAXN][MAXN];//dp[i][j]表示i行j列的矩阵方案
int jc[MAXN], inv[MAXN];
void pre(){
    jc[0] = jc[1] = inv[0] = inv[1] = 1;//初始化
    for( int i = 2; i < MAXN; i ++ ){
        jc[i] = 1LL * jc[i - 1] * i % MOD;
        inv[i] = 1LL * ( MOD - MOD / i ) * inv[MOD % i] % MOD;
    }
    for( int i = 1; i <= MAXN; i ++ ) inv[i] = 1LL * inv[i - 1] * inv[i] % MOD;
}
int c( int a, int b ){
    if( a < b ) return 1;
    if( a < 0 || b < 0 ) return 1;
    return 1LL * jc[a] * inv[b] % MOD * inv[a - b] % MOD;
}
//求组合数（逆元）
signed main(){
    pre();
    cin >> H >> W;
    dp[0][0] = 1;//初始化
    for( int i = 1; i <= H; i ++ ){
        for( int j = 1; j <= W; j ++ ){
            //1.第i行有1个字母
            if( i >= 2 ) dp[i][j] += dp[i - 2][j - 1] * ( i - 1 ) * j;
            dp[i][j] %= MOD;
            dp[i][j] += dp[i - 1][j - 1] * 4 * j;
            dp[i][j] %= MOD;
            //2.第i行有2个帐篷
            if( j >= 2 ) dp[i][j] += dp[i - 1][j - 2] * c( j, 2 );
            dp[i][j] %= MOD;
        }
    }
    int ans = 0;
    for( int i = 1; i <= H; i ++ )
        for( int j = 1; j <= W; j ++ )
            ans = ( ans + dp[i][j] % MOD * c( H, i ) % MOD * c( W, j ) % MOD ) % MOD;//求出答案
    cout << ans % MOD;
    return 0;
}
```

---

# $\textup{\textup {Last}}$

审核管理员辛苦了，如果您有什么看不懂、~~我太弱了所以~~讲错了的地方，请您在评论区指出或[找我](https://www.luogu.com.cn/chat?uid=1357680)，我会一定解答并且修改本题解。

如果您觉得本文写的还不错，那可以留个赞吗?

QWQ。

谢谢你看到这里~
