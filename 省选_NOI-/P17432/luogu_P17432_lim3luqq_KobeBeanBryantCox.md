# P17432 [LBA-OI R5 B] 彼方的她 题解

验题人题解。

[题目传送门](https://www.luogu.com.cn/problem/P17432)。

## 题意

$n$ 点 $m$ 边的无向图，边权 $w$。从 $n$ 走到 $1$，$1$ 只作为终点且仅出现一次，不能走 $a\to b\to a$。设路径边权和为 $W$，给定 $t$，求 $\min |W-t|$。

## 思路

将每条无向边拆成两条有向边，记录反向边编号。

然后你注意到一个非常搞笑的事情，题目限制了 $mt$ 但是没有限制 $nt$，你又注意到一张连通图里面满足 $n\le m+1$，而题目又保证 $1$ 与 $n$ 连通，那你直接把那些不连通的点删掉就把 $nt$ 降为 $mt$ 级别了，接下来就可以乱搞了。

若 $n$ 到 $1$ 的最短路 $d \ge t$，就做完了，因为显然此时最短路最优。否则 $d < t$，最优路径总权 $W$ 若 $>t$，必有 $W \le 2t$，故只需在 $[0, 2t]$ 内搜索。

建一条虚拟边 $E$ 指向起点 $n$，权值为 $0$。记 $vis[w][e]$ 表示当前总权值为 $w$，最后一条有向边为 $e$ 是否可行。初始 $vis[0][E]=1$。

---

首先有一个很简单的 bfs 进行转移，虽然状态数正确，但是转移的时候要枚举出边，因此总复杂度是 $O(t\sum\limits_u \deg_u^2)$，不能通过。考虑如下优化：

按 $w$ 从小到大分层。对于当前层 $w$，枚举所有 $vis[w][e]$ 为真的状态，设 $u = \text{to}(e)$：

- 若 $u=1$，用 $|w-t|$ 更新答案；
- 否则枚举 $u$ 的出边 $e'$（跳过反向边），计算 $nw = w + w(e')$。若 $nw \le 2t$ 且 $vis[nw][e']$ 为假，则标记可达。若 $nw=w$（零权边），立即在本层继续扩展，否则留到后续层。

但是这样只是使得同一层的转移更加清晰，没有实质性改变复杂度，考虑如下优化：

- 在固定层 $w$ 和节点 $u$ 时，最多只保留两条不同的入边。

  因为任意出边的反向边唯一，若入边数 $\ge 2$，则必有一条入边不等于该反向边，可合法转移；若只有一条，则直接决定冲突。两条入边足以判断所有出边，多余入边无效。剪枝后单层每个节点的出边枚举次数降为 $O(\deg)$，总复杂度 $O(mt)$。

最终时间复杂度 $O(m \log n + mt)$，空间复杂度 $O(mt)$，可以通过。

~~会有四倍常数，我的代码需要卡常，如果你写法优秀应该不会存在这样的问题。出题人代码就无需卡常。~~

### AC 代码
```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
#define vector basic_string
typedef long long ll;
int in()
{
    int k=0,f=1;char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
    while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
    return k*f;
}
void out(ll x)
{
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else out(x/10),putchar(x%10+'0');
}
const int N=2e5+5;
const ll inf=1e18;
vector<int>e[N];
struct edge{int u,v,w,rev;}g[N<<1];
int n,m,t;
namespace init
{
    vector<pair<int,int>>e[N];
    int cnt=0,id[N];
    void dfs(int u)
    {
        if(id[u])return;
        id[u]=++cnt;
        for(auto [v,w]:e[u])dfs(v);
    }
    edge g[N];
    void input()
    {
        int n=in(),m=in(),t=in();
        for(int i=1;i<=m;i++)
        {
            int u=in(),v=in(),w=in();
            g[i]={u,v,w,0};
            e[u].push_back({v,w}),e[v].push_back({u,w});
        }
        dfs(1);int res=0;
		for(int i=1,x=0;i<=n;i++)if(id[i])x++,id[i]=x;
        for(int i=1;i<=m;i++)
        {
            auto [u,v,w,$]=g[i];
            if(!id[u]||!id[v])continue;
            res++,::g[res]={id[u],id[v],w,res+1};
			res++,::g[res]={id[v],id[u],w,res-1};
        }
        ::n=cnt,::m=res>>1,::t=t;
        for(int i=1;i<=res;i++)::e[::g[i].u].push_back(i);
    }
}
priority_queue<pair<ll,int>,vector<pair<ll,int>>,greater<pair<ll,int>>>q;
bool b[N];ll f[N];
void dijkstra(int s)
{
    for(int i=1;i<=n;i++)f[i]=inf,b[i]=0;
    f[s]=0,q.push({0,s});
    while(!q.empty())
    {
        int u=q.top().second;q.pop();
        if(b[u])continue;b[u]=1;
        for(int gid:e[u])
        {
            int v=g[gid].v,w=g[gid].w;
            if(f[v]>f[u]+w)f[v]=f[u]+w,q.push({f[v],v});
        }
    }
}
int tot[N],qq[N<<1];
bitset<400005>vis[2005];
vector<int>used;
int main()
{
	init::input();
	if(n==1)out(t),exit(0);
    dijkstra(n);
    if(f[1]>=t)out(f[1]-t),exit(0);
	pair<int,int>ans={-1,0};
	g[2*m+1]={0,n,0,0},vis[0][2*m+1]=1;
	for(int w=0;w<=2*t;w++)
	{
		int l=0,r=-1;
		for(int i:used)tot[i]=0;
		used.clear();
		for(int i=1;i<=(m<<1)+1;i++)if(vis[w][i]==1)qq[++r]=i;
		while(l<=r)
		{
			int i=qq[l],u=g[i].v;l++;
			if(u==1)
			{
				if(abs(w-t)<abs(ans.second-t))ans={i,w};
				continue;
			}
			if(++tot[u]>2)continue;
			if(tot[u]==1)used.push_back(u);
			for(int id:e[u])
			{
				if(id==g[i].rev)continue;
                auto [$,v,len,_]=g[id];int nw=w+len;
                if(nw<=2*t&&vis[nw][id]==0)
                {
                    vis[nw][id]=1;
                    if(nw==w)qq[++r]=id;	
                }
			}
		}
	}
    out(abs(t-ans.second));
    return 0;
}
```
