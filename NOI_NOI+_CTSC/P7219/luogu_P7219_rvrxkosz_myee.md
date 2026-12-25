### 思路

翻转一下问题，设处于同一个合法矩形内的点可以连边，容易发现就是求最大权独立集。

考虑自下往上扫描，记录当 $p$ 列格子**还可以在上面选择**时的当前已没有白船的区间的答案以及 $p$ 列**可能已经有被选择的元素**时当前已没有白船的区间的答案。

分别设为 $f_p$，$g_p$。

则当 $p$ 处增加一颗星时，我们更新

$$g_p\leftarrow\max\{g_p,f_p+c\}$$

当 $p$ 处无白船后，设新区间为 $[l,r]$，我们更新

$$\forall l\le i<p,f_i\leftarrow f_i+\max_{p<j\le r}g_j,g_i\leftarrow g_i+\max_{p<j\le r}g_j$$

$$f_p,g_p\leftarrow\max_{l\le j<p}g_j+\max_{p<j\le r}g_j$$

$$\forall p<i\le r,f_i\leftarrow f_i+\max_{l\le j<p}g_j,g_i\leftarrow g_i+\max_{l\le j<p}g_j$$

最后 $\sum c-\max g$ 即为答案。

对 $f$ 需要区间加、单点查询，对 $g$ 需要单点修改、区间加、区间查 $\max$。显然这些都可以线段树维护。

$n,m$ 同阶，复杂度 $O(n\log n)$。

### Code

因为一开始做复杂了所以 $f$ 也用了线段树维护，后来发现可以直接写一个 BIT 解决。

```cpp
namespace F
{
    const uint Lim=262144;
    ullt W[Lim<<1|1],Tag[Lim<<1|1];
    ullt find(uint l,uint r,uint u=1,uint n=Lim)
    {
        if(l>=r)return 0;
        if(!l&&r==n)return W[u];
        if(l<(n>>1))
            if(r<=(n>>1))return find(l,r,u<<1,n>>1)+Tag[u];
            else return std::max(find(l,n>>1,u<<1,n>>1),find(0,r-(n>>1),u<<1|1,n>>1))+Tag[u];
        else return find(l-(n>>1),r-(n>>1),u<<1|1,n>>1)+Tag[u];
    }
    voi add(uint l,uint r,ullt w,uint u=1,uint n=Lim)
    {
        if(l>=r)return;
        if(!l&&r==n){Tag[u]+=w,W[u]+=w;return;}
        if(l<(n>>1))
            if(r<=(n>>1))add(l,r,w,u<<1,n>>1);
            else add(l,n>>1,w,u<<1,n>>1),add(0,r-(n>>1),w,u<<1|1,n>>1);
        else add(l-(n>>1),r-(n>>1),w,u<<1|1,n>>1);
        W[u]=std::max(W[u<<1],W[u<<1|1])+Tag[u];
    }
};
namespace G
{
    const uint Lim=262144;
    ullt W[Lim<<1|1],Tag[Lim<<1|1];
    ullt find(uint l,uint r,uint u=1,uint n=Lim)
    {
        if(l>=r)return 0;
        if(!l&&r==n)return W[u];
        if(l<(n>>1))
            if(r<=(n>>1))return find(l,r,u<<1,n>>1)+Tag[u];
            else return std::max(find(l,n>>1,u<<1,n>>1),find(0,r-(n>>1),u<<1|1,n>>1))+Tag[u];
        else return find(l-(n>>1),r-(n>>1),u<<1|1,n>>1)+Tag[u];
    }
    voi add(uint l,uint r,ullt w,uint u=1,uint n=Lim)
    {
        if(l>=r)return;
        if(!l&&r==n){Tag[u]+=w,W[u]+=w;return;}
        if(l<(n>>1))
            if(r<=(n>>1))add(l,r,w,u<<1,n>>1);
            else add(l,n>>1,w,u<<1,n>>1),add(0,r-(n>>1),w,u<<1|1,n>>1);
        else add(l-(n>>1),r-(n>>1),w,u<<1|1,n>>1);
        W[u]=std::max(W[u<<1],W[u<<1|1])+Tag[u];
    }
    voi chg(uint p,ullt w,uint u=1,uint n=Lim)
    {
        _max(W[u],w);if(w<Tag[u]||n==1)return;
        w-=Tag[u];
        if(p<(n>>1))chg(p,w,u<<1,n>>1);else chg(p-(n>>1),w,u<<1|1,n>>1);
    }
}
std::vector<uint>A[200005];
std::vector<std::pair<uint,uint> >B[200005];
uint Pre[200005],Nxt[200005];bol S[200005];
uint pre(uint p)
{
    while(p!=Pre[p])p=Pre[p]=Pre[Pre[p]];
    return p;
}
uint nxt(uint p)
{
    while(p!=Nxt[p])p=Nxt[p]=Nxt[Nxt[p]];
    return p;
}
int main()
{
#ifdef MYEE
    freopen("QAQ.in","r",stdin);
    freopen("QAQ.out","w",stdout);
#endif
    uint n,m;ullt ans=0;
    scanf("%u",&n);for(uint i=0,v;i<n;i++)scanf("%u",&v),A[v-1].push_back(i),Pre[i]=Nxt[i]=i;
    scanf("%u",&m);while(m--){uint x,y,c;scanf("%u%u%u",&x,&y,&c),B[y-1].push_back({x-1,c}),ans+=c;}
    for(uint i=0;i<n;i++)
    {
        for(auto p:B[i])G::chg(p.first,p.second+F::find(p.first,p.first+1));
        for(auto p:A[i])
        {
            S[p]=true;
            if(p&&S[p-1])Pre[p]=p-1,Nxt[p-1]=p;
            if(p<n-1&&S[p+1])Nxt[p]=p+1,Pre[p+1]=p;
            uint l=pre(p),r=nxt(p);
            ullt w1=G::find(l,p),w2=G::find(p+1,r+1);
            F::add(l,p+1,w2),F::add(p,r+1,w1),G::add(l,p+1,w2),G::add(p,r+1,w1);
        }
    }
    ans-=G::find(0,n);
    printf("%llu\n",ans);
    return 0;
}
```
