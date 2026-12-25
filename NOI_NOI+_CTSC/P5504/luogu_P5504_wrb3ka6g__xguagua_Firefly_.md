观察到没有多少李超树的题解，斜率优化的轮椅为什么不摇呢。

以下大小称为颜色。

### 分析

注意到，我们取颜色，一定是取端点上的颜色，并且两端点的颜色相同。因为如果不取端点上的颜色，那我们就可以缩短区间使得端点变为最后一个那种颜色的位置，而贡献非负，所以不取端点上的颜色一定不优。

同样的，如果两端点颜色不同，那一样可以缩短区间得到更多贡献，所以两端点颜色一定相同。

预处理一个 $sum _ i = \sum \limits _ {j = 1} ^ i [s _ {j} = s _ {i}]$，那么我们就有一个朴素的方程：$dp _ {i} = \max \limits _ {j \le i \wedge s _ {j} = s _ {i}} \{ dp _ {j - 1} + s _ {j}(sum _ {i} - sum _ {j} + 1) ^ {2} \}$

把后面那个式子展开，得到 $dp _ {i} = \max \limits _ {j \le i \wedge s _ {j} = s _ {i}} \{ dp _ {j - 1} + s _ {i} (sum _ {i} ^ {2} + 2 sum _ {i} - 2 sum _ {j} - 2 sum _ {i} sum _ {j} + sum _ {j} ^ {2} + 1)\}$。

这个时候，我们发现，把前面那个 $s _ {i}$ 乘进去之后，会出现同时存在 $-2 s _ {i}sum _ {j}$ 与 $-2 s _ {i} sum _ {i} sum _ {j}$，这样不好处理。但是有个限制条件是 $s _ {i} = s _ {j}$，那我们就可以给不同的项分配不同的值。最后方程就会变为 $dp _ {i} = \max \limits _ {j \le i \wedge s _ {i} = s _ {j}} \{ dp _ {j - 1} + s _ {i} sum _ {i} ^ {2} + 2 s _ {i} sum _ {i} - 2 s _ {j} sum _ {j} - 2 s _ {j} sum _ {i} sum _ {j} + s _ {j} sum _ {j} ^ 2 + s _ {i} \}$，将仅含与 $i$ 有关的项放到外面，这样 $\max$ 里面的内容就是 $kx + b$ 的形式了，其中 $k = -2 s _ {j} sum _ {j},x = sum _ {i},b = -2 s _ {j} sum _ {j} + s _ {j} sum _ {j} ^ {2} + dp _ {j - 1}$。

用李超树来维护这些直线的极值。对于颜色相同的限制，对每一个颜色都开一棵李超树，在计算的时候到对应颜色的树上去查询就行了。因为 $j$ 的范围是 $j \le i$，所以你得先把直线加进李超树再算 DP 值。

### Code

```cpp
#include <bits/extc++.h>
using namespace std;
#define int long long 

constexpr int MAXN = 1e5 + 5,V = 1e5,inf = 0x3f3f3f3f3f3f3f3f;
struct Rukkhadevata
{
    int ls,rs,id;
}tree[MAXN];
#define lson(rt) tree[rt].ls
#define rson(rt) tree[rt].rs
int cnt,root[10005],k[MAXN],b[MAXN];
inline int F(int id,int x)
{return k[id] * x + b[id];}
inline int newNode()
{
    ++cnt;
    lson(cnt) = rson(cnt) = tree[cnt].id = 0;
    return cnt;
}
inline void modify(int &rt,int l,int r,int id)
{
    if(!rt)
    {
        rt = newNode();
        tree[rt].id = id;
        return ;
    }
    if(l == r)
    {
        if(F(id,l) > F(tree[rt].id,l))
            tree[rt].id = id;
        return ;
    }
    int mid = (l + r) >> 1;
    if(F(id,mid) > F(tree[rt].id,mid))
        swap(id,tree[rt].id);
    if(F(id,l) > F(tree[rt].id,l))
        modify(lson(rt),l,mid,id);
    if(F(id,r) > F(tree[rt].id,r))
        modify(rson(rt),mid + 1,r,id);
}
inline int query(int rt,int l,int r,int p)
{
    if(!rt)
        return -inf;
    if(l == r)
        return F(tree[rt].id,p);
    int mid = (l + r) >> 1;
    return max(F(tree[rt].id,p),(p <= mid) ? query(lson(rt),l,mid,p) : query(rson(rt),mid + 1,r,p));
}
int n,s[MAXN],sum[MAXN],dp[MAXN],last[10005];
signed main()
{
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n;
    for(int i = 1;i <= n;i++)
    {
        cin >> s[i];
        sum[i] = sum[last[s[i]]] + 1;
        last[s[i]] = i;
    }
    b[0] = -inf;
    for(int i = 1;i <= n;i++)
    {
        k[i] = -2 * s[i] * sum[i],b[i] = -2 * s[i] * sum[i] + s[i] * sum[i] * sum[i] + dp[i - 1];
        modify(root[s[i]],1,V,i);
        dp[i] = query(root[s[i]],1,V,sum[i]) + s[i] * sum[i] * sum[i] + 2 * s[i] * sum[i] + s[i];
    }
    cout << dp[n];
}
```
