## 前言：

这种题写了一天也是有了，关键是之前联考有一个特别像的题目也是这个套路，几乎一模一样。只能说理解能力太差了，开始绕了很多路，后面在对偶的部分看了题解才想到可以做一遍对偶变换。而且只有这一步没想到...

## 分析：

首先考虑一个点 $(i,j)$ 对他右下的点 $(x,y)$ 的贡献。由于两个维度是正交的因此我们先考虑一维的情况。设 $cnt_{k,x}$ 表示 $k$ 次操作之后 $x$ 位置贡献次数（这里没有模二），则 $cnt_{k,x}=cnt_{k-1,x}+cnt_{k,x-1}$。稍加思索发现这个就是格路计数的意思，只不过 $k$ 第一次转移不能取 $k-1$ 就是了，所以说一维答案就是 ${k-1+x-i}\choose {k-1}$，二维同理。

接下来将 $x-i$，$y-j$ 换元为 $d_x$，$d_y$。也就是 ${ {k-1+d_x}\choose {k-1} } { {k-1+d_y}\choose {k-1} }$，这个东西在模二意义下用卢卡斯定理转换一下就是 $(k-1)\subseteq k-1+d_x$ 且 $(k-1)\subseteq k-1+d_y$。同时去掉 $k-1$ 的部分就可知道 $(k-1)\cap d_x = \varnothing$，$(k-1)\cap d_y = \varnothing$。显然 $k$ 只有低十二位有用，先把高位扔掉。

这个东西感觉就很能做，所以我们令一个状态 $f_{M,i,j}$ 表示 $k-1=M$ 时，$(i,j)$ 处的贡献。

依旧先扔掉一维，写出 $f_{M,x}$ 原型，其实就是 $f_{M,x}=\bigoplus\limits_{\substack{0\leq d\leq x \\ d \cap M=\varnothing}} f_{0,x-d}$。考虑从 $M' = M \setminus\{\operatorname{lowbit}(M)\}$ 转移（即去掉一位，为了方便选择 $\operatorname{lowbit}(M)$），也就是 $f_{M,x}=f_{M',x}\oplus f_{M,x-\operatorname{lowbit}(M)}$。含义就是在 $i\cap M'=\varnothing$ 时，$i\cap M=\varnothing$ 或 $i\cap M=\operatorname{lowbit}(M)$。去掉 $\operatorname{lowbit}(M)$ 则让 $i=\operatorname{lowbit}(M)+i'$，将 $\operatorname{lowbit}(M)$ 放置在 $x$ 中计算，转而枚举 $i'$。

则二维的也很好推，令 $d=\operatorname{lowbit}(M)$ 即有 $f_{M,x,y}=f_{M',x,y}\oplus f_{M,x-d,y}\oplus f_{M,x,y-d}\oplus f_{M,x-d,y-d}$。

考虑把 $M$ 的项放到一起，则转移其实就相当于给 $M'$ 加一个位。直接用 ```bitset``` 维护是可以拿到六十五分的。注意一下转移顺序。

::::info[65pts]
```cpp
# include <bits/stdc++.h>
# define pb push_back
using namespace std ; 
constexpr int N = 4e3 + 5 ; 
vector < pair < int , int > > vec ; 
int nn ;
bool mp[N][N] ; 
bitset < 1005 > dp[1025][1005] ; 
bool vis[N] ; 
std::vector<bool> query(std::vector<std::array<int,3>> ask) ; 
void init(std::vector<std::vector<bool>> F, int n) {
    for ( int i = 0 ; i < n ; ++ i ) for ( int j = 0 ; j < n ; ++ j ) 
        mp[i][j] = F[i][j] , dp[1023][i][j] = F[i][j] ; 
    for ( int k = 1024 ; k ; -- k ) {
        for ( int bit = 0 ; bit < 10 ; ++ bit ) { 
            int d = (1ll << bit) ; 
            if ( k >> bit & 1 ^ 1 ) continue ; 
            if ( vis[k ^ d] ) continue ; 
            vis[k ^ d] = 1 ; 
            for ( int i = 0 ; i < n ; ++ i ) {
                dp[k ^ d][i] = dp[k][i] ; 
                if ( i >= d ) dp[k ^ d][i] = dp[k ^ d][i] ^ dp[k][i - d] ;
                dp[k ^ d][i] = dp[k ^ d][i] ^ ( dp[k][i] << d ) ; 
                if ( i >= d ) dp[k ^ d][i] = dp[k ^ d][i] ^ ( dp[k][i - d] << d ) ; 
            } 
        }
    } 
} 
std :: vector < bool > query ( std :: vector < std :: array < int , 3 > > ask ) {
	vector < bool > qq ;
    for ( auto now : ask ) {
        int k = now[0] , x = now[1] , y = now[2] ; 
        if ( k == 0 ) { qq.pb ( mp[x][y] ) ; continue ; } 
        k = (k - 1) & 1023ll ; 
        qq.pb ( dp[k][x][y] ) ; 
    }       
	return qq ; 
}
/*
4 1 0
0100
1110
0101
1010
2 3 2 
*/
```
::::

考虑优化，发现可以折半搜索平衡预处理和查询复杂度，但是如果按照这种自顶向下的转移会导致复杂度没法平衡。我们取反 $k$，将问题对偶，则加一个位就变成删一个位，还是可以 ```bitset``` 维护。预处理阶段我们从处理全部的位转向处理低 $B$ 位，查询的折半就很简单。对于高 $B$ 位直接递归计算，把高 $B$ 位递归完就可以直接调用预处理好的低 $B$ 位答案。

时间复杂度是 $\mathcal{O}(\frac{n^22^B}{\omega}+4^{12-B})$ 的。

:::info[AC，注意用c++20]
```cpp
# include <bits/stdc++.h>
# define pb push_back
using namespace std ; 
constexpr int N = 4e3 + 5 , B = 512 ; 
vector < pair < int , int > > vec ; 
int nn ;
bool mp[N][N] ; 
bitset < 4005 > dp[512][4005] ; 
bool vis[N] ; 
std::vector<bool> query(std::vector<std::array<int,3>> ask) ; 
void init(std::vector<std::vector<bool>> F, int n) {
    for ( int i = 0 ; i < n ; ++ i ) for ( int j = 0 ; j < n ; ++ j ) 
        mp[i][j] = F[i][j] , dp[0][i][j] = F[i][j] ; 
    for ( int k = 1 ; k < B ; ++ k ) {
        int d = k & - k ; 
        for ( int i = 0 ; i < n ; ++ i ) {
            dp[k][i] = dp[k ^ d][i] ; 
            if ( i >= d ) dp[k][i] = dp[k][i] ^ dp[k ^ d][i - d] ; 
            dp[k][i] = dp[k][i] ^ ( dp[k ^ d][i] << d ) ; 
            if ( i >= d ) dp[k][i] = dp[k][i] ^ ( dp[k ^ d][i - d] << d ) ;
        }
    }
} 
int dfs ( int kh , int x , int y , int kl ) {
    if ( x < 0 || y < 0 ) return 0 ; 
    if ( ! kh ) return dp[kl][x][y] ;
    int d = kh & -kh ; 
    return dfs ( kh ^ d , x , y , kl ) ^ dfs ( kh ^ d , x - d , y , kl ) ^ dfs ( kh ^ d , x , y - d , kl ) ^ dfs ( kh ^ d , x - d , y - d , kl ) ;  
}
std :: vector < bool > query ( std :: vector < std :: array < int , 3 > > ask ) {
	vector < bool > qq ;
    for ( auto now : ask ) {
        int k = now[0] , x = now[1] , y = now[2] ; 
        if ( k == 0 ) { qq.pb ( mp[x][y] ) ; continue ; } 
        k = ~(k - 1) & 4095ll ; 
        int kl = k & 511ll , kh = k >> 9 << 9 ; 
        qq.pb ( dfs ( kh , x , y , kl ) ) ; 
    }        
	return qq ; 
}
/*
4 1 0
0100
1110
0101
1010
2 3 2 
*/
// 他妈的我从加一个数变成删一个数，然后把原来1的位置变成0就行
```
:::
