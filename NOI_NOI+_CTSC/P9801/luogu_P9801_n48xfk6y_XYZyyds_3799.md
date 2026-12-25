$\text{upd}$：修正了错别字并更换了部分字体。

## 题意

有一些骑士要按照预约时间段拜访国王，如果有时间冲突，后到的骑士要等前面的拜访全部结束。支持三种操作：新增骑士、取消已有骑士的预约，查询 $t$ 时刻到达的公主拜访国王的最小等待时间。

## 思路

本题需要支持快速单点修改、区间查询操作，考虑使用线段树维护。

对于每个节点维护一个二元组 $(\texttt{maxx},\texttt{sum})$：

- $\texttt{sum}$：当前区间内所有骑士的拜访时间之和；
- $\texttt{maxx}$：当前区间内所有骑士按顺序拜访完国王后的最终结束时刻。

令 $\texttt{lsum},\texttt{rsum}$ 分别为左右子节点的 $\texttt{sum}$，$\texttt{lmaxx},\texttt{rmaxx}$ 分别为左右子节点的 $\texttt{maxx}$。

可以得到合并规则 $\texttt{sum}=\texttt{lsum}+\texttt{rsum}$，这个没什么好解释的。

$\texttt{maxx}=\max(\texttt{lmaxx}+\texttt{rsum},\texttt{rmaxx})$，两个参数分别对应**左子树结束时间超过右子树开始时间，右子树所有拜访往后顺延**和**左子树结束时间未超过右子树开始时间**两种情况。

在查询时，由于骑士按时间先后顺序拜访，因此查询必须先左后右。递归查询右子树时，需要传入左子树计算出的结束时间作为前置时间，保证逻辑正确。

按照上述规则实现即可，最终答案为 $\max(0,\texttt{maxx}_{1,t}-t)$。

## 代码实现

```cpp
#include <iostream>
#define int long long
using namespace std;
int n=1000000,q,sum[4000001],maxx[4000001],t[300001],d[300001],x;
char op;
void build(int id,int l,int r)
{
    sum[id]=0;
    maxx[id]=0;
    if(l==r) return;
    int mid=(l+r)/2;
    build(id*2,l,mid);
    build(id*2+1,mid+1,r);
    sum[id]=sum[id*2]+sum[id*2+1];
    maxx[id]=max(maxx[id*2]+sum[id*2+1],maxx[id*2+1]);
    return;
}
int query(int id,int l,int r,int x,int y,int pre)
{
    if(x<=l&&r<=y)
    {
        return max(maxx[id],sum[id]+pre);
    }
    int mid=(l+r)/2;
    long long ans=0;
    if(x<=mid) ans=max(ans,query(id*2,l,mid,x,y,pre));
    if(y>mid) ans=max(ans,query(id*2+1,mid+1,r,x,y,ans));
    return ans;
}
void update(int id,int l,int r,int pos,int v)
{
    if(l==r)
    {
        sum[id]=v;
        maxx[id]=l+v;
        return;
    }
    int mid=(l+r)/2;
    if(pos<=mid) update(id*2,l,mid,pos,v);
    else update(id*2+1,mid+1,r,pos,v);
    sum[id]=sum[id*2]+sum[id*2+1];
    maxx[id]=max(maxx[id*2]+sum[id*2+1],maxx[id*2+1]);
    return;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    build(1,1,n);
    cin>>q;
    for(int i=1;i<=q;i++)
    {
        cin>>op;
        if(op=='+')
        {
            cin>>t[i]>>d[i];
            update(1,1,n,t[i],d[i]);
        }
        else if(op=='-')
        {
            cin>>x;
            update(1,1,n,t[x],0);
        }
        else
        {
            cin>>x;
            cout<<max(0ll,query(1,1,n,1,x,0)-x)<<"\n";
        }
    }
    return 0;
}
```
