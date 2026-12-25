非常好题目，使我的 Bitaro 发光。

假如说我们已经选定了 $p_{1\cdots m}$ 这些点，那么期待点肯定是这些点集的重心。根据重心的性质，它的每棵子树都需要满足大小 $\le \dfrac{m}{2}$。大部分情况下重心只有一个。

如果有多个重心，那么从一个重心移动到另一个重心期间距离之和是不能变化的。也就是说，这些重心一定会形成一条路径。我们考虑这条路径的两个端点 $x,y$，那么从 $x,y$ 分出去的子树大小 **应该相等，且均等于 $\dfrac{m}{2}$**。

这也解释了为啥 $m$ 是奇数的时候答案为 1。接下来进行分类讨论：

- $x,y$ 在 LCA 的不同子树上

对于 $x,y$，能够造成贡献的最大 $m$ 为 $2\times \min(siz_x,siz_y)$。考虑 DSU on tree。维护 $val_i$ 表示子树 $siz=i$ 是最大的深度值，同时维护 $val$ 的后缀最大值数组 $suf$。dfs 过程中，先求出重子树的 $val$ 和 $pre$。加入轻子树时，根据这两个数组可以快速维护答案，同时也能快速更新这两个数组。

时间复杂度为 $O(n\log n)$，代码中为了方便 $pre$ 使用树状数组维护，$O(n\log^2n)$。

- $x,y$ 为祖先后代关系

用栈维护整条祖先链上的信息。对于 $x$ 的祖先 $y$，设 $fa_k=y$，能够造成贡献的最大 $m$ 为 $2\times \min(siz_x,n-siz_{k})$。对于 $siz_x\le n-siz_k$ 的情况，可以二分找到最浅的 $k$ 并计算贡献。否则，在最深的满足 $n-siz_k>siz_x$ 的祖先上打个 $dep_x$ 的标记，回溯时再根据标记内容计算贡献并上传标记。

时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=2e5,inf=1e9;

inline int read()
{
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0' || ch>'9')
    {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}

int n,fa[Maxn+5],siz[Maxn+5],son[Maxn+5],dep[Maxn+5];
int ans[Maxn+5],cur,top;
int val[Maxn+5],num[Maxn+5],t[Maxn+5];
int st[Maxn+5],anc[Maxn+5];
vector<int> v[Maxn+5];
#define lowbit(x) (x&-x)

inline void Add(int x,int y) {while(x) t[x]=max(t[x],y),x-=lowbit(x);}
inline void Clear(int x) {while(x) t[x]=-inf,x-=lowbit(x);}
inline int Count(int x) {int res=-inf; while(x<=n) res=max(res,t[x]),x+=lowbit(x); return res;}
inline void dfs1(int x,int f)
{
    fa[x]=f,siz[x]=1,dep[x]=dep[f]+1;
    for(auto y:v[x]) if(y!=f)
    {
        dfs1(y,x),siz[x]+=siz[y];
        if(siz[y]>siz[son[x]]) son[x]=y;
    }
}
inline void dfs2(int x,int f)
{
    if(x>1)
    {
        st[++top]=n-siz[x],anc[top]=f;
        int l=1,r=top+1;
        while(l<r)
        {
            int mid=(l+r)/2;
            if(st[mid]<siz[x]) l=mid+1; else r=mid;
        }
        if(l<=top) ans[siz[x]*2]=max(ans[siz[x]*2],dep[x]-dep[anc[l]]+1);
        if(l>1) val[anc[l-1]]=max(val[anc[l-1]],dep[x]);
    }
    for(auto y:v[x]) if(y!=f) dfs2(y,x);
    if(x>1)
    {
        int k=(n-siz[x])*2; ans[k]=max(ans[k],val[f]-dep[f]+1);
        val[fa[f]]=max(val[fa[f]],val[f]);
        val[f]=-inf,top--;
    }
}
inline void dfs4(int x)
{
    num[siz[x]]=max(num[siz[x]],dep[x]);
    for(auto y:v[x]) if(y!=fa[x]) dfs4(y);
}
inline void dfs5(int x,int tp)
{
    if(tp==1) val[siz[x]]=max(val[siz[x]],dep[x]),Add(siz[x],dep[x]);
    else val[siz[x]]=-inf,Clear(siz[x]);
    for(auto y:v[x]) if(y!=fa[x]) dfs5(y,tp);
}
inline void dfs3(int x,int tp)
{
    for(auto y:v[x]) if(y!=fa[x] && y!=son[x]) dfs3(y,0);
    if(son[x]) dfs3(son[x],1);
    int mx=0;
    for(auto y:v[x]) if(y!=fa[x] && y!=son[x])
    {
        dfs4(y),mx=siz[y];
        for(int i=mx,j=-inf;i>=1;--i)
        {
            j=max(j,num[i]);
            if(j>0 && val[i]>0) ans[i*2]=max(ans[i*2],val[i]+j-2*dep[x]+1);
        }
        For(i,1,mx)
        {
            int k=Count(i);
            if(num[i]>0 && k>0) ans[i*2]=max(ans[i*2],num[i]+k-2*dep[x]+1);
        }
        For(i,1,mx) num[i]=-inf; dfs5(y,1);
    }
    val[siz[x]]=max(val[siz[x]],dep[x]),Add(siz[x],dep[x]);
    if(!tp) dfs5(x,-1);
}

int main()
{
    n=read();
    For(i,1,n) ans[i]=1;
    For(i,1,n-1)
    {
        int a=read(),b=read();
        v[a].push_back(b),v[b].push_back(a);
    }
    dfs1(1,0);
    For(i,0,n) val[i]=num[i]=t[i]=-inf;
    dfs2(1,0);
    For(i,0,n) val[i]=num[i]=t[i]=-inf;
    dfs3(1,0);
    for(int i=n-(n&1);i;i-=2) ans[i]=max(ans[i],ans[i+2]);
    For(i,1,n) if(i&1) printf("1\n"); else printf("%d\n",ans[i]);
    return 0;
}
```
