**后文的时间复杂度分析中没有写并查集的阿克曼反函数**。

模拟赛 T4，竟然还没有题解，我来写一篇。

感觉官解中的做法过于复杂，那么不会哈希和数据结构的小朋友该如何 AC 此题呢？

这里带来一种发现的黑科技，倍增并查集，这道题应该可以算作这个的板子。

普通并查集 $fa_x$ 表示 $x$ 的父亲。

做法是直接一一合并，时间复杂度为 $O(nq)$ 显然超时。

所以考虑倍增并查集，设 $fa_{k,x}$ 表示在 $x$ 后 $2^k$ 个数与 $fa_{k,x}$ 后 $2^k$ 个数一一对应。

考虑怎么合并：在不是叶子节点时，直接从 $k$ 暴力递归到 $k-1$ 合并，递归方法见代码；在是叶子节点时直接更新当前点的 $\max$ 和 $\min$。

在合并之前先判断是否已合并可以保证时间复杂度，因为并查集每层最多 $n$ 个连通块，总共 $k$ 层。

总时间复杂度为 $O(q \log n+n \log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN=200005;
const int MAXK=18;
int fa[MAXK][MAXN];
int mn[MAXN],mx[MAXN];
int n,q;
int find(int k,int x)//与普通并查集相同。
{
    if(fa[k][x]==x) return x;
    return fa[k][x]=find(k,fa[k][x]);
}
void unite(int k,int u,int v)
{
    u=find(k,u);
    v=find(k,v);
    if(u==v) return;//保证时间复杂度。
    fa[k][u]=v;
    if(k>0)
    {
        unite(k-1,u,v);
        unite(k-1,u+(1<<(k-1)),v+(1<<(k-1)));
        //暴力递归合并。
    }
    else
    {
        mn[v]=min(mn[v],mn[u]);
        mx[v]=max(mx[v],mx[u]);
        //叶子节点直接计算答案。
    }
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>q;
    for(int k=0; k<MAXK; k++)
    {
        for(int i=1; i<=n; i++) fa[k][i]=i;
    }
    for(int i=1; i<=n; i++)
    {
        mn[i]=mx[i]=i;
    }
    while(q--)
    {
        int op;
        cin>>op;
        if(op==1)
        {
            int x;
            cin>>x;
            int root=find(0,x);
            cout<<mn[root]<<" "<<mx[root]<<"\n";
        }
        else
        {
            int l,r,len;
            cin>>l>>r>>len;
            if(len<=0) continue;
            int k=__lg(len);
            unite(k,l,r);
            unite(k,l+len-(1<<k),r+len-(1<<k));
            //类似st表的合并方式。
        }
    }
    return 0;
}
```
