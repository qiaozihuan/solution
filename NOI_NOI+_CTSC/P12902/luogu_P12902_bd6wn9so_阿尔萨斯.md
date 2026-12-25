:::info[题意]
在给定树上加尽可能少的边，在保证树仍是仙人掌树的前提下，不能再加一条边，且不破坏仙人掌树的性质。
:::
# 思路
考虑哪些边可以加，而不破坏仙人掌树的性质，就要先想清楚仙人掌树的性质是什么。根据定义，仙人掌树上的边最多存在于一个环上，那么对于已经在环上的边，我们就不要去碰了。

由于原图已经是一棵仙人掌树，可以视为树的变种。我们知道树有这样一个性质：增加一条边后，会形成新的环，环上的边由**新增边**和**新增边两端点在树上的简单路径上的边**组成。我们不用太深究这个性质在仙人掌树上的表现，只需要能够想到，新增变两端在树上的简单路径上如果有环，那么这个环就会和新形成的环重叠，进而导致出现有边在多于一个环上。因此，新增的边之间只能有一条简单路径，不能有环。

很自然地，我们能够想到处理仙人掌树的~~妙妙工具~~几乎是量身打造的数据结构——圆方树。在圆方树上，将每个点双连通分量上的点都连向一个新建的点（称为方点，原图上的点称为圆点），则每个环上的所有点都会连向同一个方点，这个方点的度数**大于二**；每条不在环上的边的两端点都会连向同一个方点，这个方点的度数**恰等于二**。由于我们不希望去碰原有的环，于是将度数大于二的方点删掉，也就是在处理圆方树时不访问就好了。那么，剩下的图就是原图中的树形子图构成的圆方森林了。而且这个圆方森林中的圆方树和原树形态几乎一模一样，只是每两个圆点中插入了一个方点而已。你可以画个图试试。

接下来是树形动态规划的工作了。注意到长度在圆方树上等于二，在原图等于一的边可以不成环，长度在圆方树上大于二的边则需要成环，否则这条长链的两端可以新增边而不破坏仙人掌树的性质。别忘了，两条长度为二的儿子链可以组成一条长度为四的儿子链，也是要连成环的。因此，每个点都最多保留一个长度为二的儿子链，其他儿子链则需要成环。如果剩下一个儿子链，且还有父节点，则回溯往上传，让父节点来解决这条长链；如果没有父节点了，就需要当场处理这条链。注意这里可能出错：如果这个儿子链长度为二，且没有被保留的长度为二的儿子链，那么不需要成环；但是如果有被保留的儿子链的话，需要成环。

看代码吧：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define MOD 998244353
#define ll long long
inline ll read()
{
	ll s=0,t=1;
	char c=getchar();
	while(c<'0'||c>'9')
	{
		if(c=='-')t*=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')
	{
		s=(s<<3)+(s<<1)+c-'0';
		c=getchar();
	}
	return s*t;
}
ll n,m,dfn[300005],low[300005],tot,cnt,siz[300005],road[300005],fa[300005],dep[300005];
vector<ll>e[300005],ed[300005];
vector<pair<ll,ll>>answer;
stack<ll>S;
void tj(ll x,ll from)
{
    cnt++;
    dfn[x]=low[x]=cnt;
    S.push(x);
    for(auto to:e[x])
    {
        if(to==from)continue;
        if(dfn[to]==0)
        {
            tj(to,x);
            low[x]=min(low[x],low[to]);
            if(low[to]>=dfn[x])
            {
                tot++;
                siz[tot]=0;
                while(true)
                {
                    ll now=S.top();
                    siz[tot]++;
                    ed[tot].push_back(now);
                    ed[now].push_back(tot);
                    S.pop();
                    if(now==to)break;
                }
                siz[tot]++;
                ed[tot].push_back(x);
                ed[x].push_back(tot);
            }
        }
        else low[x]=min(low[x],dfn[to]);
    }
}
ll build(ll x,ll from)
{
    ll res=0,sta=0;
    fa[x]=from;
    dep[x]=dep[from]+1;//这俩变量好像也没什么用，只拿来记录有没有搜过了
    if(x>n&&siz[x]>2)return 0;
    for(auto to:ed[x])
    {
        if(to==from)continue;
        if(to>n&&siz[to]>2)continue;
        ll p=build(to,x);
        if(dep[p]==dep[x]+2&&sta==0)//保留
        {
            sta=p;
        }
        else
        {
            if(res==0)res=p;
            else
            {
                answer.push_back(pair(p,res));
                res=0;
            }
        }
    }
    if(from==0&&res!=0)
    {
        if(sta!=0)
        {
            answer.push_back(pair(sta,res));
            sta=res=0;
        }
        else
        {
            if(dep[res]>dep[x]+2)
            {
                answer.push_back(pair(x,res));
                res=0;
            }
        }
    }
    if(res==0)res=(sta!=0?sta:x);
    return res;
}
int main()
{
    n=read();
    m=read();
    tot=n;
    cnt=0;
    if(n==0&&m==0)return 0;
    for(ll i=1;i<=m;i++)
    {
        ll x;
        x=read();
        for(ll j=1;j<=x;j++)
        {
            road[j]=read();
            if(j>1)
            {
                e[road[j]].push_back(road[j-1]);
                e[road[j-1]].push_back(road[j]);
            }
        }
    }
    for(ll i=1;i<=n;i++)
    {
        if(dfn[i]==0)
        {
            while(!S.empty())S.pop();
            tj(i,0);
        }
    }
    for(ll i=1;i<=n;i++)
    {
        if(dep[i]==0)build(i,0);
    }
    printf("%lld\n",answer.size());
    for(auto i:answer)
    {
        printf("%lld %lld\n",i.first,i.second);
    }
    for(ll i=1;i<=n;i++)
    {
        dfn[i]=low[i]=fa[i]=dep[i]=0;
        e[i].clear();
    }
    for(ll i=1;i<=tot;i++)
    {
        ed[i].clear();
    }
    answer.clear();
    main();
}
```
