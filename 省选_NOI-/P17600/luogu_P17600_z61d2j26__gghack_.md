## 前言：

太蠢了，因为排序导致编号弄乱了调了很久（bushi）

## 分析：

贪心的思考，我们应该尽量将一些颜色段归到一行去，这样子可以空出来一些行，可以减少交的数量。

然后再来考虑一下怎么将一些区间归到一行去，显然就是我新加入的区间 $[l_i,r_i]$ 与之前这一行最右侧的区间右端点 $R$，有 $R<l_i$，找到最靠左的这样子的区间即可。这个东西你直接在 ```multiset``` 上面二分就可以找到。如果找不到就新开一**组**（注意我这里还没分配行只分配了组）

继续思考，发现大小非 1 的组好处在于可以为下面提供至少一个空行，使得交集减少，则我令大小非 1 的组之间全部空一行，发现这样子只剩下大小为 1 的组有交集了，而且只让大小为 1 的组有交集是最优的，因为它们相交次数至多为 1，而大小非 1 的组相交次数一定不小于 1，否则他们还可以归到一组。

那么分配行的时候就按照大小由大到小分配（目的是区分大小为 1 和大小非 1 的组），在大小非 1 的组中间两两之间只空一行即可去掉这部分贡献。

显然空多行和空一行效果一样，因此我们只空一行，剩下的空行留出来给大小为 1 的组之间用。

令组的大小为 $sz$，则做完空一行这一步操作之后实际上还留下了 $\sum\max{(0,sz-2)}$ 个空行可以自由使用。依据上文推导，这部分贡献是给组的大小为 1 的行之间空开使用的，计算一下这个数量，在大小为 1 的组之间分配就行（之前说了这部分交集非空一定粘在一起）

然后第二问做完了，第一问根据第二问的推导直接算就行。

::::info[为什么这是最优的]
省流：

由于你进行完这些操作之后，大小非 1 的组已经塞满了，大小为 1 的组交集一定不为空（否则就可以用上面的操作扩大组的大小），所以你怎么调整都不会让非 1 的组的数量扩大了。因此你无法使一些粘在一起的，大小为 1 的组的数量变少，而答案也只由这些大小为 1，粘在一起的组贡献，因此这是对的。

严谨的来说，假设存在一个方案更加优秀，则由于区间交只发生在大小为 1 的**组**之间，那么这个方案一定是把一些大小为 1 的组之间的交集给拿掉了。

也就是设两个大小为 1 的组分别覆盖 $[l,r]$ 和 $[x,y]$（有交），则最优方案存在一个 $[a,b]$，使得 $[a,b]$ 与 $[x,y]$ 或 $[l,r]$ 之间无交。这样子我才能至少把这个交集拿掉。

不妨就假设是 $[l,r]$ 与 $[a,b]$ 无交，发现如果存在这样子的 $[a,b]$，则在我们的操作中，$[a,b]$ 和 $[l,r]$ 已经合并了，否则如果没有合并，说明 $[a,b]$ 所在的组塞不下这个 $[l,r]$，此时换不换都无所谓。

因此是最优的。

::::

```cpp
# include <bits/stdc++.h>
# define pb push_back
# define int long long 
using namespace std ; 
constexpr int N = 2e5 + 5 , INF = 1e18 ; 
int T , n , res[N] , r[N] , cnt[N] , idx[N] , mp[N] ;
struct node { 
    int l , r , id ; 
    bool operator < ( const node & hh ) const { 
        if ( hh.l == l ) return r < hh.r ; 
        return l < hh.l ; 
    }
} a[N] ; 
int cg[N] ; 
void solve () {
    cin >> n ; 
    for ( int i = 1 ; i <= n ; ++ i ) cg[i] = 0 , r[i] = res[i] = cnt[i] = 0 ; 
    for ( int i = 1 ; i <= n ; ++ i ) cin >> a[i].l >> a[i].r , a[i].id = i ; 
    multiset < node > s ; 
    for ( int i = 1 ; i <= n ; ++ i ) s.insert ( a[i] ) ; 
    int cur = 1 ; 
    while ( ! s.empty () ) {
        node tag = { r[cur] , INF } ; 
        multiset < node > :: iterator it = s.upper_bound ( tag ) ;
        if ( it == s.end () ) {
            ++ cur ; 
            it = s.begin () ; 
        } 
        auto now = *it ; 
        res[now.id] = cur , r[cur] = max ( r[cur] , now.r ) , ++ cnt[cur] ; 
        s.erase ( it ) ;
    }
    int ans = 0 ; 
    for ( int i = 1 ; i <= n ; ++ i ) idx[i] = i ; 
    sort ( idx + 1 , idx + n + 1 , [&] ( int a , int b ) { return cnt[a] > cnt[b] ; } ) ; 
    mp[idx[1]] = 1 ; 
    int rk = 0 ; 
    rk += max ( 0ll , cnt[idx[1]] - 2 ) ; 
    for ( int i = 2 ; i <= n ; ++ i ) 
        if ( cnt[idx[i]] > 1 || ( cnt[idx[i]] == 1 && cnt[idx[i - 1]] > 1 ) ) 
            mp[idx[i]] = mp[idx[i - 1]] + 2 , rk += max ( 0ll , cnt[idx[i]] - 2 ) ;
        else if ( cnt[idx[i]] == 1 && rk ) mp[idx[i]] = mp[idx[i - 1]] + 2 , -- rk ;
        else if ( cnt[idx[i]] == 1 ) mp[idx[i]] = mp[idx[i - 1]] + 1 ; 
        else break ; 
    for ( int i = 1 ; i <= n ; ++ i ) cg[mp[res[i]]] ++ ;
    for ( int i = 1 ; i <= n ; ++ i ) if ( cg[i] == 1 ) ans += cg[i - 1] ; 
    cout << ans << '\n' ; 
    for ( int i = 1 ; i <= n ; ++ i ) cout << mp[res[i]] << " " ; 
    cout << '\n' ; return ; 
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; 
    cin >> T ; while ( T-- ) solve () ; 
    return 0 ; 
}
```
