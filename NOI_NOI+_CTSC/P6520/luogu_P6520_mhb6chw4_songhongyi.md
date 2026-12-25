考虑二分，可惜没有好用的单调性，考虑枚举 $t$。

考虑 $t$ 已知时怎么做。我们联想到一个熟知的结论，即两个形如 $\min\left(c,\max\left(b,x+a\right)\right)$ 的函数的复合仍为此形式。证明如下：

设 $f(x) = \min(c_1, \max(b_1, x + a_1))$，$ g(x) = \min(c_2, \max(b_2, x + a_2))$。

那么我们可以推式子：
$$
\begin{aligned}g(f(x)) &= \min(c_2, \max(b_2, \min(c_1, \max(b_1, x + a_1)) + a_2))\\&= \min(c_2, \max(b_2, \min(c_1 + a_2, \max(b_1 + a_2, x + a_1 + a_2))))\\&= \min(\max(b_2, \min(c_2, c_1 + a_2)), \max(\min(c_2,\max(b_2,b_1+a_2)), x + (a_1 + a_2))),\\\end{aligned}
$$
（证明誊抄自 ABC196 E 题解）

我们发现题目中的两种操作，分别对应了 $x \gets \min (V_{\max},x+1)$ 与 $x \gets \max (0,x-1)$ 都符合上面的形式。因此我们通过维护 $a,b,c$ 三个参数就可以得出操作序列对应的函数。得到最终函数形式后，不难判断是否有解且得出 $V_1$。复杂度 $O(n)$。

这样我们至少能够判断 `infinity` 的情况了。这种情况当且仅当执行所有操作可以达到 $V_2$。因而将所有操作表示成的函数依次符合，如果此时 $V_2$ 在值域内就是 `infinity`。

这个过程显然不好做到更快了，那么再套上枚举的复杂度就到 $O(n^2)$ 了。但我们发现一个性质，即一个操作是否进行是与 $t$ 单调的。也就是说，在 $t$ 递增时，每个操作只会加入一次。通过线段树维护一次函数的方式维护加入操作并统计答案，即可在 $O(n \log n)$ 的复杂度内完成此题。（可以认为不执行的操作是一个 $a=0,b=0,c=V_{\max}$ 的操作）。

Hint：按照题意，第一次操作没有用，小心踩坑。

实现细节见代码：

```cpp
//
// Problem: P6520 [CEOI2010 day2] mp3player
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P6520
// Memory Limit: 256 MB
// Time Limit: 500000 ms

#include <iostream>
#include <queue>
#include <vector>
#define lson x * 2
#define rson x * 2 + 1
using namespace std;
struct Node
{
    int a, b, c;
    Node() {}
    Node( int a, int b, int c )
    {
        this->a = a;
        this->b = b;
        this->c = c;
    }
    int calc( int val )
    {
        return min( c, max( b, val + a ) );
    }
} tree[ 400010 ];
Node merge( Node x, Node y )
{
    Node res;
    res.a = x.a + y.a;
    res.b = min( y.c, max( y.b, x.b + y.a ) );
    res.c = max( y.b, min( y.c, x.c + y.a ) );
    return res;
}
int val[ 100010 ], vmax;
void build( int x, int l, int r )
{
    if ( l == r )
    {
        tree[ x ] = Node( val[ l ], 0, vmax );
        return;
    }
    int mid = ( l + r ) / 2;
    build( lson, l, mid );
    build( rson, mid + 1, r );
    tree[ x ] = merge( tree[ lson ], tree[ rson ] );
}
void modify( int x, int l, int r, int p )
{
    if ( l == r )
    {
        tree[ x ] = Node( 0, 0, vmax );
        return;
    }
    int mid = ( l + r ) / 2;
    if ( p <= mid )
    {
        modify( lson, l, mid, p );
    }
    else
    {
        modify( rson, mid + 1, r, p );
    }
    tree[ x ] = merge( tree[ lson ], tree[ rson ] );
}
int tim[ 100010 ];
struct T
{
    int t, id;
};
auto cmp = []( T a, T b ) { return a.t < b.t; };
priority_queue< T, vector< T >, decltype( cmp ) > q( cmp );
int sol( int v2, Node node )
{
    int l = 0, r = vmax;
    int ans = 0;
    while ( l <= r )
    {
        int mid = ( l + r ) / 2;
        if ( node.calc( mid ) <= v2 )
        {
            l = mid + 1;
            ans = mid;
        }
        else
        {
            r = mid - 1;
        }
    }
    return ans;
}
int main()
{
    cin.tie( 0 );
    int n, v2;
    cin >> n >> vmax >> v2;
    for ( int i = 1; i <= n; i++ )
    {
        char c;
        cin >> c >> tim[ i - 1 ];
        if ( c == '+' )
        {
            val[ i - 1 ] = 1;
        }
        else
        {
            val[ i - 1 ] = -1;
        }
    }
    n--;
    for ( int i = 1; i <= n; i++ )
    {
        T tmp;
        tmp.id = i;
        tmp.t = tim[ i ] - tim[ i - 1 ];
        q.push( tmp );
    }
    build( 1, 1, n );
    Node t = tree[ 1 ];
    if ( t.calc( 0 ) <= v2 and t.calc( vmax ) >= v2 )
    {
        cout << "infinity" << endl;
        return 0;
    }
    while ( not q.empty() )
    {
        T tmp = q.top();
        while ( not q.empty() and q.top().t == tmp.t )
        {
            modify( 1, 1, n, q.top().id );
            q.pop();
        }
        t = tree[ 1 ];
        if ( t.calc( 0 ) <= v2 and t.calc( vmax ) >= v2 )
        {
            cout << tmp.t - 1 << " " << sol( v2, tree[ 1 ] ) << endl;
            return 0;
        }
    }
}
```
