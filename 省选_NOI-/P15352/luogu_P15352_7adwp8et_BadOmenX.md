学长一种神奇的做法，可以做到线性空间，均摊时间复杂度为 $O(n+q\alpha(n))$。

考虑如何转化一个区间对一个区间连边，将每一个区间看作一个连通块，那么修改就是合并两个连通块。

暴力做法就是直接将两个连通块一一连边，而聪明一点的方法就是倍增并查集。

但是其实可以优化暴力。

考虑什么时候暴力会炸，就是在暴力连边时会将一些已经合并过的点合并，优化方案就是在暴力时跳过这些点，**只合并没有被合并过的点**。

所以再用一个并查集维护每个点往后跳到的第一个没有被合并的点，详细可以看代码实现。

```cpp
#include <bits/stdc++.h>
using namespace std;
int mx[200005],mn[200005];
int fa[200005];
int nxt[200005];
int find(int x)
{
    if(fa[x]==x) return x;
    return fa[x]=find(fa[x]);
}
void merge(int u,int v)
{
    u=find(u),v=find(v);//这里为什么不用判掉相同可以看后面时间复杂度分析部分。
    fa[u]=v;
    mn[v]=min(mn[v],mn[u]);
    mx[v]=max(mx[v],mx[u]);
}
int find2(int x)
{
    if(find(x)!=find(nxt[x])) return nxt[x];//如果下一个数不在同一连通块就直接返回
    return nxt[x]=find2(nxt[x]);
}
int main()
{
    int n,q;
    cin>>n>>q;
    for(int i=1;i<=n;i++)
    {
        nxt[i]=i+1;
        mn[i]=mx[i]=fa[i]=i;
    }
    while(q--)
    {
        int op;
        cin>>op;
        if(op==1)
        {
            int x;
            cin>>x;
            cout<<mn[find(x)]<<" "<<mx[find(x)]<<'\n';
        }
        else
        {
            int l,r,len;
            cin>>l>>r>>len;
            int now=0;
            while(now<len&&l+now<=n&&r+now<=n)
            {
                merge(l+now,r+now);
                int ll=find2(l+now),rr=find2(r+now);//找到最近的不同连通块的下标
                int step=min({ll-(l+now),rr-(r+now),len-now});
                now+=step;
            }
        }
    }
}
```
时间复杂度分析，因为每次找到的都是不同连通块的下标，所以每次合并时一定会使总连通块个数减一，总连通块个数为 $n$，而每次查询区间中只会找到不同的连通块合并，所以总时间复杂度为最坏 $O(n+q\log n)$，均摊 $O(n+q\alpha(n))$。

其实最优的一点是线性空间。
