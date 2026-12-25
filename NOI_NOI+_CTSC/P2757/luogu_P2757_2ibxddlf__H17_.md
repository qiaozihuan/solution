## 题目分析

给定一个 $1\sim n$ 的排列，求是否有长度至少为 $3$ 的等差的子序列。

显然只要存在比 $3$ 更长的等差子序列就一定存在长为 $3$ 的，同理如果不存在长为 $3$ 的等差子序列就一定不存在比 $3$ 更长的。

所以问题转化为是否可以求一个长度为 $3$ 的等差子序列。

我们注意到是长度为 $3$，考虑枚举中间位置 $x$。

这时候我们要在 $1\sim (x-1),(x+1)\sim n$ 这两段找等差的两个数。此时不妨把 $a_1\sim a_{x-1}$ 的颜色钦定为 $-1$，$a_{x+1}\sim a_{n}$ 的颜色钦定为 $1$。

注意到我们问题可以转化为找一对数 $(a_x-k,a_x+k)$，且两者颜色不同。

考虑从 $a_x-1,a_x+1$ 开始扩展。那如果 $k$ 时被找到，说明 $1\sim (k-1)$ 都不存在，即出现了一个以 $a_x$ 为回文中心，$k-1$ 为半径的回文串。

我们不妨找判断有无回文子串。

由于枚举了中间数，需要修改颜色，使用线段树维护哈希即可。

时间复杂度 $O(T\times n\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
//#define int long long 
using namespace std;
constexpr int N=5e5+1,B=13,p=1e4+7;
int T,n,a[N],root,tot,ans,qp[N];
struct SegmentTreeNode{
    int l,r,ls,rs,val1,val2;
    SegmentTreeNode(int l=0,int r=0,int ls=0,int rs=0,int val1=0,int val2=0):l(l),r(r),ls(ls),rs(rs),val1(val1),val2(val2){}
}f[N<<1];
__inline void pushup(int cur){
    f[cur].val1=f[f[cur].ls].val1*qp[f[f[cur].rs].r-f[f[cur].rs].l+1]+f[f[cur].rs].val1,
    f[cur].val2=f[f[cur].rs].val2*qp[f[f[cur].ls].r-f[f[cur].ls].l+1]+f[f[cur].ls].val2;
    f[cur].val1%=p,f[cur].val2%=p;
    return;
}
void build(int l,int r,int&cur){
    f[cur=(++tot)]=SegmentTreeNode(l,r,0,0,0,0);
    if(l==r){
        f[cur].val1=f[cur].val2=1;
        return;
    }
    int mid=(l+r)>>1;
    build(l,mid,f[cur].ls),build(mid+1,r,f[cur].rs);
    return pushup(cur);
}
void modify(int pos,int cur){
    if(f[cur].l==f[cur].r){
        f[cur].val1=f[cur].val2=2;
        return;
    }
    int mid=(f[cur].l+f[cur].r)>>1;
    if(pos<=mid)
        modify(pos,f[cur].ls);
    else
        modify(pos,f[cur].rs);
    return pushup(cur);
}
int query1(int l,int r,int cur){
    if(l<=f[cur].l&&f[cur].r<=r)
        return f[cur].val1;
    int mid=(f[cur].l+f[cur].r)>>1,ret=0;
    if(l<=mid)
        ret=query1(l,r,f[cur].ls);
    if(mid<r)
        ret=ret*qp[min(f[f[cur].rs].r,r)-f[f[cur].rs].l+1]+query1(l,r,f[cur].rs);
    ret%=p;
    return ret;
}
int query2(int l,int r,int cur){
    if(l<=f[cur].l&&f[cur].r<=r)
        return f[cur].val2;
    int mid=(f[cur].l+f[cur].r)>>1,ret=0;
    if(mid<r)
        ret=query2(l,r,f[cur].rs);
    if(l<=mid)
        ret=ret*qp[f[f[cur].ls].r-max(f[f[cur].ls].l,l)+1]+query2(l,r,f[cur].ls);
    ret%=p;
    return ret;
}
void Main(){
    tot=ans=0;
    cin>>n;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    build(1,n,root);
    for(int i=1;i<=n;i++){
        modify(a[i],root);
        int dis=min(n-a[i],a[i]-1);
        ans|=(query1(a[i]-dis,a[i]+dis,root)^query2(a[i]-dis,a[i]+dis,root));
    }
    cout<<(ans?"Y\n":"N\n");
    return;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr);
    qp[0]=1;
    for(int i=1;i<N;i++)
        qp[i]=qp[i-1]*B%p;
    for(cin>>T;T;--T)
        Main();
    return 0;
}
```
