### [[THUPC2024] 转化](https://www.luogu.com.cn/problem/P105440)

我们先把所有边扔一块建图，跑强连通分量缩点，然后分析一下：

- 如果某一种转化方式有 $\ge 2$ 条边连向自己所在 `scc`，那么我们不断走这种转化可以让该 `scc` 内部每个物品达到无限种，接着所有在 `DAG` 上这个 `scc` 可以到达的物品也都是无限种。
- 如果某一种转化方式有至少一条边连向自己所在 `scc`，且至少有一条边连向别的 `scc`，那么不断在这里转圈就会导致这条连向外边的 `scc` 产生无限个物品。
- 剩下的转化方式就是有且只有一条连向自己所在 `scc`，以及只向外部连的，注意到如果不是无穷的话只会使用这两种边，那么我们只保留这些边，在 `DAG` 上倒着 `DP` 出来 $F_{i,j}$ 表示物品 $i$ 最多转化出 $j$ 个物品 $j$，以及 $G_i$ 表示最多生成物品 $i$ 的数量。

接着，如果 $G_i>0$，就把该 `scc` 第一、二种边连向的 `scc` 标成无限，然后把所有无限的节点的后继都也改成无限即可。

复杂度 $O(n^2m)$，注意到 $F,G$ 可能会很大，最大是竞赛图时，此时不会超过 $2^n$，因此用 `__int128` 可以存下。

```cpp
#include <bits/stdc++.h>
using namespace std;
template <typename T>inline void read(T &x)
{
    x=0;char c=getchar();bool f=0;
    for(;c<'0'||c>'9';c=getchar())f|=(c=='-');
    for(;c>='0'&&c<='9';c=getchar())x=(x<<1)+(x<<3)+(c-'0');
    x=(f?-x:x);
}
const int N = 1005;
const int M = 1005;
vector<int> transport[N];
int K[M];
vector<int> seq[M];
vector<int> G[N];
int dfn[N],low[N],ins[N],num=0;
vector<int> scc[N];
stack<int> st;
int bel[N],cnt=0;
int n,m;
void tarjan(int x)
{
	dfn[x]=low[x]=++num;
	st.push(x);
	ins[x]=1;
	for(int y:G[x])
	{
		if(!dfn[y])
		{
			tarjan(y);
			low[x]=min(low[x],low[y]);
		}
		else if(ins[y])
		{
			low[x]=min(low[x],dfn[y]);
		}
	}
	if(dfn[x]==low[x])
	{
		cnt++;
		int y;
		do
		{
			y=st.top();
			st.pop();
			ins[y]=0;
			bel[y]=cnt;
			scc[cnt].push_back(y);
		}while(x!=y);
	}
}
int tim[N],ord[N],pos[N],tot=0;
int deg[N];
vector<int> T[N];
typedef long long LL;
typedef __int128 BIG;
BIG f[N],S[N],C[N];
int type[N];
BIG Ans[N];
int bin[N];
void solve(int x)
{
    for(int i=1;i<=tot;i++)f[i]=0;
    f[x]=1;
    for(int i=pos[x]-1;i>=1;i--)
    {
        int u=ord[i];
        for(int y:scc[u])
        for(int j:transport[y])
        if(bin[j]==0)
        {
            BIG sum=0;
            for(int z:seq[j])
            sum+=f[bel[z]];
            f[u]=max(f[u],sum);
        }
    }
    for(int i=1;i<=tot;i++)
    Ans[x]+=f[i]*S[i];
}
int fro[N];
bool inf[N];
void write(BIG x)
{
    if(x>=10)write(x/10);
    putchar(x%10+'0');
}
int main()
{
    read(n);read(m);
    for(int i=1;i<=n;i++)read(C[i]);
    for(int i=1;i<=m;i++)
    {
        int x;
        read(x);
        fro[i]=x;
        read(K[i]);
        for(int j=1;j<=K[i];j++)
        {
            int y;
            read(y);
            seq[i].push_back(y);
            G[x].push_back(y);
        }
        transport[x].push_back(i);
    }
    queue<int> q;
    for(int i=1;i<=n;i++)
    if(!dfn[i])tarjan(i);
    for(int i=1;i<=n;i++)S[bel[i]]+=C[i];
    for(int x=1;x<=n;x++)
    for(int y:G[x])
    {
        if(bel[x]!=bel[y])
        {
            T[bel[x]].push_back(bel[y]);
            deg[bel[y]]++;
        }
    }
    for(int i=1;i<=m;i++)
    {
        bool flag=1,flag2=0;
        int s=fro[i];
        for(int y:seq[i])
        {
            if(bel[s]==bel[y])bin[i]++;
        }
    }
    for(int i=1;i<=cnt;i++)if(!deg[i])q.push(i);
    while(!q.empty())
    {
        int x=q.front();
        ord[++tot]=x;
        pos[x]=tot;
        q.pop();
        for(int y:T[x])
        {
            deg[y]--;
            if(!deg[y])q.push(y);
        }
    }
    for(int x=1;x<=cnt;x++)
    {
        solve(x);
    }
    for(int u=1;u<=tot;u++)
    if(Ans[u]>0)
    {
        for(int y:scc[u])
        for(int i:transport[y])
        {
            if(bin[i]>1)inf[u]=1;
            if(bin[i]>0&&bin[i]<K[i])
            {
                for(int z:seq[i])
                if(bel[z]!=u)inf[bel[z]]=1;
            }
        }
    }
    for(int i=1;i<=tot;i++)if(inf[i])q.push(i);
    while(!q.empty())
    {
        int x=q.front();
        q.pop();
        for(int y:T[x])
        {
            if(!inf[y])
            {
                inf[y]=1;
                q.push(y);
            }
        }
    }
    for(int i=1;i<=n;i++)
    {
        if(inf[bel[i]])printf("infinity\n");
        else
        {
            write(Ans[bel[i]]);
            printf("\n");
        }
    }
    return 0;
}

```
