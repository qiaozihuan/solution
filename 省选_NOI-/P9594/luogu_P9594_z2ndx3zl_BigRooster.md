模拟赛的线段树优化 DP 双倍经验。

## 题意

选择总权值最大的区间，使得两两颜色相同或不交。

## 思路

考虑 DP，先把所有区间按照左端点排序，然后先尝试令 $f_i$ 表示考虑到 $i$，且必须选 $i$ 的最优答案，则可以方便地处理区间相离和相交的情况，但是不同的是，包含的处理较为困难，因为如果我们允许从 $l_j<l_i,r_j>r_i$ 的 $j$ 向 $i$ 转移，那么之后我们从 $i$ 向下一个位置转移的时候，我们无法判断那个 $r_j$ 有多大，也就无法通过 DP 状态判断限制范围，所以考虑修改状态，既然无法判断 $r_j$，我们就把它设到状态里，令 $f_i$ 改为表示被覆盖的最右的点为 $i$ 时的最优答案，这样就可以处理包含了。不过这产生了一个新的问题，我们无法判断这个 $i$ 的颜色，所以改为令 $f_{i,j}$ 表示最右点为 $i$，颜色为 $j$ 的最优答案。由于区间个数是 $n$，所以一个点的实际有效颜色数是 $O(1)$ 的，将所有值离散化之后，复杂度仍然是正确的。

考虑转移，我们仍然按照区间枚举，并分成相离，相交和包含。对于区间相离，我们可以任意选择结尾颜色，即 $\max\max f_{last,j}\to f_{i,c},last<l_i$，对于区间相交，只允许从 $c$ 转移，即 $\max f_{last,c}\to f_{i,c}$，对于包含，发现 $w_i$ 会对所有未转移的 $f_{next,c}$ 产生贡献，所以 $w_i\to f_{next,c},next>r_i$。发现上述操作都能用线段树做。

离散化+动态开点，时间复杂度 $O(n\log n)$。

:::info[代码]

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,len;
vector<tuple<int,int,int,int>>a;
vector<int>f;
int val[3200010];
int tag[3200010];
int ch[3200010][2];
int rt[100010],id;
void pushdown(int p)
{
    if(!tag[p]) return;
    if(ch[p][0]) val[ch[p][0]]+=tag[p],tag[ch[p][0]]+=tag[p];
    if(ch[p][1]) val[ch[p][1]]+=tag[p],tag[ch[p][1]]+=tag[p];
    tag[p]=0;
}
int opttt=0;
void insert(int &p,int l,int r,int i,int x)
{
    if(!p) p=++id;
    if(l==r)
    {
        val[p]=max(val[p],x);
        return;
    }
    pushdown(p);
    int mid=(l+r)>>1;
    if(i<=mid) insert(ch[p][0],l,mid,i,x);
    else insert(ch[p][1],mid+1,r,i,x);
    val[p]=max(val[ch[p][0]],val[ch[p][1]]);
}
void add(int &p,int l,int r,int lx,int rx,int x)
{
    if(lx>rx) return;
    if(!p) p=++id;
    if(lx<=l&&r<=rx)
    {
        val[p]+=x;
        tag[p]+=x;
        return;
    }
    pushdown(p);
    int mid=(l+r)>>1;
    if(lx<=mid) add(ch[p][0],l,mid,lx,rx,x);
    if(rx>mid) add(ch[p][1],mid+1,r,lx,rx,x);
    val[p]=max(val[ch[p][0]],val[ch[p][1]]);
}
int query(int p,int l,int r,int lx,int rx)
{
    if(lx>rx) return 0;
    if(!p) return 0;
    if(lx<=l&&r<=rx) return val[p];
    pushdown(p);
    int mid=(l+r)>>1;
    int res=0;
    if(lx<=mid) res=query(ch[p][0],l,mid,lx,rx);
    if(rx>mid) res=max(res,query(ch[p][1],mid+1,r,lx,rx));
    return res;
}
main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n;
    a.resize(n+1);
    vector<int>lsp,lsc;
    for(int i=1,l,r,c,w;i<=n;i++)
        cin>>l>>r>>c>>w,lsp.push_back(l),lsp.push_back(r),lsc.push_back(c),a[i]={l,r,c,w};
    sort(lsp.begin(),lsp.end());
    sort(lsc.begin(),lsc.end());
    lsp.erase(unique(lsp.begin(),lsp.end()),lsp.end());
    lsc.erase(unique(lsc.begin(),lsc.end()),lsc.end());
    m=lsc.size(),len=lsp.size();
    for(int i=1;i<=n;i++)
        get<0>(a[i])=lower_bound(lsp.begin(),lsp.end(),get<0>(a[i]))-lsp.begin()+1,
        get<1>(a[i])=lower_bound(lsp.begin(),lsp.end(),get<1>(a[i]))-lsp.begin()+1,
        get<2>(a[i])=lower_bound(lsc.begin(),lsc.end(),get<2>(a[i]))-lsc.begin()+1;
    sort(a.begin()+1,a.end(),[](tuple<int,int,int,int>x,tuple<int,int,int,int>y)->bool
    {
        return get<0>(x)<get<0>(y)||(get<0>(x)==get<0>(y)&&get<1>(x)<get<1>(y));
    });
    int ans=0;
    vector<vector<int>>cl(len+1);
    for(int i=1,j=1,pre=0;i<=n;i++)
    {
        auto [l,r,c,w]=a[i];
        for(;j<l;j++)
            for(auto it:cl[j])
                pre=max(pre,query(rt[it],1,len,1,l-1));
        cl[r].push_back(c);
        int tmp=max(pre,query(rt[c],1,len,1,r))+w;
        ans=max(ans,tmp);
        insert(rt[c],1,len,r,tmp);
        add(rt[c],1,len,r+1,len,w);
        ans=max(ans,val[rt[c]]);
    }
    cout<<ans;
}
```

:::
