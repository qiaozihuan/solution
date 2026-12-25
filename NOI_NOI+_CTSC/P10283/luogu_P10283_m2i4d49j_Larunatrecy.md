考虑一个无限大的字典树，那么这 $n$ 个串各代表了一个终止节点，我们每次可以花费一个代价把一个终止节点移动到某个儿子，使得最终任意两个终止节点不构成祖先关系。

考虑自底向上贪心，我们每次可以选择以下两种决策：

- 注意到每个时刻当前字典树的叶子恰好有一个终止节点，我们可以选择一个子树内的叶子，给这个叶子建两个儿子，并且把当前终止节点和叶子上的终止节点移动上去，代价是 $d+2$，其中 $d$ 为到叶子的距离。
- 选择一个子树内的，恰好有一个儿子的节点，给这点新建一个儿子，然后把当前终止节点移上去，代价是 $d+1$。

维护所有可能的决策，每次用最小代价的决策更新即可，决策的合并可以用可并堆，复杂度 $O(N\log N)$，其中 $N$ 为所有串的总长度和。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
template <typename T>inline void read(T &x)
{
    x=0;char c=getchar();bool f=0;
    for(;c<'0'||c>'9';c=getchar())f|=(c=='-');
    for(;c>='0'&&c<='9';c=getchar())x=(x<<1)+(x<<3)+(c^48);
    x=(f?-x:x);
}
const int N = 5e6+7;
int tot=1;
char s[N];
int tr[N][2],cnt[N],d[N];
int ans=0;
#define PII pair<int,int>
#define mk(x,y) make_pair(x,y)
int rot[N],lson[N],rson[N],idx=0,dis[N];
PII val[N];
int Merge(int x,int y)
{
	if(!x||!y)return x+y;
	if(val[x]>val[y])swap(x,y);
	if(dis[lson[x]]<dis[rson[x]]) swap(lson[x],rson[x]);
	dis[x]=dis[rson[x]]+1;
	rson[x]=Merge(rson[x],y);
	return x;
}
void dfs(int x)
{
    if(!tr[x][0]&&!tr[x][1])
    {
        int u=++idx;
        val[u]=mk(d[x]+2,x);
        rot[x]=u;
    }
    else if(!tr[x][0]||!tr[x][1])
    {
        int u=++idx;
        val[u]=mk(d[x]+1,x);
        rot[x]=u;
    }
    for(int c=0;c<=1;c++)
    if(tr[x][c])
    {
        d[tr[x][c]]=d[x]+1;
        dfs(tr[x][c]);
        rot[x]=Merge(rot[x],rot[tr[x][c]]);
    }
    if(!tr[x][0]&&!tr[x][1])cnt[x]--;
    while(cnt[x])
    {
        cnt[x]--;
        int u=rot[x],p=val[u].second;
        ans+=val[u].first-d[x];
        rot[x]=Merge(lson[u],rson[u]);
        if(!tr[p][0]&&!tr[p][1])
        {
            tr[p][0]=++tot;d[tot]=d[p]+1;
            int v=++idx;
            val[v]=mk(d[tot]+2,tot);
            rot[x]=Merge(rot[x],v);
            tr[p][1]=++tot;d[tot]=d[p]+1;
            v=++idx;
            val[v]=mk(d[tot]+2,tot);
            rot[x]=Merge(rot[x],v);
        }
        else
        {
            if(!tr[p][0])tr[p][0]=++tot,d[tot]=d[p]+1;
            if(!tr[p][1])tr[p][1]=++tot,d[tot]=d[p]+1;
            int v=++idx;
            val[v]=mk(d[tot]+2,tot);
            rot[x]=Merge(rot[x],v);
        }
    }
}
int main()
{
    //freopen("a.in","r",stdin);
    int n;
    read(n);
    for(int i=1;i<=n;i++)
    {
        scanf("%s",s+1);
        int p=1,m=strlen(s+1);
        for(int j=1;j<=m;j++)
        {
            int c=s[j]-'0';
            if(!tr[p][c])tr[p][c]=++tot;
            p=tr[p][c];
        }
        cnt[p]++;
    }
    dfs(1);
    cout<<ans;
    return 0;
}
```
