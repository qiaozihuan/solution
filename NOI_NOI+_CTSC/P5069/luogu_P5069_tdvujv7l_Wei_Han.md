小清新 Ynoi，我又忘了什么被我放进任务计划里的了。

发现操作很奇怪，每次减小最大值及其左右，考虑分析性质。

能够发现，最大值及其左右的大小关系是永远不会改变的，那么，我们操作的顺序只取决于选择最大值的顺序，但是如果我们将操作序列重排一下，那么每一次操作就是将最大值及其左右清 $0$，并且操作次数加最大值。

此时，我们将原问题转化为找出序列不相邻的最大值子序列，答案即所有数之和。

因为每个位置的影响只有左右，对于一个区间来说，在其内部计算完成后有用的只有左右端点，考虑线段树上维护。

设 $s_{0/1/2/3}$ 表示当前区间左右都被清空，右端点被清空，左端点被清空，左右都未被清空，区间内的最大值和，答案即根的 $s_0$，因为左右端点被清空可能是选择了自己，因此再记录 $\text{lm}_{0/1/2/3}$ 表示左端点在上述情况下自己是否被选，$\text{rm}_{0/1/2/3}$ 同理。

合并时，我们只需要特别处理中间部分左右都选的情况，选择 $a_{\text{mid}}$ 和 $a_{\text{mid+1}}$ 中较大一个，例如：

当前 $\text{lm}_{\text{ls},1} = \text{rm}_{\text{rs},2} = 1$，中间两个点都被选了，然后比较 $a_{\text{mid}} $ 和 $a_{\text{mid+1}}$ 的大小：

- $a_{\text{mid}} \ge a_{\text{mid+1}}$，因为此时大区间的左右端点均未被选，所以 $s_{\text{rt},3} = s_{\text{ls},1} + s_{\text{rs},3}$，让右儿子选择左端点未被选择的情况即可，再更新大区间的左右端点是否被选。

-  $a_{\text{mid}} < a_{\text{mid+1}}$ 的情况，选择左儿子均未被清空，右儿子选左端点的情况即可。

复杂度 $O(n\log n)$。

```cpp
const ll N=1e6+5,M=2e4+5;
ll n,a[N],q;
struct SGT{ll s[4],lm[4],rm[4];}tree[N<<2];
#define rt tree[root]
#define ls tree[root<<1]
#define rs tree[root<<1|1]
inline void pushup(ll root,ll l,ll r)
{
    ll mid=l+r>>1;
    /*
    0 左右都管
    1 左不管 右管
    2 右不管 左管
    3 左右都不管
    */
    if(ls.rm[0]&&rs.lm[0])
        if(a[mid]>=a[mid+1]) rt.s[0]=ls.s[0]+rs.s[1],rt.lm[0]=ls.lm[0],rt.rm[0]=rs.rm[1];
        else rt.s[0]=ls.s[2]+rs.s[0],rt.lm[0]=ls.lm[2],rt.rm[0]=rs.rm[0];
    else rt.s[0]=ls.s[0]+rs.s[0],rt.lm[0]=ls.lm[0],rt.rm[0]=rs.rm[0];
    if(ls.rm[1]&&rs.lm[0])
        if(a[mid]>=a[mid+1]) rt.s[1]=ls.s[1]+rs.s[1],rt.rm[1]=rs.rm[1];
        else rt.s[1]=ls.s[3]+rs.s[0],rt.rm[1]=rs.rm[0];
    else rt.s[1]=ls.s[1]+rs.s[0],rt.rm[1]=rs.rm[0];
    if(ls.rm[1]&&rs.lm[2])
        if(a[mid]>=a[mid+1]) rt.s[3]=ls.s[1]+rs.s[3];
        else rt.s[3]=ls.s[3]+rs.s[2];
    else rt.s[3]=ls.s[1]+rs.s[2];
    if(ls.rm[0]&&rs.lm[2])
        if(a[mid]>=a[mid+1]) rt.s[2]=ls.s[0]+rs.s[3],rt.lm[2]=ls.lm[0];
        else rt.s[2]=ls.s[2]+rs.s[2],rt.lm[2]=ls.lm[2];
    else rt.s[2]=ls.s[0]+rs.s[2],rt.lm[2]=ls.lm[0];
}
inline void build(ll root,ll l,ll r){if(l==r) return rt.s[0]=a[l],rt.lm[0]=rt.rm[0]=1,void();ll mid=l+r>>1;build(root<<1,l,mid),build(root<<1|1,mid+1,r);pushup(root,l,r);}
inline void upd(ll root,ll l,ll r,ll x){if(l==r) return rt.s[0]=a[l],void();ll mid=l+r>>1;if(x<=mid) upd(root<<1,l,mid,x);else upd(root<<1|1,mid+1,r,x);pushup(root,l,r);}
signed main(){
    read(n);fo(1,i,n) read(a[i]);build(1,1,n);
    ll x,y;read(q);fo(1,i,q) read(x,y),a[x]=y,upd(1,1,n,x),wr(tree[1].s[0]),pr;
    return 0;
}
```
