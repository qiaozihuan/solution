显然字符串是无用信息只需要保留每个字符的出现情况。套路的每个操作连一条有向边。

观察样例发现：对于一个环，或者说一个强连通分量，如果其中有点没有出现，则我们可以满足这个环内部的所有操作并不产生代价。

于是缩点，缩点后每个点就有两个属性：$siz_i,cnt_i$ 分别表示这个点包含了几个字符以及这个点初始时有几个字符存在。下面称一个点是空点当且仅当 $siz_i\ne cnt_i$，称一个点是满点当且仅当 $siz_i=cnt_i$。

继续观察，发现满足条件等价于任意点都在某个时刻是空的。

::::info[证明]
若某个点是空的，则依次操作他的所有出边即可满足该点的所有出边。那么充分性显然。

对于必要性，考虑假如 $u\to v$ 这条边被操作了但是 $u$ 之前不是空的，此时 $u$ 肯定就变成空的了。因此满足条件的方案一定满足给出的转化。
::::

考虑建图网络流。
* $S\to i$ 流量为 $cnt_i$ 表示初始时这里有 $cnt_i$ 个出现过的字符。
* $i\to T$ 流量为 $siz_i$ 表示一个点最终最多有 $siz_i$ 个出现的字符。
* $u\to v$ 流量为 $\inf$ 表示可以任意操作。

发现这样我们根本没有处理限制，于是继续加边。
* 有出度或者 $siz_i>1$ 的点至少需要变出来一个空。故让 $cnt_i$ 在 $i$ 为满点的时候减一。
* 有出度的满点必须把一个字符扔给出度来变出一个空点。拆点为 $i,i+n$。建一条 $S\to i+n$，流量为 1 的边表示至少需要转移走一个。$i+n\to v$（$v$ 表示 $i$ 的一个出边的终点）流量为 $\inf$ 表示可以转移到任意一个出点。

然后跑网络流即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,inf=0x3f3f3f3f3f3f3f3f;
const int N=60+10,M=2e5+10;
mt19937 rnd(time(0));
inline int ctv(char ch)//char ---> val
{
	if('a'<=ch&&ch<='z')return ch-'a'+1;
	if('A'<=ch&&ch<='Z')return ch-'A'+27;
	return ch-'0'+53;
}
int m,n;
int val[N];
vector<int>e[N],E[N];
int ans;
int dfn[N],low[N],tot;
int stk[N],top,ins[N];
int col,siz[N],cnt[N],c[N];
void dfs(int x)
{
	dfn[x]=low[x]=++tot,stk[++top]=x,ins[x]=1;
	for ( auto v:e[x] )
	{
		if(!dfn[v])
		{
			dfs(v);
			low[x]=min(low[x],low[v]);
		}else if(ins[v])low[x]=min(low[x],dfn[v]);
	}
	if(dfn[x]==low[x])
	{
		col++;siz[col]=cnt[col]=0;
		while(stk[top]!=x)
		{
			c[stk[top]]=col;
			siz[col]++,cnt[col]+=val[stk[top]];
			ins[stk[top]]=0;
			top--;
		}
		c[stk[top]]=col;
		siz[col]++,cnt[col]+=val[stk[top]];
		ins[stk[top]]=0;
		top--;
	}
}
map<pair<int,int>,int>mp;
namespace FLOW{
	vector<pair<int,int>>e[N<<2];
	vector<int>id[N<<2];
	const int S=0,T=200;
	void clear()
	{
		for ( int i = S ; i <= T ; i++ )
			e[i].clear(),id[i].clear();
	}
	inline void add(int u,int v,int w)
	{
//		if(w!=0)cerr << "add " << u << " " << v << " " << w << endl;
		id[u].push_back(e[v].size());
		id[v].push_back(e[u].size());
		e[u].push_back({v,w});
		e[v].push_back({u,0});
	}
	int dep[N<<2],gap[N<<2];queue<int>q;
	void bfs()
	{
		memset(dep,0x3f,sizeof(dep));
		memset(gap,0,sizeof(gap));
		dep[T]=0,q.push(T);
		while(!q.empty())
		{
			int x=q.front();q.pop();
			gap[dep[x]]++;
			for ( auto [v,w]:e[x] )
				if(dep[v]>dep[x]+1)dep[v]=dep[x]+1,q.push(v);
		}
	}
	int dfs(int x,int flow)
	{
		if(x==T)return flow;
		int used=0;
		for ( int i = 0 ; i < e[x].size() ; i++ )
		{
			int v=e[x][i].first,w=e[x][i].second;
			if(!w||dep[v]!=dep[x]-1)continue;
			int f=dfs(v,min(flow-used,w));
			e[x][i].second-=f,e[v][id[x][i]].second+=f;
			used+=f;
			if(used==flow)return flow;
		}
		gap[dep[x]]--;
		if(!gap[dep[x]])return dep[S]=T+5,used;
		gap[++dep[x]]++;
		return used;
	}
	int solve()
	{
		bfs();
		int flow=0;
		while(dep[S]<=T+5)flow+=dfs(S,inf);
		return flow;
	}
}
void solve()
{
	string s;cin >> s >> m;
	for ( int i = 1 ; i <= 62 ; i++ )val[i]=dfn[i]=low[i]=0;
	top=tot=col=0;
	for ( auto c:s )val[ctv(c)]=1;
	ans=0;
	for ( int i = 1 ; i <= 62 ; i++ )ans+=val[i],e[i].clear(),E[i].clear();
	while(m--)
	{
		string s;cin >> s;
		char u,v;u=s[0],v=s[1];
		e[ctv(u)].push_back(ctv(v));
	}
	for ( int i = 1 ; i <= 62 ; i++ )if(!dfn[i])dfs(i);
//	cerr << "col\n";
//	for ( int i = 1 ; i <= 62 ; i++ )cerr << c[i] << " ";
//	cerr << endl;
	mp.clear();
	for ( int i = 1 ; i <= 62 ; i++ )
	{
		for ( auto v:e[i] )
			if(!mp[{c[i],c[v]}]&&c[i]!=c[v])
			{
				mp[{c[i],c[v]}]=1;
				E[c[i]].push_back(c[v]);
			}
	}
	n=col;
	for ( int i = 1 ; i <= n ; i++ )e[i]=E[i];
	FLOW::clear();
	for ( int i = 1 ; i <= n ; i++ )
		for ( auto v:e[i] )FLOW::add(i,v,inf);
	for ( int i = 1 ; i <= n ; i++ )
	{
		if(!e[i].empty()&&cnt[i]==siz[i])
		{
			for ( auto v:e[i] )FLOW::add(i+n,v,inf);
			FLOW::add(FLOW::S,i+n,1);
		}
		if(!e[i].empty()||siz[i]>1)cnt[i]-=cnt[i]==siz[i];
		FLOW::add(FLOW::S,i,cnt[i]);
		FLOW::add(i,FLOW::T,siz[i]);
	}
	cout << FLOW::solve() << endl;
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
//	freopen("replace.in","r",stdin);
//	freopen("replace.out","w",stdout);
	int T;cin >> T;
	for ( int _ = 1 ; _ <= T ; _++ )
	{
		cout << "Case #" << _ << ": ";
		solve();
	}
//	while(T--)solve();
	return 0;
}


```

[提交记录。](https://www.luogu.com.cn/record/260498585)
