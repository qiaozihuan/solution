## 前言：

原来这道题我写过啊，那我怎么场上还没过，破防。

## 分析：

首先你可以使用类似弗洛伊德的枚举方法枚举最小的点 $k$，然后按照题意模拟，这样是 $O(n^3)$ 的。

你发现枚举两个相邻的点显然是没有优化前途的，那我们考虑只确定一个点 $k$ 能干些什么。

你先把大的点挂在小的点上面，那你可以找到一个与 $k$ 相邻的点 $x$，然后将 $x$ 和除了 $x$ 与 $k$ 相邻的点连边。这里可以不直接连边，而是先统计贡献，再把除了 $x$ 与 $k$ 相邻的点合并到 $x$ 上面，这样子你就实现了上文连边的效果（下次枚举到 $x$ 时会再算一部分贡献）。

容易发现你这么搞，每次都会统计完一对点的贡献，结束时所有贡献都被统计到了，那么这个就是对的。

合并实现方面可以启发式合并，就是把小的集合合并到大的集合，由于只有 $n$ 个点，所以复杂度是 $\mathcal{O(n\log^2n)}$ 的，两个个 $\log$ 分别是找最小点和启发式合并的。

```cpp
# include <bits/stdc++.h>
# define int long long 
using namespace std ;
constexpr int N = 1e5 + 5 ;  
int n , m , cnt ; 
set < int > s[N] ; 
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) , cout.tie ( 0 ) ; 
    cin >> n >> m ; 
    for ( int i = 1;i <= m;++i ) {
        int u , v ; cin >> u >> v ; 
        s[min ( u , v )].insert ( max ( u , v ) ) ; 
    }
    for ( int i = 1;i <= n;++i ) {
        if ( s[i].empty() ) continue ; 
        cnt += s[i].size() ; 
        int x = *s[i].begin() ; 
        if ( s[x].size() < s[i].size() ) swap ( s[x] , s[i] ) ; 
        for ( auto y : s[i] ) s[x].insert ( y ) ; 
        s[x].erase ( i ) , s[x].erase ( x ) ; 
        s[i].clear () ; 
    }
    return cout << cnt , 0 ;
}
```
