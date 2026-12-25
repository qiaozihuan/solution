很有趣的思维题。

给一个期望 $O(nm\log m)$ 的东西，并且能求出每个位置的颜色，前提是交互库不自适应。

考虑一次确定出某个颜色的所有位置，找到一个位置 $x$ 使得 $[1,x-1]$ 的最答案为 $0$，$[1,x]$ 为 $1$，那么 $x$ 的颜色一定和 $[1,x-1]$ 内的数都不一样，并且所有与 $x$ 不同的颜色都在 $[1,x-1]$ 中出现过。接着在后面找到第一个位置 $y$ 使得询问 $[1,y]\setminus\{x\}$ 的答案为 $1$，那么 $x$ 和 $y$ 的颜色一定相同，以此类推可以找到所有与 $x$ 相同颜色的位置。把这些位置删掉然后递归处理即可。

把所有位置随机打乱，那么每个位置跟和它颜色相同的上一个位置的距离的期望是 $m$，把上述做法用倍增上界+二分优化，那么找到某种颜色的所有位置就需要 $O(m\log m)$ 次，所以总次数就是 $O(nm\log m)$。

不过带点常数，没写也懒得写。

以下是正常解法。观察限制发现询问次数大概是 $O(nm\log m)$ 的，思考那个 $\log m$ 是怎么来的，再观察一下只要求分组而不要求区分每个团子的颜色这个东西，考虑分治。

取一个 $mid=\frac 1 {2n}(r-l+1)$，首先把当前区间 $[l,r]$ 内的数都加入询问的集合里，然后尝试一个个删除，如果删掉一个数后这个集合的答案 $\ge mid$，那么把它丢到右边，否则丢到左边然后重新加入询问集合。然后我们就成功把团子分成平均的两部分了，可以通过本题。

```cpp
#include <set>
#include <map>
#include <queue>
#include <ctime>
#include <cstdio>
#include <vector>
#include <cassert>
#include <cstring>
#include <algorithm>
#define fi first
#define se second
#define ep emplace
#define MISAKA main
#define ll long long
#define eb emplace_back
#define pii pair<int,int>
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define _rep(i,a,b) for(int i=a;i>=b;--i)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define FIO(FILE) freopen(FILE".in","r",stdin),freopen(FILE".out","w",stdout)
using namespace std;

void Solve(int n, int m);
int Query(const std::vector<int> &x);
void Answer(const std::vector<int> &a);

int n,m,a[10101];

void solve(int l,int r){
    vector<int> L,R,v;
    rep(i,l,r) v.eb(a[i]);
    if(r-l+1==n) return Answer(v);
    int mid=(r-l+1)/n/2,k=n*mid;
    rep(i,l,r){
        v.erase(find(v.begin(),v.end(),a[i]));
        if(Query(v)<mid) L.eb(a[i]),v.eb(a[i]);
        else R.eb(a[i]);
    }
    rep(i,l,l+k-1) a[i]=L[i-l];
    rep(i,l+k,r) a[i]=R[i-l-k];
    solve(l,l+k-1);solve(l+k,r);
}

void Solve(int N,int M){
    n=N,m=M;
    rep(i,1,n*m) a[i]=i;
    solve(1,n*m);
}
```
