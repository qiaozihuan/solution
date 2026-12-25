有人考场上睡了 1.5h 后秒了 T4，但 T3 连断边都没想到，怎么回事呢？

### 思路浅析：

考虑如何刻画两条路径点集不交。

考虑若这两条路径就算有两个点相邻，我仍然可以断开中间那条边分离这两条路径。

故我们可以用“断开任意一条边后形成的两颗树中各选一条路径”来刻画两条路径点集不交（怎么有人没想到呢？）。

那么暴力枚举断边后问题就变成了求两棵树最大异或路径之和，树上最大异或路径是典，使用 trie 树即可在 $O(n\log w)$ 的时间复杂度内解决。

但是枚举边后复杂度就爆了，考虑优化。

注意到这两棵树为某一颗子树+砍掉这颗子树后的剩余部分的形式。

对于任意一颗子树内的最大异或路径，考虑树上启发式合并+trie 树即可。

剩下的部分考虑这样一个 trick：

考虑原树上最大异或路径 $(u,v)$，若砍掉的子树根节点上方的边不在 $(u,1)$ 和 $(v,1)$ 路径上，则答案显然为 $(u,v)$，否则考虑按深度扫过 $(1,u)$ 和 $(1,v)$，不断加入扫过的点不在 $(1,u)$ 和 $(1,v)$ 的子树即可。

由于每个点只加入+查询一次，故时间复杂度 $O(n\log w)$。

发现树上启发式合并+trie 树是双 $\log$，很不牛，考虑优化。

考虑到如果砍掉的边若不在 $(u,v)$ 上，那么让砍掉的子树尽可能大是优的，那么只需要考虑与 $(u,v)$ 相邻的那些极大子树即可，注意到每个点只属于一个极大子树，所以这部分是 $O(n\log w)$ 的。

否则可以发现砍掉的子树和砍掉这颗子树后的剩余部分是本质相同的，套用上面的 trick，从 $u$ 到 $v$，从 $v$ 到 $u$ 各扫一遍，把相邻位置上从两个方向扫得的最大值加起来即可。

故总时间复杂度 $O(n\log w)$。

#### 参考代码：


```cpp
#include<bits/stdc++.h>
#define ll int
using namespace std;
const ll N=500000,DEP=29;
ll n;
struct ed
{
	ll v,next,w;
}edge[N*2+5];
ll head[N+5],cnt;
void add(ll u,ll v,ll w)
{
	edge[++cnt].v=v;edge[cnt].next=head[u];head[u]=cnt;edge[cnt].w=w;
	edge[++cnt].v=u;edge[cnt].next=head[v];head[v]=cnt;edge[cnt].w=w;
}
struct trie
{
	struct tree
	{
		ll son[2],uid;
	}tr[(DEP+3)*N+5];
	#define ls(id) tr[id].son[0]
	#define rs(id) tr[id].son[1]
	#define son(id,where) tr[id].son[where]
	#define uid(id) tr[id].uid
	ll rt,cot,qid;
	void clear()
	{
		for(ll i=1;i<=cot;++i)ls(i)=rs(i)=uid(i)=0;
		rt=cot=0;
	}
	void insert(ll &id,ll dep,ll val,ll uid)
	{
		if(!id)id=++cot;
		uid(id)=uid;
		if(dep==-1)return;
		insert(son(id,(val>>dep)&1),dep-1,val,uid);
	}
	ll query(ll id,ll dep,ll val)
	{
		if(dep==-1)
		{
			qid=uid(id);return 0;
		}
		ll to=(((val>>dep)&1)^1);
		if(son(id,to))return query(son(id,to),dep-1,val)+(1<<dep);
		return query(son(id,to^1),dep-1,val);
	}
}tr;
ll f[N+5],dis[N+5];
ll maxn;
void dfs(ll id,ll fa,ll ok=0)
{
	if(ok>=0)
	tr.insert(tr.rt,DEP,dis[id],id);
	if(ok>=-1)
	f[id]=fa;
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v,w=edge[i].w;
		if(v==fa)continue;
		dis[v]=(dis[id]^w);
		dfs(v,id,ok);
	}
	if(ok==1)maxn=max(maxn,tr.query(tr.rt,DEP,dis[id]));
}
bool vis[N+5];
ll ans,mv,pre[N+5],suf[N+5];
void dfs2(ll id,ll fa)
{
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v;
		if(v==fa)continue;
		if(vis[v])dfs2(v,id);
		else
		{
			tr.clear();
			dis[v]=maxn=0;
			dfs(v,id,1);
			ans=max(ans,maxn+mv);
		}
	}
}
void dfs3(ll id,ll fa)
{
	tr.insert(tr.rt,DEP,dis[id],id);
	pre[id]=pre[fa];
	pre[id]=max(pre[id],tr.query(tr.rt,DEP,dis[id]));
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v;
		if(vis[v])continue;
		maxn=0;dis[v]=(dis[id]^edge[i].w);
		dfs(v,id,1);
		pre[id]=max(pre[id],maxn);
	}
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v;
		if(v==fa)continue;
		if(vis[v])dfs3(v,id);
	}
}
void dfs4(ll id,ll fa)
{
	tr.insert(tr.rt,DEP,dis[id],id);
	suf[id]=suf[fa];
	suf[id]=max(suf[id],tr.query(tr.rt,DEP,dis[id]));
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v;
		if(vis[v])continue;
		maxn=0;dis[v]=(dis[id]^edge[i].w);
		dfs(v,id,1);
		suf[id]=max(suf[id],maxn);
	}
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v;
		if(v==fa)continue;
		if(vis[v])dfs4(v,id);
	}
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	ll u,v,w;
	for(ll i=1;i<n;++i)cin>>u>>v>>w,add(u,v,w);
	dfs(1,0);
	ll maxn=-1,x,y;
	for(ll i=1;i<=n;++i)
	{
		ll res=tr.query(tr.rt,DEP,dis[i]);
		if(res>maxn)maxn=res,x=i,y=tr.qid;
	}
	dis[x]=0;
	dfs(x,0,-1);
	ll now=y;
	vis[y]=1;
	while(f[now])now=f[now],vis[now]=1;
	mv=maxn;
	dfs2(x,0);
	dis[x]=0;
	tr.clear();
	dfs3(x,0);
	tr.clear();dis[y]=0;
	dfs(y,0,-2);
	dfs4(y,0);
	now=y;
	while(f[now])
	ans=max(ans,pre[f[now]]+suf[now]),now=f[now];
	cout<<ans;
}
```
