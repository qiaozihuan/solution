首先，对于每一个基环树，我们把基环树分为“环”和“树”的部分。

显然，对于询问，我们可以这样处理：

- 如果它们不在一个连通块内，那么无解（可以在搜基环树时用并查集保存）。

- 如果它们在基环树中一个子树中，那么套上树剖 $\text{lca}$ 的板子就行了。

  我们可以对每一个环上的节点的子树进行树剖，而不对环上的节点进行树剖，相当于在做树剖的时候环是不存在（环边都断开）的。

- 如果在基环树的不同子树中：

  我们知道，他们一定在环上相遇，所以我们需要让他们先走到环上。

  我们可以标记对于每一个点 $u$ 环上离它最近的点的位置 $top_u$。这可以在预处理树剖 $\text{lca}$ 的时候可以顺便预处理。（树剖的顶端节点放的变量名由于冲突变成了 $ttop$）

  这样就可以算出从任意一点 $u$ 走到环上的代价就是 $dep_u - dep_{top_u}$。

  当 $a,b$ 走到环上后，他们在环上有两种走法：一种 $a \to b$，另一种 $b \to a$。

  可以对环上每个节点沿着环的方向做一遍前缀和，点 $u$ 存在 $sum_u$ 中。

  此时，$a \to b$ 的代价就是 $sum_b - sum_a$（这个值有可能小于 $0$，小于 $0$ 要加上环长才是对的）。

  相对地，$b \to a$ 的代价就是环长减去 $a \to b$ 的代价。

  然后我们就可以算出两组答案，于是就可以按照题目的~~神秘~~方法求得最终答案。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 5e5 + 5;

//并查集
struct bcj {
    int fa[N];
    int find( int x ) { return fa[x] == x ? x : fa[x] = find( fa[x] ); }
    void add( int a, int b ) { fa[find( a )] = find( b ); }
    bcj() {}
    bcj( int n ) { while( n-- ) fa[n] = n; }
} bc1, bc2;

//链式前向星
struct edge { 
    int to, nxt;
    edge() {}
    edge( int to, int nxt ) : to( to ), nxt( nxt ) {}
} e[N];
int head[N], cnt;
void add( int u, int v ) { e[++cnt] = edge( v, head[u] ), head[u] = cnt; }
int n, tot, fa[N], dep[N], sum[N], id[N], cir_len[N], top[N], k, son[N], ttop[N], siz[N];
bool cir[N], vis[N], can;
vector<int> huan[N];

//搜索子树&树剖一体
void dfs( int u, const int& rt, const int& tp ) {
    siz[u] = 1; bc2.add( u, tp ); //bc2是同子树的并查集
    vis[u] = 1; bc1.add( u, rt ); top[u] = tp; //bc1是同基环树的并查集
    dep[u] = ( u == tp ? 0 : dep[fa[u]] + 1 );
    for( int i = head[u]; i; i = e[i].nxt ) {
        int v = e[i].to;
        if( cir[v] ) continue; //不能搜到环，只能往树边走
        dfs( v, rt, tp );
        siz[u] += siz[v];
        if( siz[v] > siz[son[u]] ) son[u] = v;
    }
}

//树剖的第二遍搜
void dfs2( int u, int f ) {
    ttop[u] = f;
    if( !son[u] ) return ;
    dfs2( son[u], f );
    for( int i = head[u]; i; i = e[i].nxt ) {
        int v = e[i].to;
        if( v == son[u] || cir[v] ) continue;
        dfs2( v, v );
    }
}

//预处理每一个环
void prework( int id, int rt ) {
    //找出环上一个点
    while( !vis[rt] ) vis[rt] = 1, rt = fa[rt];

    //找出环上所有点
    int i = fa[rt]; cir[rt] = 1; huan[id].push_back( rt );
    while( rt != i ) sum[fa[i]] = sum[i] + 1, huan[id].push_back( i ), cir[i] = 1, i = fa[i], bc1.add( i, rt );

    //对环上的每一个节点进行树剖和其他处理
    for( auto i : huan[id] ) dfs( i, rt, i ), dfs2( i, i ), ::id[i] = id;

    //第id个基环树的环长
    cir_len[id] = huan[id].size();
}

pair<int, int> query( int a, int b ) {
    //不在同个基环树内
    if( bc1.find( a ) != bc1.find( b ) ) return make_pair( -1, -1 );

    //在同个子树内
    if( bc2.find( a ) == bc2.find( b ) ) {
        int x = dep[a], y = dep[b];
        while( ttop[a] != ttop[b] ) {
            int ta = ttop[a], tb = ttop[b];
            if( dep[ta] > dep[tb] ) a = fa[ta];
            else b = fa[tb];
        }
        int lca = ( dep[a] > dep[b] ? b : a );
        return make_pair( x - dep[lca], y - dep[lca] );
    }

    //不在同个子树内
    //1-走到环上
    int x = dep[a], y = dep[b];
    a = top[a], b = top[b];

    //2-环上
    int len = sum[a] - sum[b];
    if( len < 0 ) len += cir_len[id[a]];
    //这里的len是b->a的代价，贡献到y上

    //减去的才是a->b的代价
    int x2 = x + cir_len[id[a]] - len, y2 = y; y += len;
    //两组答案{x,y}{x2,y2}

    //进行神秘比较
    if( max( x2, y2 ) == max( x, y ) ) {
        if( min( x2, y2 ) == min( x, y ) ) {
            return x >= y ? make_pair( x, y ) : make_pair( x2, y2 );
        }
        return min( x2, y2 ) > min( x, y ) ? make_pair( x, y ) : make_pair( x2, y2 );
    }
    return max( x2, y2 ) > max( x, y ) ? make_pair( x, y ) : make_pair( x2, y2 );
}

int main(){
    scanf( "%d%d", &n, &k );
    for( int i = 1; i <= n; ++i ) {
        scanf( "%d", &fa[i] );
        add( fa[i], i );
    }
    bc2 = bc1 = bcj( n );
    int cnt = 0;
    //预处理每一个基环树
    for( int i = 1; i <= n; ++i ) 
        if( !vis[i] )
            prework( ++cnt, i );
    while( k-- ) {
        int a, b;
        scanf( "%d%d", &a, &b );
        auto ans = query( a, b );
        printf( "%d %d\n", ans.first, ans.second );
    }
    return 0;
}
```
