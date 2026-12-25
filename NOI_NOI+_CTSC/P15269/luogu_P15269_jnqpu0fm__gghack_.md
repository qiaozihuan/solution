## 前言：

做这个题纯粹是因为题目名字（），部分思路参考了其他的题解，就作为给自己的思路梳理写在这里吧。

## 分析：

首先观察样例发现形如 ``` x x x x ..... p q p q x x x ..... x x x ``` 的序列可能比较优秀，于是我们考虑证明一下：

首先对于一种四元组互相包含的情况，也就是 ```x x x x p q x ... a b a b x ... p q x x x ``` 的情况肯定是不优的，因为最左边一串 ```x x x``` 和最右边一串直接没用了。所以不可能会有包含的情况。

去掉包含的情况之后，我们得到一系列四元组覆盖的区间 $[l_i,r_i]$（覆盖的区间指的是最左侧的位置下标和最右侧的位置下标），假设有 $k$ 个。为了方便不妨令 $l_0=0，r_{k+1}=n+1$，并将得到的区间按照 $l_i$ 排序，则我们的贡献实际上就是 $\sum\limits_{i=1}^{k}(l_i-l_{i-1})(r_{i+1}-r_i)$。

将 $(l_{i-1},r_i)$ 视为平面上的一个点，求和视为长方形面积，则图像大概长成这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/ig6ro3o2.webp)

其中 $A,B,F$ 是我们将 $(l_{i-1},r_i)$ 放上去形成的点。

注意看，把 $B$ 删掉之后，新的矩形面积多了左上角和右下角那一块，显然更优了，也就是说你这样子反复去除一个点直到剩下一个点是最优秀的。一个点的情况使用基本不等式放缩：设左边存在 $a-1$ 个不重要的位置，右边 $b-1$ 个，则 $ab=k$，$2\sqrt{ab}=2\sqrt{k}\leq a+b \leq n-2$，当且仅当 $a=b$ 取等。也就是在 $k=a^2$ 的时候，我们按照上面的构造放置就是最优的。

拓展一下，在 $k=a(a+1)$ 时刻，如果使用上面的构造只会加一个点，然后我们又证明了 $k=a^2$ 的时候上述构造是最优秀的，所以 $k>a^2$ 一定要加一个点。因此 $k=a(a+1)$ 的时刻也是同理使用上面的构造就行。

将 $k$ 的取值按照 $a^2,a(a+1)$ 来切分，可以将 $k$ 归类为 $k=a^2-b$ 或者 $k=a(a+1)-b$ 的形式，其中第一种形式 $b<a$，第二种 $b\leq a$。（因为 $a(a+1)-a^2=a=b_{\max}$，并且端点不计，所以第一种情况 $b<a$。第二种同理。）

对于上面两种情况，我们只需要把刚刚那个构造改进一下，去掉 $b$ 个子段，整个题目就完成了。分析一下，不妨钦定去掉的子段全部挨着边界，则可以给出构造 ```x y x x ... p q p q x x .... x y y ... y```。
其中右侧末尾的 ```y``` 个数就是 $b$。根据上面说明，不难发现这个是满足要求的，最小长度的合法序列。

注意 $k \leq 7$ 的时候放不出来左侧的 ```x y x```，对于 $k\leq 7$ 特判一下，自己手玩就做完了。

```cpp
# include <bits/stdc++.h>
# define int long long 
using namespace std ;
int D , T , k ; 
void solve () {
    cin >> k ; 
    if ( k <= 7 ) {
        if ( k == 1 ) return cout << "4\n2 3 2 3\n" , void () ; 
        if ( k == 2 ) return cout << "5\n1 2 3 2 3\n" , void () ; 
        if ( k == 3 ) return cout << "6\n1 2 1 2 1 2\n" , void () ; 
        if ( k == 4 ) return cout << "6\n1 2 3 2 3 1\n" , void () ; 
        if ( k == 5 ) return cout << "7\n3 1 2 3 2 3 1\n" , void () ; 
        if ( k == 6 ) return cout << "7\n1 1 2 3 2 3 1\n" , void () ; 
        if ( k == 7 ) return cout << "8\n1 4 1 2 3 2 3 4\n" , void () ; 
    }
    int a0 = 0 , a1 = 0 ; 
    for ( ; a0 * a0 < k ; ++ a0 ) ;
    for ( ; a1 * (a1 + 1) < k ; ++ a1 ) ; 
    if ( a0 > a1 ) {
        cout << ( a1 - 1 ) + a1 + 4 << '\n' ; 
        cout << "3 4 " ; 
        for ( int i = 3 ; i < a1 ; ++ i ) cout << "3 " ; 
        cout << "1 2 1 2 " ;
        for ( int i = 1 ; i <= a1 - ( ( a1 + 1 ) * a1 - k ) ; ++ i ) 
            cout << "3 " ;
        for ( int i = 1 ; i <= a1 * ( a1 + 1 ) - k ; ++ i ) cout << "4 " ; 
        cout << '\n' ;
    } 
    else {
        cout << ( a0 - 1 ) + ( a0 - 1 ) + 4 << '\n' ; 
        cout << "3 4 " ; 
        for ( int i = 3 ; i < a0 ; ++ i ) cout << "3 " ; 
        cout << "1 2 1 2 " ; 
        for ( int i = 1 ; i <= a0 - 1 - ( a0 * a0 - k ) ; ++ i ) cout << "3 " ; 
        for ( int i = 1 ; i <= ( a0 * a0 - k ) ; ++ i ) cout << "4 " ; 
        cout << '\n' ; 
    }
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; 
    cin >> D >> T ; 
    while ( T-- ) solve () ; 
    return 0 ; 
}
```
