## 前言：

太困难了，要不是高乐我还不知道自己有个地方理解错了。

## 分析：

题意相当于给定 $b_{i\in[1,n],j\in[1,m]}$ 对于一个初始空的 $a_{i\in[1,m]}$ 做 $n$ 次操作，每次 $a_j \leftarrow \max{(a_j+b_{i,j},0)}$ 问你最后 $\sum a_i$ 最大是多少。

考虑最后一次让 $a_j$ 归零的位置，记为 $t_j\in[0,n]$。则答案可以写成 $\max\limits_{\pi}\max\limits_{t} \sum\limits_{i=1}^{m}\sum\limits_{j=t_j+1}^{n} v_{\pi_j,i}$，稍微转换下就是 $\max\limits_{\pi}\max\limits_{t} \sum\limits_{i=1}^{n}\sum\limits_{j=1}^{m} v_{\pi_i,j}[t_j<i]$，枚举 $\pi_i$，内层求和变成 $\sum\limits_{i=1}^{n}\sum\limits_{j=1}^{m} v_{i,j}[t_j<\pi^{-1}_i]$。$t_j$ 可以乱取，所以对于特定的一行 $i$，可以塞任意大小的前缀的 $\{v_{i,j}\}$。

枚举 $t_j$ 的排名，则这个前缀按照排名来取（更小的 $t_j$ 先于更大的 $t_j$ 被满足）。显然贪心选择最大就行，时间复杂度 $\mathcal{O}(m!nm)$。

其实这个东西可以构造方案。对于每一行 $i$，考虑它选择的最大的前缀长度是啥，按照这个长度从小到大排序就行，以下是 gemini 画的图可以辅助理解：

![](https://cdn.luogu.com.cn/upload/image_hosting/rj67xkyi.webp)

```cpp
// Happy! Lucky! Dochy!
# include <bits/stdc++.h>
using namespace std ; 
int T , n , m , a[105][10] , ord[10] , sb ; 
void solve () {
    cin >> n >> m , iota ( ord + 1 , ord + m + 1 , 1 ) ; int res = 0 ; 
    for ( int i = 1 ; i <= n ; ++ i ) for ( int j = 1 ; j <= m ; ++ j ) cin >> a[i][j] ; 
    do {    
        int ans = 0 ; 
        for ( int k = 1 ; k <= n ; ++ k ) {
            int mxp = 0 , sm = 0 ; 
            for ( int j = 1 ; j <= m ; ++ j )
                sm += a[k][ord[j]] , mxp = max ( mxp , sm ) ; 
            ans += mxp ; 
        }
        res = max ( res , ans ) ;  
    } while ( next_permutation ( ord + 1 , ord + m + 1 ) ) ; 
    cout << "Case #" << ++ sb << ": " << res << '\n' ; 
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; 
    cin >> T ; while ( T -- ) solve () ; return 0 ;
}
```
