用了一种不同于其他题解而且时间复杂度较劣的方法。

#### 首先考虑 dp 状态该怎么设：

如果我们直接在每次补充饮料时考虑补充什么饮料，那么状态数就会非常多。但是我们实际上并不需要在补充饮料的种类，而是到了每一位乘客后去算差了那些饮料，然后直接变出来（只要还存在没有使用过的瓶子）。那么我们可以考虑有多少空瓶子，于是状态就设出来了。

设 $f_{i,j}$ 表示前 $i$ 位乘客都得到了饮料，且现在有 $j$ 个空瓶子的最小步数。

因为我们并不能在中途去将一个正在使用的非空瓶子给补满，所以我们贪心的去考虑每一位乘客选的饮料都应当为已经使用的瓶子（如果存在的话）。否则就用一个新的瓶子。

于是我们发现，每当前面的所有乘客选择一种饮料个数刚好是 $p$ 的倍数时，那么一个瓶子刚好为空。每当选择的个数刚好是 $p$ 的倍数 +1 时，就用一个新的瓶子。

那么 dp 的状态转移方程就显而易见了：

设 $cnt_i$ 表示第 $i$ 种饮料被前面的乘客选择的个数

$$
f_{i,j} = \begin{cases}
f_{i-1,j-1} + 1,&\text{if }\ cnt_{a_i} \equiv 0 \pmod p \\
f_{i-1,j} + 1,&\text{otherwise }.
\end{cases}
$$

同时在每一次服务完后，考虑去小卖部所花的步数，那么可以得到状态转移方程。

1. 当去位于起点的小卖部：

$$
f_{i,0} = \min_{j = 1}^{m} f_{i,j} + i \times 2
$$

2. 当去位于终点的小卖部：

$$
f_{i,0} = \min_{j = 1}^{m} f_{i,j} + (n - i) \times 2
$$

综上所诉，你就可以得到一份 $O(nm)$ 的暴力代码，~~发现跟暴力dfs跑的分数一样~~。

#### 考虑怎么优化：

第一点可以将状态稍微修改一下，变为：

设 $f_{i,j}$ 表示前 $i$ 位乘客都得到了饮料，且现在有 $j$ 个空瓶子的最小额外花费步数。

也就是只会算因补充饮料而多走的步数。

在从 $i-1$ 转移到 $i$ 时，状态转移方程会发生变化：

$$
f_{i,j} = \begin{cases}
f_{i-1,j-1},&\text{if}\ cnt_{a_i} \equiv 0 \pmod p \\
f_{i-1,j},&\text{otherwise}.
\end{cases}
$$

随后我们便可以先用滚动数组优化掉一维状态，再仔细观察发现，实际上只用保留 $f_{i-1,0}$ 即可。

于是我们只剩下 $f_j$ 表示处于当前位置（第 $i$ 位），有 $j$ 个空瓶子的最小额外花费步数。

现在我们的 dp 有三种操作：

1. 当从 $i-1 \rightarrow i$ 时，若 $cnt_{a_i} \equiv 0 \pmod p$，那么就需要整体向前挪移一位。

2. 当从 $i-1 \rightarrow i$ 时，若 $cnt_{a_i} \not\equiv 0 \pmod p$，那么就保持整个数组不变。

3. 当返回小卖部补充饮料时，需要找到整个数组中从 1 到 $m$ 最小的 $f_j$。

接下来先解决前两种操作：

因为我们已经将整个状态简化为了一个数组，对于操作 2，我们不需要对数组做出任何操作。而对于操作 1，我们可以将整个数组在一开始的下标放在比较高的位置，随后我们将记录最开始的下标的数直接 -1，就可以做到这样的操作。

最后来讲一讲如何完成最小值的查询：

这一步可以采用很多种方法，比如桶排+二分，又比如权值线段树上二分，也可以用 set/multiset。当然可能有更多的更优的，本人水平有限，就只采用了 multiset 的写法。

具体的，我们用 multiset 去维护整个 $f_j$ 从 1 到 $m$ 的所有值，最后在查询时直接找最小值。

其余部分就是要注意初始化，要注意每个时刻能用到的瓶子数会有上限。还有就是代码细节的问题。

::::info[$O(nm)$暴力]
~~~cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e6 + 15;
const int inf = 1e15 + 7;
int n,m,k,p,c;
int a[N],cnt[N];
namespace subtask1{
const int N = 1e6 + 15;
    bool check(){return true;}
    int f[2][N];    // 服务了前 i 个人后，有 j 个空瓶子
    void work(){
        memset(f,0x3f,sizeof f);
        f[0][0] = 0;
        int ct = 0;
        for(int i = 1;i <= n;i ++){
            cnt[a[i]] ++;
            bool flg = 0;
            if(cnt[a[i]] % p == 1) ct ++;
            if(cnt[a[i]] % p == 0) ct --,flg = 1;
            for(int j = 0;j <= m;j ++) f[i & 1][j] = inf;
            for(int j = 0;j <= m - ct;j ++){
                f[i & 1][j + flg] = f[i & 1 ^ 1][j] + 1;
            }
            if(c == 2 || c == 3){
                for(int j = 0;j <= m;j ++){
                    f[i & 1][0] = min(f[i & 1][0],f[i & 1][j] + i * 2);
                }
            }
            if(c == 1 || c == 3){
                for(int j = 0;j <= m;j ++){
                    f[i & 1][0] = min(f[i & 1][0],f[i & 1][j] + (n - i) * 2);
                }
            }
        }
        int minn = inf;
        for(int i = 0;i <= m;i ++)
            minn = min(minn,f[n & 1][i]);
        // cout << f[1][0] << " " << f[1][1] << '\n';
        cout << minn + 1 << '\n';
    }
}
void solve(){
    cin >> n >> m >> k >> p >> c;
    for(int i = 1;i <= n;i ++)
        cin >> a[i];
    if(subtask1::check()) return subtask1::work();
}
signed main(){
    // freopen("tsumugi.in","r",stdin);
    // freopen("tsumugi.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int T = 1;
    while(T --) solve();
    return 0;
}
~~~
::::

::::info[$O(nm)$ 下标偏移的优化]
~~~cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e6 + 15;
const int inf = 1e15 + 7;
int n,m,k,p,c;
int a[N],cnt[N];
namespace subtask1{
const int N = 1e6 + 15;
    bool check(){return n <= 2000;}
    int f[N << 1];    // 服务了前 i 个人后，有 j 个空瓶子
    void work(){
        memset(f,0x3f,sizeof f);
        int pd = N;
        f[0 + pd] = 0;
        int ct = 0,last0 = 0;
        for(int i = 1;i <= n;i ++){
            cnt[a[i]] ++;
            bool flg = 0;
            if(cnt[a[i]] % p == 1){
                ct ++;
                f[pd + m - ct + 1] = inf;
            }
            if(cnt[a[i]] % p == 0){
                ct --,flg = 1;
                f[pd + m - ct + 1] = inf;
            }
            f[pd] = inf;
            if(flg){
                pd --;
                f[pd + 1] = last0;
            }else f[pd] = last0;
            int ans = inf;
            if(c == 2 || c == 3){
                for(int j = 1;j <= m;j ++){
                    ans = min(ans,f[pd + j] + i * 2);
                }
            }
            if(c == 1 || c == 3){
                for(int j = 1;j <= m;j ++){
                    ans = min(ans,f[pd + j] + (n - i) * 2);
                }
            }
            f[pd] = min(f[pd],ans);
            last0 = f[pd];
        }
        int minn = inf;
        for(int i = pd;i <= pd + m;i ++)
            minn = min(minn,f[i]);
        cout << minn + n + 1 << '\n';
    }
}
void solve(){
    cin >> n >> m >> k >> p >> c;
    for(int i = 1;i <= n;i ++)
        cin >> a[i];
    if(subtask1::check()) return subtask1::work();
}
signed main(){
    // freopen("tsumugi.in","r",stdin);
    // freopen("tsumugi.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int T = 1;
    while(T --) solve();
    return 0;
}
~~~
::::

::::success[code]
~~~cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e6 + 15;
const int inf = 1e15 + 7;
int n,m,k,p,c;
int a[N],cnt[N];
int f[N << 1];    // 服务了前 i 个人后，有 j 个空瓶子
multiset<int> se;
void replace(int &x,int y){
    auto it = se.find(x);
    se.erase(it);
    se.insert(y);x = y;
}
void work(){
    for(int i = 1;i < (N << 1);i ++)
        f[i] = inf;
    int pd = N;f[0 + pd] = 0;
    for(int i = pd + 1;i <= pd + m;i ++)
        se.insert(f[i]);
    int ct = 0,last0 = 0;
    for(int i = 1;i <= n;i ++){
        cnt[a[i]] ++;
        bool flg = 0;
        if(cnt[a[i]] % p == 1){
            ct ++;
            replace(f[pd + m - ct + 1],inf);
        }
        if(cnt[a[i]] % p == 0){
            if(p != 1) ct --;flg = 1;
            replace(f[pd + m - ct],inf);
        }
        f[pd] = inf;
        if(flg){
            replace(f[pd + m],f[pd]);
            pd --;
            replace(f[pd + 1],last0);
        }else f[pd] = last0;
        int ans = inf;
        if(c != 1) ans = min(ans,*se.begin() + i * 2);
        if(c == 2) ans = min(ans,*se.begin() + (n - i) * 2);
        f[pd] = min(f[pd],ans);
        last0 = f[pd];
    }
    int minn = inf;
    for(int i = pd;i <= pd + m;i ++)
        minn = min(minn,f[i]);
    cout << minn + n + 1 << '\n';
}
void solve(){
    cin >> n >> m >> k >> p >> c;
    for(int i = 1;i <= n;i ++)
        cin >> a[i];
    return work();
}
signed main(){
    // freopen("tsumugi.in","r",stdin);
    // freopen("tsumugi.our","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int T = 1;
    while(T --) solve();
    return 0;
}
~~~
::::
