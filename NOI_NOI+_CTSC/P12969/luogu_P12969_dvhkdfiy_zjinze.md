困难题。

### 题意：

有 $n$ 个点，每个点的出度为 $a_i$。给定序列 $b_i$，满足 $b_i$ 是序列 $a_i$ 通过循环位移得到。此外，还有 $Q$ 次交换操作，每次 $b_u$ 和 $b_v$，求初始和每次修改后有多少个 $x$ 满足序列 $b_i$ 循环位移 $x$ 位满足除 $1$ 号点外，每个点的入度为 $1$。

### 思路：

记 $s_i$ 为 $b$ 序列的前缀和，满足 $ \forall i,s_{i-1} +1 \ge s_i$ 即 $s_i \ge i$ 则一定有解。套路的，将 $b_i$ 减一，这样除了 $s_n=-1$ 外，$s_i$ 都为非负，这样你就会判断有没有解了。

不妨令循环移位了 $x$ 位，则前缀和序列变为 $news_i=s_i-s_x-[i \le x]$。

因为 $\forall i\in[1,n),news_i \ge 0$，所以 $s_x$ 必为序列 $s$ 中的最小值，又因为当最小值有多个时，记最小之所在的集合为 A，$\nexists i \in A|i<x$。所以 $x$ 的取值只有一个，且为前缀和序列最小值中下标最小的位置，修改操作会改变一段区间的前缀和，线段树维护即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define all(x) begin(x),end(x)
#define pii pair<int,int>
#define mp(a,b) make_pair(a,b)
#define pb(a) push_back(a)
void IOS(){ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);}
const int kN=5e5+7;
const int kQ=3e5+7;
const int mod=998244353;
int n,Q,x,y,a[kN],b[kN];
struct SGT{
    pii tree[kN*4];
    int tag[kN*4];
    SGT(){fill(all(tree),mp(1e9,1e9));}
    void build(int x,int l,int r){
        if(l==r){tree[x]=mp(b[l],l);return ;}
        int mid=(l+r)>>1;
        build(x<<1,l,mid);build(x<<1|1,mid+1,r);
        tree[x]=min(tree[x<<1],tree[x<<1|1]);
    }
    void update(int x,int l,int r,int L,int R,int val){
        if(L>R)return ;
        if(L<=l && r<=R){tree[x].first+=val,tag[x]+=val;return ;}
        int mid=(l+r)>>1;
        if(L<=mid)update(x<<1,l,mid,L,R,val);
        if(mid<R)update(x<<1|1,mid+1,r,L,R,val);
        tree[x]=min(tree[x<<1],tree[x<<1|1]);tree[x].first+=tag[x];
    }
}T;
signed main(){
    IOS();
    cin>>n>>Q;
    for(int i=1;i<=n;i++)cin>>a[i],a[i]--,b[i]=b[i-1]+a[i];
    if(b[n]!=-1){
        ++Q;
        while(Q--)cout<<0<<' '<<0<<'\n';
        return 0;
    }
    T.build(1,1,n);
    cout<<1<<' '<<T.tree[1].second%n<<'\n';
    while(Q--){
        cin>>x>>y;
        ++x,++y;
        if(x>y)swap(x,y);
        T.update(1,1,n,x,y-1,-a[x]+a[y]);
        swap(a[x],a[y]);
        cout<<1<<' '<<T.tree[1].second%n<<'\n';
    }
    return 0;
}
```
