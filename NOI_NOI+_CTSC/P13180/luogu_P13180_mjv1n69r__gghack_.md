## 前言

雷霆题目写雷霆高精度的来，作为过来人，强烈建议大家直接复制高精度板子。

## 分析

可以把乘法操作拆出去，让式子变成 $S\times M_{0} + \sum\limits_{a_i>0}a_iM_{i}+\sum\limits_{a_i<0}a_iM_{i}$，其中 $M_i$ 表示第 $i$ 次操作后面的乘法操作的积，这里把除法看成乘以它的倒数。

前面 $S\times M_{0}$ 是定值先不管，考虑到正数放在一起最优秀，负数同理（不放在一起的话完全可以通过调整让它们放在一起，且同时取到最好的乘积），因此可以直接把正负数抽象成一个数。

现在考虑正数后面怎么放乘法操作，首先如果是大于**一**的乘法操作，无脑选上。小于**零**的乘法操作，按照绝对值从大到小一对一对的选直到一对一对的乘积小于一。

现在考虑负数的乘法操作怎么选，无非就是在最大正乘积的基础上加一个负数让整体乘积变成负数，或者选择在最大正乘积的基础上去掉绝对值最小的负数这两种方案。

那这就做完了……吗？实则不然，如果没有小于零的乘法操作，那你所做的就是徒劳了，得再想一个办法去掉负数的贡献。

有乘以零的操作是好办的，直接把负数销毁即可。

对于没有零的操作，你发现我们从始至终都没用过能让数的绝对值缩小的正除法，因此将这个操作纳入考虑范围。

正除法一定是放在一起最优秀，原因同上，因此总共有四种放置模式：`-/+*`、`*-/+`、`+*-/`、`/+\*-`。其余的没有充分利用乘除法，手玩一下容易发现是可以被严格偏序掉的。

复杂度主要是高精度的复杂度，反正能过。

:::success[只展示手搓的主要逻辑]
```cpp
struct Neg {
    ll n, d ;
    bool operator < ( const Neg & o ) const { return n * o.d < o.n * d ; }
} ;
int T , sb ; 
void solve () {
    ll S , A_pos = 0 , A_neg = 0 , C ; 
    cin >> S >> C ; 
    vector < Neg > vec ; bool zero = 0 ; 
    BigInt Mpos = 1 , Mdiv = 1 , Mall_num = 1 , Mall_den = 1 ;
    for ( int i = 1 ; i <= C ; ++ i ) {
        char op ; ll v ; 
        cin >> op >> v ; 
        if ( op == '+' || op == '-' ) {
            if ( op == '-' ) v = - v ;
            ( v > 0 ? A_pos : A_neg ) += v ; 
        }
        if ( op == '*' ) {
            if ( ! v ) { zero = 1 ; continue ; }
            if ( v > 1 ) Mpos = Mpos * v ; 
            Mall_num = Mall_num * v ; 
            if ( v < 0 ) vec.pb ( { v , 1 } ) ; 
        }
        if ( op == '/' ) {
            Mall_den = Mall_den * v ; 
            if ( v < 0 ) vec.pb ( { -1 , -v } ) ; 
            if ( v >= 1 ) Mdiv = Mdiv * v ;  
        }
    } 
    sort ( vec.begin () , vec.end () ) ; 
    Frac mx = { Mpos , 1 } , mn = { 1 , 1 } ; 
    Frac res , constant = Frac { A_pos , 1 } * mx ;
    if ( zero ^ 1 ) constant = constant + Frac { S , 1 } * Frac { Mall_num , Mall_den } ; 
    if ( vec.empty () ^ 1 ) {
        BigInt cur_num = Mpos , cur_den = 1 ; int endpos = 0 ; 
        for ( int i = 0 ; i + 1 < ( int ) vec.size () ; i += 2 ) {
            ll nownum = vec[i].n , nowden = vec[i].d , nxtnum = vec[i + 1].n , nxtden = vec[i + 1].d ; 
            if ( nownum * nxtnum > nowden * nxtden ) mx = mx * Frac { nownum * nxtnum , nowden * nxtden } ; 
            else break ; 
            endpos += 2 ;
        }
        constant = Frac { A_pos , 1 } * mx ; 
        if ( zero ^ 1 ) constant = constant + Frac { S , 1 } * Frac { Mall_num , Mall_den } ; 
        if ( endpos < ( int ) vec.size () ) {
            Frac Pending = { vec[endpos].n , vec[endpos].d } ; 
            if ( endpos && vec[endpos].n * vec[endpos - 1].n >= vec[endpos].d * vec[endpos - 1].d ) 
                res = Frac { A_neg , 1 } * Pending * mx + constant ;
            else if ( endpos && vec[endpos].n * vec[endpos - 1].n < vec[endpos].d * vec[endpos - 1].d )
                res = Frac { A_neg , 1 } * mx * Frac { vec[endpos - 1].d , vec[endpos - 1].n } + constant ; 
            else if ( ! endpos ) 
                res = Frac { A_neg , 1 } * Pending * mx + constant ;
        }
        else res = Frac { A_neg , 1 } * mx * Frac { vec[endpos - 1].d , vec[endpos - 1].n } + constant ; 
        res.reduce () ; 
        return cout << "Case #" << ++ sb << ": " << res.n.str () << " " << res.d.str () << '\n' , void () ; 
    } 
    else { // 司马了正除法还能抵消负数的
        if ( zero ^ 1 ) {
            Frac Sv = Frac { S , 1 } * Frac { Mall_num , Mall_den } ; 
            Frac z1 = Frac { A_pos , 1 } * Frac { Mpos , 1 } + Frac { A_neg , 1 } * Frac { Mpos , Mdiv } ; // -/+x 
            Frac z2 = Frac { A_pos , 1 } + Frac { A_neg , 1 } * Frac { 1 , Mdiv } ; // x-/+
            Frac z3 = Frac { A_pos , 1 } * Frac { Mpos , Mdiv } + Frac { A_neg , 1 } * Frac { 1 , Mdiv } ; // +x-/
            Frac z4 = Frac { A_pos , 1 } * Frac { Mpos , 1 } + Frac { A_neg , 1 } ; // /+*-
            res = max ( { z1 + Sv , z2 + Sv , z3 + Sv , z4 + Sv } ) ; 
        }
        else res = constant ; 
        res.reduce () ; 
        return cout << "Case #" << ++ sb << ": " << res.n.str () << " " << res.d.str () << '\n' , void () ; 
    }
}
```
:::
