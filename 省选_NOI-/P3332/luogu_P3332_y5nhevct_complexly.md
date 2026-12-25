### 大家好，我很喜欢暴力数据结构，所以我用分块做了这道题。

（ 严格 $O(n \sqrt n)$ ）。

这题有三种做法：

1.平衡树套线段树

2.线段树套线段树

3.整体二分

但是，我们使用第四种，**分块**

--------------

首先，序列分块，值域分块。

对于这种有二分性质的东西，分块一般有一个其他的做法：

- 先跳值域块，跳到头之后跳散块。

基于这个思路，我们需要 $O(1)$ （或者均摊 $\sqrt n$ ）知道一个值域块内的数的出现次数或一个数的出现次数，（下文中用 $B$ 表示序列块长， $V$ 表示值域块长）。

#### 数列整块对值域整/散块的贡献

维护什么？

1.  $col_{i,j}$ ，表示在第 $1$ 块到 $i$ 块数字 $j$ 的出现次数。
2.  $blockcol_{i,j}$ ，表示在第 $1$ 块到 $i$ 块有多少数字在第 $j$ 值域整块内。

如何维护？

1.  $col_{i,j}$ ，后缀加，$O(\frac n B)$。
2.  $blockcol_{i,j}$ ，后缀加，$O(\frac n B)$。

怎么计算？

1.  $col_{i,j}$ ，查数列整块对值域**散块**的贡献（查数列上第 $l$ 块到 $r$ 块中数字 $j$ 的出现次数），$O(1)$。
2.  $blockcol_{i,j}$ ，查数列整块（差分）对值域**整块**的贡献（查数列上第 $l$ 块到 $r$ 块中有多少数字在值域整块 $j$ 内），$O(1)$。

#### 数列散块对值域整块的贡献

维护什么？

1. $sum_{i,j,k}$ 表示在第 $i$ 个序列整块，前 $j$ 个位置的有多少数字在第 $k$ 个值域整块内。
2. $blocktag_{i,j}$ 表示第 $i$ 个序列整块**整体**加了多少次值在值域块 $j$ 内的数字 。
3. $tag_{i,j}$ 表示第 $i$ 个序列整块**整体**加了多少次数字 $j$ （这是数列散块对值域散块的贡献，顺带写在这里了，可以无视）。

如何维护？

1.  $sum_{i,j,k}$ ，只重构散块， $O(B)$。
2.  $blocktag_{i,j}$ ，对于区间内整块修改， $O(\frac n B)$。
3.  $tag_{i,j}$ ，对于区间内整块修改， $O(\frac n B)$。

怎么计算？

1.  $sum_{i,j,k}$ ，查数列散块对值域**整块**的贡献（不管整块修改也就是不管tag的贡献），$O(1)$。
2.  $blocktag_{i,j}$ ，查数列散块对值域**整块**的贡献（单独计算整块修改的贡献），$O(1)$。
3.  $tag_{i,j}$ ，查数列散块对值域**散块**的贡献（单独计算整块修改的贡献），$O(1)$。

#### 数列散块对值域散块的贡献

维护什么？

1. $tag_{i,j}$ ， 表示第 $i$ 个序列整块**整体**加了多少次数字 $j$ 。
2. $pre_{i,j,k}$ ， 表示第 $i$ 个序列整块，前 $k$ 个位置的有多少数字值为 $j$ 。（动态开点）

如何维护？

1. $tag_{i,j}$ ，对于区间内整块修改， $O(\frac n B)$。
2. $pre_{i,j,k}$ ，只重构散块， $O(B)$。

怎么计算？

1.  $pre_{i,j,k}$ ，查数列散块对值域**散块**的贡献（不管整块修改也就是不管tag的贡献），$O(1)$。
2.  $tag_{i,j}$ ，查数列散块对值域**散块**的贡献（单独计算整块修改的贡献），$O(1)$。

没了，太好了！！

注：代码中用了一个很愚蠢的方式实现上文的 $pre$ 数组，具体一点，就是在值域块用vector内存储操作，累积到 $V$ 个操作的时候的时候就重构整个块，至于排序，暴力插入，因为 $size \le V$ 所以不会爆炸。

~~~
#include<bits/stdc++.h>
// #define int long long
#define f(i , l , r) for(register int i = (l);i <= (r);++ i)
#define d(i , l , r) for(register int i = (r);i >= (l);-- i)
#define pii pair<int,int>
#define pb push_back
#define fi first
#define sc second
#define lowbit(x) ((x)&-(x))
#define fre(x) freopen(x".in","r",stdin);freopen(x".out","w",stdout)
using namespace std;
const int N = 1e5 + 10 , B = 1000 , V = 1000;
int n , m , pre[N/V*2+4][B+4][V+4] , block_tag[N/B+4][N/V+4] , tag[N/B+4][N];
long long sum[N/V+4][N] , col[N/B+4][N] , block_col[N/B+4][N/V+4];
int bv[N] , bl[N] , L[N] , R[N] , Lv[N] , Rv[N];
int flg[N/B+4][N/V+4] , res;
vector<pii>vec[N/B+4][N/V+4];
inline void rebuild(int b,int v,int len){
    flg[b][v] = ++res;
    int id = flg[b][v];
    // cout << "rebuild : \n";
    for(pii u : vec[b][v]){
        int lm = abs(u.sc) , op = (u.sc < 0 ? -1 : 1);
        f(i , 0 , len)pre[id][i][u.fi] += op * min(i + 1 , lm);
        // cerr << u.fi << " " << abs(u.sc) << " " << u.sc / abs(u.sc) << "\n";
    }
    vec[b][v].clear();
    // f(c , 1 , V){
    //     f(i , 0 , len)cerr << pre[id][i][c] << " ";
    //     cerr << "\n";
    // }
}
inline void insert(int x,int y,int op){
    int b = bl[x] , v = bv[y];
    int up = x - L[b] , c = y - Lv[v] + 1 , len = R[b] - L[b];
    d(i , L[b] , R[b])sum[v][i] += (1 + min(i - L[b] , up)) * op;
    if(flg[b][v]){
        int id = flg[b][v];
        d(i , 0 , len)pre[id][i][c] += op * (1 + min(i , up));
    }
    else {
        pii u = (pii){c , op * (up + 1)};
        int p = lower_bound(vec[b][v].begin() , vec[b][v].end() , u) - vec[b][v].begin();
        vec[b][v].insert(vec[b][v].begin() + p , u);
        if(vec[b][v].size() > V)rebuild(b , v , len);
    }
}
inline void change_color(int l,int r,int x){
    int lb = bl[l] , rb = bl[r] , v = bv[x];
    // cout << l << 
    d(i , lb , bl[n]){
        col[i][x] += min(r , R[i]) - l + 1;
        block_col[i][v] += min(r , R[i]) - l + 1;
    }
}
inline void input(int l,int r,int x){
    int lb = bl[l] , rb = bl[r] , v = bv[x];
    change_color(l , r , x);
    f(i , lb , rb - 1)tag[i][x] ++ , block_tag[i][v] ++;
    if(l > L[lb])insert(l - 1 , x , -1);
    insert(r , x , 1);
}
inline int query(int l,int r,int k){
    int lst = 0;
    int lb = bl[l] , rb = bl[r];
    d(i , 1 , bv[n]){
        long long sum1 = block_col[rb-1][i] - block_col[lb-1][i];
        long long sum2 = 0;
                      sum2 += (block_tag[rb][i] * (r - L[rb] + 1) + sum[i][r]);
        if(l > L[lb]) sum2 -= (block_tag[lb][i] * (l - L[lb]) + sum[i][l-1]);
        lst = i;
        if(k <= sum1 + sum2)break;
        k -= sum1 + sum2;
    }
    // cerr << lst << " " << k << '\n';
    // if(vec[lb][lst].size > V)rebuild(lb , lst);
    // if(vec[rb][lst].size > V)rebuild(rb , lst);
    int id1 = flg[lb][lst] , id2 = flg[rb][lst] , p1 = vec[lb][lst].size() - 1 , p2 = vec[rb][lst].size() - 1;
    d(i , Lv[lst] , Rv[lst]){
        long long sum1 = col[rb-1][i] - col[lb-1][i];
        long long sum2 = tag[rb][i] * (r - L[rb] + 1) - tag[lb][i] * (l - L[lb]);
        if(id2)sum2 += pre[id2][r-L[rb]][i-Lv[lst]+1];
        else {
            while(p2 >= 0 && vec[rb][lst][p2].fi + Lv[lst] - 1 >= i){
                int op = (vec[rb][lst][p2].sc > 0 ? 1 : -1);
                sum2 += op * min(abs(vec[rb][lst][p2].sc) , r - L[rb] + 1) , p2 --;
                // cout << op << "\n";
            }
        }
        // cout << i << " " << sum2 << "\n";
        // if(l == 103 && r == 233)cout << i << " " << sum2 << " " << sum1 << "\n";
        if(id1 && l > L[lb])sum1 -= pre[id1][l-L[lb]-1][i-Lv[lst]+1];
        else if(l > L[lb]){
            while(p1 >= 0 && vec[lb][lst][p1].fi + Lv[lst] - 1 >= i){
                int op = (vec[lb][lst][p1].sc > 0 ? 1 : -1);
                sum2 -= op * min(abs(vec[lb][lst][p1].sc) , l - L[lb]) , p1 --;
            }
        }
        // if(l == 103 && r == 233)cout << i << " " << sum2 << " " << sum1 << "\n";
        if(k <= sum1 + sum2)return i;
        k -= sum1 + sum2;
    }
    return 0;
}
signed main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0) , cout.tie(0);
    cin >> n >> m , n *= 2;
    f(i , 1 , n)bl[i] = (i - 1) / B + 1 , bv[i] = (i - 1) / V + 1;
    f(i , 1 , n)R[bl[i]] = i , Rv[bv[i]] = i;
    d(i , 1 , n)L[bl[i]] = i , Lv[bv[i]] = i;
    f(i , 1 , m){
        int op , l , r , c;
        cin >> op >> l >> r >> c;
        if(op == 1)input(l , r , c + n/2);
        if(op == 2)cout << query(l , r , c) - n/2 << "\n";
        // C();
    }
// int n , m , col[N/B+4][N] , block_col[N/B+4][N/V+4] , pre[N/V+4][B+4][V+4] , block_tag[N/B+4][N/V+4] , tag[N/B+4][N] , sum[N/V+4][N];
}
~~~

块长随便取，怎么都能过。

什么？你说这时间不如整体二分，空间还大？

那要是我强制在线，时限 300ms，阁下又该如何应对呢？
