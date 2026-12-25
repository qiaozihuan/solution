### 题意

有 $n$ 个物品，第 $i$ 个物品有 $2$ 个权值 $V_i$ 和 $C_i$，你需要选择一个**仅包含 $[1,n]$** 的数字的，长度为 $m$ 的**不重**序列 $a$，你需要让

$$\sum_{i=1}^m V_{a_i}-\sum_{i=2}^m|C_i-C_{i-1}|$$

最大，输出这个最大值。

### 题解

首先假设 $a_i$ 已经确定了选择了什么元素，但是无法确定排列顺序的情况下，我们想让以下这个和式最小：

$$\sum_{i=2}^m|C_i-C_{i-1}|$$

此时最小值一定是按照 $C$ 从小到大（从大到小）排序之后的结果，证明可以考虑邻项交换，不再赘述。

可以发现，此时答案就是两倍极差，即 $2(C_{\max}-C_{\min})$。

这样我们首先按照 $C$ 从小到大排序，这样后面这些数的贡献就仅会与选择的数的 $C$ 最大值以及 $C$ 最小值有关了。记 $l$ 为选择的所有数的最左边的数，也就是左端点，$r$ 是右端点。

朴素的做法是枚举所有 $r-l+1 \geq m$ 的所有 $[l,r]$，对于这个区间，我们相当于需要求出这个区间内前 $m$ 大的所有数字之和就行了，这个和静态区间第 $k$ 小是本质相同的，使用主席树维护。

在这里可能有人问，诶如果我选择的这 $m$ 个数不包括 $l$ 或者 $r$ 那不就会错误统计了吗？其实不会，因为如果这 $m$ 个数不包括 $l$ 或者 $r$，设这些数选择的区间为 $[l',r']$，相当于我们会在枚举 $[l',r']$ 时统计到，此时一定比 $[l,r]$ 优，所以最优情况已经能够统计到了，不会出现问题。

但是时间复杂度不对啊，是 $O(n^2 \log n)$ 的不能通过。

这个时候不妨考虑决策单调性：随着 $r$ 的递增，$l$ 不会向左移动。

直观来讲这很符合直觉：随着 $r$ 的递增，相当于 $2(C_{\max}-C_{\min})$ 越来越大，但是我们只能选择 $m$ 个数，那么将 $l$ 向右移是很符合直觉的。

现在我们尝试严格说明这一点：

假设 $[l,r]$ 是最优的（即 $r$ 的最优决策点是 $l$），那么当 $r$ 增加到 $r'$ 时，设 $l'$ 为 $r'$ 的最优决策点，我们需要证明 $l' \geq l$。

反证法：如果 $l' < l$，相当于在 $[l',r']$ 前 $m$ 大的数中（不妨设为 $V_{k_1},V_{k_2},\cdots,V_{k_m}$，并且 $k_1,k_2,\cdots,k_m \in [l',r']$），至少存在一个数 $V_{k_i}$ 满足 $k_i \in [l',l)$。（因为向左拓展了，相当于左侧必须有一个你想要的 $V$ 嘛）

因为 $r < r'$，这个数在 $[l',r]$ 中一定也是前 $m$ 大的数，相当于 $[l',r]$ 比 $[l,r]$ 更优，与 $[l,r]$ 的最优性矛盾。

所以决策单调性一定成立，直接上决策单调性分治就行了。时间复杂度 $O(n \log^2 n)$。

记得要离散化。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
constexpr ll N=2e5+5,M=4e6+5,inf=1e18;
struct item{
    ll v,c;
}a[N];
ll cnt,n,m,b[N],ans,f[N];
struct hjt_tree{
    ll siz[M],sum[M],ls[M],rs[M],len,tot,root[N];
    void init(ll l){
        len=l;
    }
    void modify(ll l,ll r,ll pos,ll v,ll &rt){
        ll x=++tot;
        ls[x]=ls[rt];rs[x]=rs[rt];
        sum[x]=sum[rt]+v;siz[x]=siz[rt]+1;
        rt=x;
        if(l==r)return;
        ll m=(l+r)>>1;
        if(pos<=m)modify(l,m,pos,v,ls[x]);
        else modify(m+1,r,pos,v,rs[x]);
    }
    ll query(ll l,ll r,ll lp,ll rp,ll k){
        if(l>r)return 0;
        if(l==r)return b[l]*k;
        ll m=(l+r)>>1;
        if(siz[rs[rp]]-siz[rs[lp]]<=k){
            return sum[rs[rp]]-sum[rs[lp]]+query(l,m,ls[lp],ls[rp],k-(siz[rs[rp]]-siz[rs[lp]]));
        }else{
            return query(m+1,r,rs[lp],rs[rp],k);
        }
    }
    void ins(ll i,ll pos,ll v){
        root[i]=root[i-1];
        modify(1,len,pos,v,root[i]);
    }
    ll req(ll l,ll r,ll k){
        return query(1,len,root[l-1],root[r],k);
    }
}T;
void solve(ll l,ll r,ll L,ll R){
    if(l>r)return;
    ll md=(l+r)>>1,pos=L,val;
    for(int i=L;i<=min(R,md-m+1);i++){
        val=T.req(i,md,m)-2*(a[md].c-a[i].c);
        if(val>f[md]){
            pos=i;
            f[md]=val;
        }        
    }
    solve(l,md-1,L,pos);
    solve(md+1,r,pos,R);
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        f[i]=-inf;
        cin>>a[i].v>>a[i].c;
        //b[i]=a[i].v;
    }
    sort(a+1,a+n+1,[&](item x,item y){return x.c<y.c;});
    for(int i=1;i<=n;i++){
        b[i]=a[i].v;
    }
    sort(b+1,b+n+1);
    cnt=unique(b+1,b+n+1)-b-1;
    T.init(cnt);
    for(int i=1;i<=n;i++){
        a[i].v=lower_bound(b+1,b+cnt+1,a[i].v)-b;
        T.ins(i,a[i].v,b[a[i].v]);
    }
    //cerr<<"OK";
    solve(1,n,1,n);
    ans=-inf;
    for(int i=1;i<=n;i++)ans=max(ans,f[i]);
    cout<<ans<<"\n";
    return 0;
}
```
