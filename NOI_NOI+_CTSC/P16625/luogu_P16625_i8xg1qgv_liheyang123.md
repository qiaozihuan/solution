模拟赛 t4，被卡常，获得了 80pts。

根据套路，可以把求第 $k$ 大数，转换成求最大的 $x$，使得不小于 $x$ 的数的数量不小于 $k$。

可以把子矩阵的贡献拆成行之和与列之和的乘积，容易想到，因此可以维护 $A,B$ 的所有子区间，不难想到，仅有大于 $0$ 的前 $k$ 大的 $A,B$ 的子区间和的乘积与小于 $0$ 的前 $k$ 小的 $A,B$ 的子区间和的乘积，可能成为第 $k$ 大数。

对于求前 $k$ 大/小的子区间和，以对 $A$ 求前 $k$ 大为例，用主席树维护前缀中的所有前缀和，在优先队列中不断弹出当前权值最小的区间和，具体来说就是维护 $(val,rk,i)$ 其中 $val$ 表示权值，$rk$ 表示当前使用了第 $rk$ 小的前缀中的前缀和，$i$ 表示区间右端点。假设弹出了 $(val,rk,i)$，之后在主席树上二分，求出第 $rk+1$ 小的权值 $V$，在优先队列中插入 $(s_i-V,rk+1,i)$，其中 $s_i$ 表示 $i$ 的前缀和。其它三种同理。

之后二分出答案，二分的 check 函数实现是容易的。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long i64;

const int N = 1e5 + 10;
int n, k, c, d, e1, e2, f;
i64 a1, b1;
i64 a [ N ], b [ N ];
i64 x [ N ], y [ N ], r [ N ], s [ N ];

// --- 主席树部分 ---
// 用于维护前缀和的值域，支持查询第 k 小值
struct Node { 
    int ls, rs, sum; // 左儿子, 右儿子, 区间内数的个数
} tr [ N * 45 ];

int rt [ N ], tot; // rt[i] 表示前 i 个前缀和构成的主席树根节点, tot 为节点总数

// 更新操作：在版本 p 的基础上，插入值 val，生成新版本 u
// pl, pr: 当前值域范围
void upd ( int p, int& u, int pl, int pr, int val ) {
    u = ++tot;          // 创建新节点
    tr [ u ] = tr [ p ]; // 复制旧节点信息
    tr [ u ] . sum++;    // 计数加1
    if ( pl == pr ) return; // 叶子节点，结束
    int mid = pl + pr >> 1;
    if ( val <= mid ) 
        upd ( tr [ p ] . ls, tr [ u ] . ls, pl, mid, val ); // 递归左子树
    else 
        upd ( tr [ p ] . rs, tr [ u ] . rs, mid + 1, pr, val ); // 递归右子树
}

// 查询操作：在版本 p 中，查询第 kv 小的值对应的离散化后的索引
int qry ( int p, int pl, int pr, int kv ) {
    if ( pl == pr ) return pl; // 找到叶子，返回索引
    int mid = pl + pr >> 1;
    int lsum = tr [ tr [ p ] . ls ] . sum; // 左子树的元素个数
    if ( kv <= lsum ) 
        return qry ( tr [ p ] . ls, pl, mid, kv ); // 第 kv 小在左子树
    return qry ( tr [ p ] . rs, mid + 1, pr, kv - lsum ); // 在右子树找第 kv-lsum 小
}

/**
 * getk: 获取数组 P 的前 kv 大或前 kv 小的子区间和
 * @param len: 数组长度
 * @param kv: 需要获取的前 k 个数量
 * @param P: 原始前缀和数组 (P[0]...P[len])
 * @param mx: true 表示求前 kv 大, false 表示求前 kv 小
 * @return: vector<pair<val, pair<i, rk>>> 
 *          val: 子区间和的值
 *          i: 子区间右端点 (对应前缀和下标)
 *          rk: 该右端点使用的第 rk 优的左端点前缀和在主席树中的排名
 */
vector < pair < i64, pair < int, int > > > getk ( int len, int kv, const vector<i64>& P, bool mx ) {
    // 1. 离散化前缀和
    vector < i64 > U = P;
    sort ( U . begin ( ), U . end ( ) );
    U . erase ( unique ( U . begin ( ), U . end ( ) ), U.end ( ) );
    int M = U . size ( );
    
    // 2. 构建主席树
    tot = 0;
    tr [ 0 ] = { 0, 0, 0 }; // 初始化空树
    for ( int i = 0; i <= len; ++i ) rt [ i ] = 0;
    
    // 依次插入 P[0], P[1], ..., P[len]
    // rt[i] 代表包含了 P[0]...P[i] 的主席树
    for ( int i = 0; i <= len; ++i ) {
        // 找到 P[i] 在离散化数组 U 中的位置 (1-based)
        int id = lower_bound ( U . begin ( ), U . end ( ), P [ i ] ) - U . begin ( ) + 1;
        if ( i == 0 ) 
            upd ( 0, rt [ i ], 1, M, id ); // 第一个版本基于空树
        else 
            upd ( rt [ i - 1 ], rt [ i ], 1, M, id ); // 后续版本基于前一版本
    }

    vector < pair < i64, pair < int, int > > > res;
    
    if ( mx ) {
        // --- 求前 kv 大子区间和 ---
        // 子区间和 = P[i] - P[j] (j < i). 
        // 要使差值最大，对于固定的 i，需要 P[j] 最小。
        // 优先队列存储: (当前最大差值, 右端点i, 已使用的第rk小的P[j])
        // 默认是大顶堆
        priority_queue < tuple < i64, int, int > > pq;
        
        // 初始化：对于每个右端点 i (1 to len)，找到最小的 P[j] (j from 0 to i-1)
        // 注意：这里查询的是 rt[i-1]，因为左端点前缀和下标 j 必须小于 i
        for ( int i = 1; i <= len; ++i ) {
            // 在 rt[i-1] 中找第 1 小的值
            int idx = qry ( rt [ i - 1 ], 1, M, 1 );
            // 差值 = P[i] - 第1小的前缀和值
            pq . push ( make_tuple ( P [ i ] - U [ idx - 1 ], i, 1 ) );
        }
        
        // 多路归并提取前 kv 大
        for ( int step = 0; step < kv && !pq . empty ( ); ++step ) {
            auto tp = pq . top ( ); pq.pop ( );
            i64 val = get < 0 > ( tp );
            int i = get < 1 > ( tp ); // 右端点
            int rk = get < 2 > ( tp ); // 当前使用的是第 rk 小的左前缀和
            
            res . push_back ( { val, { i, rk } } );
            
            // 如果还有更小的左前缀和（即第 rk+1 小），则推入队列作为该右端点的下一个候选
            // 注意：左前缀和的下标范围是 0 到 i-1，共 i 个数。所以 rk 最大为 i
            if ( rk < i ) {
                int idx = qry ( rt [ i - 1 ], 1, M, rk + 1 );
                pq . push ( make_tuple ( P [ i ] - U [ idx - 1 ], i, rk + 1 ) );
            }
        }
    } else {
        // --- 求前 kv 小子区间和 ---
        // 子区间和 = P[i] - P[j]. 
        // 要使差值最小，对于固定的 i，需要 P[j] 最大。
        // 优先队列存储: (当前最小差值, 右端点i, 已使用的第rk大的P[j])
        // 使用 greater 变成小顶堆
        priority_queue < tuple < i64, int, int >, vector < tuple < i64, int, int > >, greater < tuple < i64, int, int > > > pq;
        
        for ( int i = 1; i <= len; ++i ) {
            // 在 rt[i-1] 中找第 i 小的值 (即最大的值，因为共有 i 个元素 0..i-1)
            int idx = qry ( rt [ i - 1 ], 1, M, i );
            // 差值 = P[i] - 最大的前缀和值
            pq . push ( make_tuple ( P [ i ] - U [ idx - 1 ], i, 1 ) );
        }
        
        for ( int step = 0; step < kv && !pq . empty ( ); ++step ) {
            auto tp = pq . top ( ); pq . pop ( );
            i64 val = get < 0 > ( tp );
            int i = get < 1 > ( tp );
            int rk = get < 2 > ( tp ); // 这里 rk 表示使用了第 rk 大的左前缀和
            res . push_back ( { val, { i, i - rk + 1 } } );
            
            if ( rk < i ) {
                // 查找第 (i - rk) 小的值，即比当前使用的值更小的值（但在负数贡献或最小值语境下，
                // 我们需要遍历所有可能的左端点。
                // 实际上，为了得到更小的子区间和 P[i]-P[j]，我们需要 P[j] 尽可能大。
                // 我们已经用了第 i 小(最大), 接下来用第 i-1 小(次大)...
                int idx = qry ( rt [ i - 1 ], 1, M, i - rk );
                pq . push ( make_tuple ( P [ i ] - U [ idx - 1 ], i, rk + 1 ) );
            }
        }
    }
    return res;
}

/**
 * count: 计算有多少对 (u, v) 满足 u * v >= X
 * @param U: A 的相关子区间和集合 (已排序)
 * @param V: B 的相关子区间和集合 (已排序)
 * @param X: 目标阈值 (__int128 防止溢出)
 */
i64 count ( const vector<i64>& U, const vector<i64>& V, __int128 X ) {
    i64 cnt = 0;
    for ( i64 u : U ) {
        if ( u > 0 ) {
            // u > 0: u * v >= X  =>  v >= X / u
            // 在 V 中二分查找第一个 >= ceil(X/u) 的位置
            // 由于整数除法特性，直接用乘法判断避免精度问题
            int l = 0, r = (int)V . size ( ) - 1, pos = V . size ( );
            while ( l <= r ) {
                int mid = ( l + r ) >> 1;
                // 如果 u * V[mid] >= X，说明 V[mid] 够大，尝试找更小的 v (向左搜)
                if ( 1ll * u * V [ mid ] >= X ) {
                    pos = mid;
                    r = mid - 1;
                } else {
                    l = mid + 1;
                }
            }
            // pos 及其右边的所有 v 都满足条件
            cnt += ( V . size ( ) - pos );
        } else if ( u < 0 ) {
            // u < 0: u * v >= X  =>  v <= X / u (注意不等号方向改变)
            // 在 V 中二分查找最后一个 <= floor(X/u) 的位置
            int l = 0, r = V.size ( ) - 1, pos = -1;
            while ( l <= r ) {
                int mid = ( l + r ) >> 1;
                // 如果 u * V[mid] >= X，说明 V[mid] 足够小(负得足够多或正得足够少)，尝试找更大的 v (向右搜)
                if ( 1ll * u * V [ mid ] >= X ) {
                    pos = mid;
                    l = mid + 1;
                } else {
                    r = mid - 1;
                }
            }
            // 0 到 pos 的所有 v 都满足条件
            cnt += ( pos + 1 );
        } else {
            // u == 0: 0 * v = 0. 
            // 如果 X <= 0，则 0 >= X 恒成立，所有 v 都符合
            if ( X <= 0 ) cnt += V . size ( );
        }
    }
    return cnt;
}

void solve ( int tc ) {
    scanf ( "%d %d %lld %lld %d %d %d %d %d", &n, &k, &a1, &b1, &c, &d, &e1, &e2, &f );
    
    // 1. 生成数据
    x [ 1 ] = a1, y [ 1 ] = b1, r [ 1 ] = s [ 1 ] = 0;
    for ( int i = 2; i <= n; ++i ) {
        x [ i ] = ( 1ll * c * x [ i - 1 ] + 1ll * d * y [ i - 1 ] + e1 ) % f;
        y [ i ] = ( 1ll * d * x [ i - 1 ] + 1ll * c * y [ i - 1 ] + e2 ) % f;
        r [ i ] = ( 1ll * c * r [ i - 1 ] + 1ll * d * s [ i - 1 ] + e1 ) % 2;
        s [ i ] = ( 1ll * d * r [ i - 1 ] + 1ll * c * s [ i - 1 ] + e2 ) % 2;
    }
    
    // 根据 r, s 确定 A, B 的正负
    a [ 1 ] = a1, b [ 1 ] = b1;
    for ( int i = 2; i <= n; ++i ) {
        a [ i ] = ( r [ i ] & 1 ) ? -x [ i ] : x [ i ];
        b [ i ] = ( s [ i ] & 1 ) ? -y [ i ] : y [ i ];
    }
    
    // 2. 计算前缀和
    vector<i64> pA ( n + 1, 0 ), pB ( n + 1, 0 );
    for ( int i = 1; i <= n; ++i ) {
        pA [ i ] = pA [ i - 1 ] + a [ i ];
        pB [ i ] = pB [ i - 1 ] + b [ i ];
    }
    
    // 3. 获取 A 和 B 的前 k 大和前 k 小的子区间和
    // move(pA) 是为了避免拷贝，getk 内部会拷贝一份用于离散化
    auto mxA = getk ( n, k, move ( pA ), 1 ); // A 的前 k 大子区间和
    auto mnA = getk ( n, k, move ( pA ), 0 ); // A 的前 k 小子区间和
    auto mxB = getk ( n, k, move ( pB ), 1 ); // B 的前 k 大子区间和
    auto mnB = getk ( n, k, move ( pB ), 0 ); // B 的前 k 小子区间和
    
    // 4. 合并候选集
    // ca: A 的所有候选子区间和 (前k大 + 前k小)
    // cb: B 的所有候选子区间和 (前k大 + 前k小)
    vector < pair < i64, pair < int, int > > > ca, cb;
    for ( auto &p : mxA ) ca . push_back ( p );
    for ( auto &p : mnA ) ca . push_back ( p );
    for ( auto &p : mxB ) cb . push_back ( p );
    for ( auto &p : mnB ) cb . push_back ( p );
    
    // 去重：基于子区间的标识 (second: {right_index, rank_info})
    // 如果两个条目代表同一个子区间，保留一个即可
    auto cmp = [ ] ( const pair < i64, pair < int, int > > &a, const pair < i64, pair < int, int > > &b ) { 
        return a . second < b . second; 
    };
    sort ( ca . begin ( ), ca . end ( ), cmp );
    sort ( cb . begin ( ), cb . end ( ), cmp );
    
    ca . erase ( unique ( ca . begin ( ), ca . end ( ), [ ] ( const pair < i64, pair < int, int > > &a, const pair < i64, pair < int, int > > &b ) {
        return a . second == b . second; } ), ca.end ( ) );
        
    cb . erase ( unique ( cb . begin ( ), cb . end ( ), [ ] ( const pair < i64, pair < int, int > > &a, const pair < i64, pair < int, int > > &b ) {
        return a . second == b . second; } ), cb.end ( ) );
    
    // 提取具体的数值到 U 和 V
    vector < i64 > U, V;
    for ( auto& p : ca ) U . push_back ( p . first );
    for ( auto& p : cb ) V . push_back ( p . first );
    
    // 为了二分查找，需要排序
    sort ( U . begin ( ), U . end ( ) );
    sort ( V . begin ( ), V . end ( ) );
    
    // 5. 二分答案
    // 答案范围：理论上子矩阵和可能在 -1e16 到 1e16 之间 (取决于数据范围，N=1e5, Val=1e3, Sum~1e8, Prod~1e16)
    i64 L = -1e16, R = 1e16;
    while ( L <= R ) {
        __int128 mid = L + ( R - L ) / 2;
        // check: 有多少对乘积 >= mid
        // 如果数量 >= k，说明 mid 太小了或者是答案，尝试增大 L
        if ( count ( U, V, mid ) >= k ) {
             L = mid + 1;
        } else {
             R = mid - 1;
        }
    }
    // 循环结束时，L 是第一个使得 count < k 的值，R 是最后一个使得 count >= k 的值
    // 所以第 k 大的值就是 R (即 L - 1)
    printf ( "Case #%d: %lld\n", tc, L - 1 );
}

signed main ( ) {
//    freopen ( "formation.in", "r", stdin ), freopen ( "formation.out", "w", stdout );
    int T; scanf ( "%d", &T );
    for ( int tc = 1; tc <= T; ++tc ) solve ( tc );
    return 0;
}
```

::::info[ai 使用说明]
代码中注释完全由 ai 加入，其余部分均由人类完成。
::::
