~~换个格式写。~~

首先判掉 $b$ 总和不为 $n-1$ 的无解情况。

对于**满足条件的 $k$ 必然存在且只会存在一个**的结论，现给出一个相对严谨的证明。

---

下文设原数组 $b$ 的前缀和为 $sum_i = \sum_{t=0}^{i} b_t$。

原问题等价于在 $b$ 的某个循环位移确定后，给 $b_0$ 加 $1$ 再做前缀和，判断哪些 $k$ 能使每个 $0 \le i \le n-2$ 满足 $sum_i > i+1$。

该条件可转化为将每一项减 $1$ 后，前缀和 $sum_i$ 对所有 $0 \le i \le n-2$ 均大于 $0$。
也就是说，从起点开始的前缀和都大于等于 $0$（因为起点额外加 $1$），即对于任意 $i$ 有
$b_{k+1}+b_k \ge 0,b_{k+2}+b_{k+1}+b_k \ge 0,\ \dots$
所以 $sum_{k+i} \ge sum_k$。

因此，**若有解，$k$ 必然是前缀和最小的地方**。

---

**唯一性（至多一个解）**

反证法：假设 $k_1, k_2$ 均为合法起点，且 $k_2 > k_1$，故 $sum_{k_2} \ge sum_{k_1}$。  

另一方面，由于序列变换后有 $\sum_{t=0}^{n-1} b_t = -1$，故
$$ sum_{k_1+n} - sum_{k_2} \ge 0 \quad\Longrightarrow\quad sum_{k_1} - 1 \ge sum_{k_2}. $$

联合得 $sum_{k_1} - 1 \ge sum_{k_2} \ge sum_{k_1}$，显然不成立。  
因此合法起点至多一个。

---

**存在性（至少一个解）**

若存在多个前缀和最小值，为满足 $k+i \ge n$ 时仍有 $sum_{k+i} \ge sum_k$，同时利用 $\sum b_t = -1$，可知起点左侧的前缀和必须严格大于起点的前缀和。  
这就要求我们选择**最左侧**的前缀和最小值位置作为 $k$。

这样的点必然满足 $k$ 的所有条件，因此一定有解。

综上，满足条件的 $k$ 存在且唯一。

由于题目中存在交换操作，前缀和需要支持区间修改，同时需要快速查询最左侧的最小值位置，可以使用线段树解决。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define QwQ return
#define egg 0;
#define retrun return
#define int long long
#define iny unsigned long long
//  ? ? ?
// ?     ?
//?       ?
//?       ?
//       ?
//     ?
//    ?
//    ?
//
//    ?
constexpr int maxn=5e5+14;
constexpr int maxm=3e5+91;
constexpr int maxl=1e6+13;
constexpr double pi=acos(-1);
constexpr double eps=1e-7;
constexpr int mod=9901;
constexpr int inf=LONG_LONG_MAX>>1;
constexpr double INF=1e12;

int n,q;
int b[maxn];
int sum[maxn];
int tree[maxn<<2];
int tag[maxn<<2];
inline void pushup(int p)
{
    tree[p]=min(tree[p<<1],tree[p<<1|1]);
}
void build(int p=1,int l=0,int r=n-1)
{
    if(l==r)
    {
        tree[p]=sum[l];
        return ;
    }
    int mid=(l+r)>>1;
    build(p<<1,l,mid);
    build(p<<1|1,mid+1,r);
    pushup(p);
}
inline void pushdown(int p)
{
    if(tag[p])
    {
        tree[p<<1]+=tag[p];
        tag[p<<1]+=tag[p];
        tree[p<<1|1]+=tag[p];
        tag[p<<1|1]+=tag[p];
        tag[p]=0;
    }
}
void update(int x,int y,int k,int p=1,int l=0,int r=n-1)
{
    if(x<=l&&r<=y)
    {
        tree[p]+=k;
        tag[p]+=k;
        return ;
    }
    pushdown(p);
    int mid=(l+r)>>1;
    if(x<=mid)
    {
        update(x,y,k,p<<1,l,mid);
    }
    if(y>mid)
    {
        update(x,y,k,p<<1|1,mid+1,r);
    }
    pushup(p);
}
int query(int p=1,int l=0,int r=n-1)
{
    if(l==r)
    {
        return l;
    }
    pushdown(p);
    int mid=(l+r)>>1;
    if(tree[p<<1]==tree[1])
    {
        return query(p<<1,l,mid);
    }
    else
    {
        return query(p<<1|1,mid+1,r);
    }
}
signed main()
{
    scanf("%lld%lld",&n,&q);
    int tmp_sum=0;
    for(int i=0;i<n;++i)
    {
        scanf("%lld",&b[i]);
        tmp_sum+=b[i];
        --b[i];
        sum[i+1]=sum[i]+b[i];
    }
    if(tmp_sum!=n-1)
    {
        printf("0 0\n");
        while(q--)
        {
            int x,y;
            scanf("%lld%lld",&x,&y);
            printf("0 0\n");
        }
        QwQ egg
    }
    build();
    printf("1 %lld\n",query());
    while(q--)
    {
        int x,y;
        scanf("%lld%lld",&x,&y);
        if(x>y)
        {
            swap(x,y);
        }
        update(x+1,y,b[y]-b[x]);
        swap(b[x],b[y]);
        printf("1 %lld\n",query());
    }
//    printf("\nProcess returned 0 (0x0)   execution time : 0.022 s\nPress any key to continue.\n");
//    string some_string;
//    while(cin>>some_string);
    /*
    //I often die
    //I often die
    //I often die
    //I often die
    //I often die
    //I often die
    //I often die
    //I often die
    //I always die */
    QwQ egg
}
```
