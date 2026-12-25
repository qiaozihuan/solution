### 思路

我们考虑贪心选择，假设我们在已有基础上再选了一个活动，我们只用看剩下的活动最多组几个。

容易发现插入了当前活动后，我们只用把原本的一段贡献替换成 $2$ 段新的贡献即可。

我们考虑快速计算当仅考虑包含于 $l\sim r$ 时间内的活动，最多选几个。

容易发现一个贪心：我们每次总是取最小可能的一个右端点对应的活动，然后继续往右处理。

那么我们相当于就是重复 $l\leftarrow\min_{l\le L_j\le r}R_j$ 直到 $l>r$ 为止。

我们不妨把所有时间先离散化了，答案显然不变。

那么考虑建出「猫树」，对猫树上中间一层，假设为 $1\sim n$，分为 $1\sim m$ 和 $m+1\sim n$ 两部分，并且当前的询问 $l\sim r$ 跨过当前分界点。

我们考虑对原本一个活动 $(L,R)$，我们在序列上 $L$ 的位置插入 $R$ 这个元素。

那么我们考虑对所有可能的 $1\le l\le m$，预处理出 $l\sim m$ 的答案以及最后会往外跳到最小哪个 $R$；对所有可能的 $m+1\le r\le n$，预处理出 $m+1\sim r$ 对应的最小可能跳到的 $R$。

这样，我们可以统计入 $l\sim m$ 的答案后，将 $l$ 变为 $l\sim m$ 的跨界 $R$ 和 $m+1\sim r$ 的最小 $R$ 中较小的一个，往右子树递归下去。当任意时刻 $l\ge r$ 时即可直接退出。

这样单次查询即可 $O(\log n)$。

总复杂度即为 $O(n\log n)$，容易通过。

### Code

核心代码很短。

```cpp
uint L[100005],R[100005],A[200005],C[19][200005],P[19][200005],cnt;
voi build(uint L,uint R,uint h)
{
    if(R-L==1)return;
    uint Mid=(L+R)>>1;build(L,Mid,h+1),build(Mid,R,h+1);
    for(uint i=Mid-1,r=Mid,c=0,p=R;i>=L&&~i;i--)
    {
        if(_min(r,A[i]))c=C[h][A[i]]+1,p=P[h][A[i]];else if(r==Mid&&A[i]>=Mid)_min(p,A[i]);
        C[h][i]=c,P[h][i]=p;
    }
    for(uint i=Mid,p=R;i<R;i++)_min(p,A[i]),P[h][i]=p;
}
uint query(uint l,uint r)
{
    uint ans=0;
    for(uint L=0,R=cnt,h=0;l<r;h++)
    {
        uint Mid=(L+R)>>1;
        if(r<Mid){R=Mid;continue;}
        if(l>=Mid){L=Mid;continue;}
        ans+=C[h][l],l=std::min(P[h][l],P[h][r]),ans+=l<=r,L=Mid;
    }
    return ans;
}
std::map<std::pair<uint,uint>,uint>M;
int main()
{
#ifdef MYEE
    freopen("QAQ.in","r",stdin);
    freopen("QAQ.out","w",stdout);
#endif
    uint n,k;scanf("%u%u",&n,&k);
    for(uint i=0;i<n;i++)scanf("%u%u",L+i,R+i),A[i<<1]=L[i],A[i<<1|1]=R[i];
    std::sort(A,A+n*2),cnt=std::unique(A,A+n*2)-A;
    for(uint i=0;i<n;i++)L[i]=std::lower_bound(A,A+cnt,L[i])-A,R[i]=std::lower_bound(A,A+cnt,R[i])-A;
    for(uint i=0;i<cnt;i++)A[i]=cnt;
    for(uint i=0;i<n;i++)_min(A[L[i]],R[i]);
    build(0,cnt,0);
    uint s=query(0,cnt-1);
    if(s<k)return puts("-1"),0;
    M[{0,cnt-1}]=s;
    std::vector<uint>Ans;
    for(uint i=0;i<cnt&&Ans.size()<k;i++)
    {
        auto t=--M.lower_bound({L[i],-1u});
        uint u=t->first.first,v=t->first.second,w=t->second;
        if(v<R[i])continue;
        uint w1=query(u,L[i]);
        uint w2=query(R[i],v);
        if(s+1+w1+w2-w<k)continue;
        s+=1+w1+w2-w,M.erase(t),M[{u,L[i]}]=w1,M[{R[i],v}]=w2,Ans.push_back(i);
    }
    for(auto s:Ans)printf("%u\n",s+1);
    return 0;
}
```
