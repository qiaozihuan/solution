## 前言：

气死我了，本来是一闪而过一个倒着做的想法的，结果觉得没毛线差别就直接否了，严肃被当成天穹被破军大炮肘飞。

## 分析：

首先你可能会对这个操作找一些优美的刻画，但是你发现屁用没有，转换之后的形式是两个互相指涉的下标进行操作，而且需要二阶差分才能获得一个常数，这基本上已经耗尽了我所有能想到的刻画，并不是很能做。

那你就直接开摆，暴力的考虑，每次就只归位一个数。大手子观察一下发现这个 $S(l,r)$ 可以让 $l$ 跳跃的很远，那你就利用这个做一个类似倍增的东西，从大到小枚举这个区间长度并尝试向后跳，这样子是 $n\log n$ 次操作次数的，也太人机了。

到这里其实我就没什么思路了，于是就开始随机思考，突然有个念头闪过我的脑海：能不能考虑进行 $S^{-1}(l,r)$ 将排列打乱成给定局势？显然考场的我并没有这么想，但是你现在再看看这个东西，其实是很好刻画的，就是后半段和前半段交替归并。

那你现在就有个很好的主意了，将问题倒着做，操作 $(1,2i)$ 可以使 $i\rightarrow 2i$，最后一次操作 $(2i-t+1,t)$ 就可以让 $i\rightarrow t$。

你一看好像还是 $n\log n$ 的，但是不同的是，这个东西后半程跳的比上一个算法快。如果假设数列随机，那么 $[\frac{n}{2},n]$ 下标范围内的数只需要一次操作，$[\frac{n}{4},\frac{n}{2}]$ 内的需要两次，以此类推，操作次数大概就是 $\sum\limits_{i\ge 1} i \times \frac{n}{2^i} = 2n$ 这个量级的。

当然由于实际操作存在一些 $(2i-t+1,t)$ 的操作，这个东西其实是可以被卡的比较多次的，所以你开始先随便操作一下打乱序列就行。

```cpp
# include <bits/stdc++.h>
using namespace std ;
constexpr int N = 3005 ;  
int n , a[N] , cp[N] , tmp[N] , rk[N] ;
vector < pair < int , int > > res ;  
void replace ( int l , int r ) {
    if ( l > r ) return ; 
    res.push_back ( { l , r } ) ; 
    for ( int i = 1 ; i <= n ; ++ i ) tmp[i] = a[i] ; 
    int pl = l ; 
    for ( int i = l + 1 ; i <= r ; i += 2 ) a[i] = tmp[pl ++] ; 
    for ( int i = l ; i <= r ; i += 2 ) a[i] = tmp[pl ++] ; 
    return ; 
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; 
    cin >> n ; for ( int i = 1 ; i <= n ; ++ i ) cin >> cp[i] , rk[cp[i]] = i ; 
    for ( int i = 1 ; i <= n ; ++ i ) a[i] = rk[i] ; 
    random_device rng ;
    mt19937 rnd ( rng () ) ; 
    while ( 1 ) {
        res.clear () ; 
        for ( int i = 1 ; i <= 10 ; ++ i ) {
            int l = rnd () % n + 1 , r = rnd () % n + 1 ; 
            if ( l > r ) swap ( l , r ) ; 
            if ( l == r ) continue ; 
            replace ( l , r ) ; 
        }
        for ( int i = n ; i ; -- i ) {
            if ( a[i] == i ) continue ; 
            int tt = i ; while ( tt > 0 && a[tt] != i ) -- tt ; 
            while ( 2 * tt <= i ) replace ( 1 , 2 * tt ) , tt <<= 1 ; 
            if ( tt < i ) replace ( 2 * tt - i + 1 , i ) ; 
        }
        if ( (int) res.size () < 8848 ) break ; 
    } 
    reverse ( res.begin () , res.end () ) ; 
    cout << (int) res.size () << "\n" ; 
    for ( auto & v : res ) cout << v.first << " " << v.second << '\n' ; 
    return 0 ; 
    // }
}
// 气死了考场上以为这样子倍增和之前的操作次数是一样的
```
