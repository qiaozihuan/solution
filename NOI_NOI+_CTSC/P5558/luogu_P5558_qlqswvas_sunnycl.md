不就是查询最长不下降子序列吗？

注意到值域很小（只有 5），那我们可以很轻松地写出一个 DP：设 $f_{i,j}$ 表示当前处理到第 $i$ 条边，子序列结尾的数为 $j$ 的最长长度。

设当前处理的边的长度为 $w$，那么

$$
f_{i,j}=f_{i-1,j},f_{i,w}=\max_{k=1}^w(f_{i-1,k}+1)
$$

显然是可以去掉一维的，可以得到一个 $O(5nq)$ 的做法。

虽然暴力可以水过，但是还是要想正解的，这个 DP 式不好合并，我们换一个 DP 式：$f_{i,j}$ 表示当前状态中不降子序列的起始为 $i$，结尾为 $j$ 的最长长度，转移是这样的：

设左边序列的 DP 式为 $g$，右边序列的 DP 式为 $f$，那么

$$
ans_{i,j}=\max_{k=i}^j\max_{l=k}^j(f_{i,k}+g_{l,j})
$$

可以简化一下，优化一下常数，把 DP 式改成起始的数小于等于 $i$，结尾的数大于等于 $j$ 的最长不降子序列长度，这样转移变成：

$$
ans_{i,j}=\max_{k=i}^j(f_{i,k}+g_{k,j})
$$

然后现在有了这个就可以合并一左一右两个序列的答案了，使用树剖 + 线段树可以轻松通过。

但是树剖 + 线段树这种东西实在是太难写了，我们直接使用倍增，下面把 $i$ 往上跳 $2^j$ 条边的祖先为 $fa_{i,j}$，设 $st1_{i,j}$ 表示从 $i$ 到 $fa_{i,j}$ 所形成的 DP 数组，$st2_{i,j}$ 表示从 $fa_{i,j}$ 到 $i$（注意顺序）所形成的 DP 数组。

这样求出来之后再倍增，可以保证倍增最终合并出来的一定是按顺序做的答案。

具体细节见代码。

```cpp
#include <bits/stdc++.h>
#define fo(i,a,b) for(int i=a;i<=b;i++)
#define fd(i,a,b) for(int i=a;i>=b;i--)
using namespace std;
const int N=3e4+20;
int n,fa[N][16],dep[N],a[N];
vector<pair<int,int> >p[N];
struct node{
    int a[6][6];
    node(){fo(i,1,5)fo(j,1,5)a[i][j]=0;}
    node operator*(node v)
    {
        node ans;//DP转移
        fo(i,1,5)
            fo(j,i,5)
                fo(k,i,j)
                    ans.a[i][j]=max(ans.a[i][j],a[i][k]+v.a[k][j]);
        return ans;
    }
};
void dfs(int x)
{
    for(auto i:p[x])
    {
        int v=i.first,w=i.second;
        if(v==fa[x][0])continue;
        a[v]=w;fa[v][0]=x;dep[v]=dep[x]+1;
        dfs(v);
    }
}
int lca(int u,int v)
{
    if(dep[u]<dep[v])swap(u,v);
    fd(i,15,0)
        if(dep[fa[u][i]]>=dep[v])
            u=fa[u][i];
    if(u==v)return u;
    fd(i,15,0)
        if(fa[u][i]!=fa[v][i])
            u=fa[u][i],v=fa[v][i];
    return fa[u][0];
}
node st1[N][16],st2[N][16];
int ask(int u,int v)
{
    int l=lca(u,v);
    node ans,res;
    fd(i,15,0)
        if(dep[fa[u][i]]>=dep[l])
            ans=ans*st1[u][i],u=fa[u][i];
    fd(i,15,0)
        if(dep[fa[v][i]]>=dep[l])
            res=st2[v][i]*res,v=fa[v][i];//一定要注意顺序
    ans=ans*res;int k=0;
    fo(i,1,5)fo(j,i,5)k=max(k,ans.a[i][j]);
    return k;
}
signed main()
{
    ios::sync_with_stdio(0);cin.tie(0);    
    cin>>n;
    fo(i,1,n-1)
    {
        int u,v,w;cin>>u>>v>>w;
        p[u].push_back({v,w});
        p[v].push_back({u,w});
    }
    dfs(1);
    fo(i,1,n)
    {
        node tmp;fo(j,1,a[i])fo(k,a[i],5)tmp.a[j][k]=1;
        st1[i][0]=st2[i][0]=tmp;
    }
    fo(j,1,15)
        fo(i,1,n)
            fa[i][j]=fa[fa[i][j-1]][j-1],
            st1[i][j]=st1[i][j-1]*st1[fa[i][j-1]][j-1],
            st2[i][j]=st2[fa[i][j-1]][j-1]*st2[i][j-1];//注意顺序
    int q;cin>>q;
    while(q--)
    {
        int u,v;cin>>u>>v;
        cout<<ask(u,v)<<endl;
    }
    return 0;
}
```
