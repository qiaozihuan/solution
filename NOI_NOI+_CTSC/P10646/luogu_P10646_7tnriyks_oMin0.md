## 分析

为了方便描述，我们把 $w$ 看成长度为 $n$，字符集大小 $O(n)$ 的字符串（对单词离散化）。

那么不难想到把其中所有长为 $k$ 和 $k+1$ 的本质不同子串拿出来建图，其中点权是出现次数，连边是 $w[i,i+k-1]\rightarrow w[i,i+k],w[i,i+k]\rightarrow w[i+1,i+k]$。

这个建图能够刻画子串间的转移关系，因此一次询问 $(m,s[1,k])$ 等价于让你找到一个从 $s[1,k]$ 出发、长为 $2m$ 的路径，使得路径上点权最小值最大。

又由于点权之和只有 $O(n)$ 级别，我们可以直接二分答案，然后在点权 $\geq x$ 的点的导出子图 $G_x=(V_x,E_x)$ 上求出以 $s[1,k]$ 为起点的最长路长度（缩点即可）。由于 $O(\sum |V_x|)=O(\sum |E_x|)=O(n)$，进行整体二分可保证这部分时间复杂度为 $O(q\log n+n+M)$。

视 $n,q,M$ 同级，则总复杂度 $O(n(k+\log n))$，可以通过本题。

## 代码

```cpp
/*
  author: honglan0301
  Sexy_goodier _ xiaoqing
 */
#include <iostream>
#include <cstring>
#include <algorithm>
#include <cstdio>
#include <cctype>
#include <queue>
#include <map>
#include <unordered_map>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <cmath>
#include <random>
#include <set>
#include <bitset>
#include <assert.h>
using namespace std;
#define mp make_pair
#define pb push_back
#define fi first
#define se second
#define ull unsigned long long
#define endl "\n"

int n,k,a[500005],cntd,cntdd,q,m,cs[1000005],bh1[500005],bh2[500005],us1[1000005];
string w[500005],num[500005],u;
map <string,int> bh;
map <ull,int> dbh;
vector <pair<pair<int,int>,int>> ne[500005];
vector <int> nd[500005],ans[100005];
#define B 1333331

vector <pair<int,int>> e[1000005];
int ok1[1000005];
int dfn[1000005],low[1000005],vis[1000005],stk[1000005],top,flag[1000005],cntscc,dp[1000005];
pair<int,int> to[1000005];
vector <int> sdn[1000005];

void dfs(int x)
{
	dfn[x]=low[x]=++cntd; stk[++top]=x; vis[x]=1;
	for(auto i:e[x])
	{
		if(!dfn[i.fi]) dfs(i.fi),low[x]=min(low[x],low[i.fi]); else if(vis[i.fi]) low[x]=min(low[x],dfn[i.fi]);
	}
	if(dfn[x]==low[x])
	{
		cntscc++; sdn[cntscc].clear();
		while(1) {int nr=stk[top--]; flag[nr]=cntscc; vis[nr]=0; sdn[cntscc].pb(nr); if(nr==x) break;}
	}
}
vector <int> calc(int x,int len,int mn)
{
	vector <int> nr;
	if(mn==0) {for(int i=1;i<=(len+1)/2;i++) nr.pb(1); return nr;}
	int nw=x;
	for(int i=1;i<=len;i++)
	{
		if(to[nw].se) nr.pb(to[nw].se); nw=to[nw].fi;
	}
	return nr;
}
void solve(int l,int r,vector<pair<pair<int,int>,int>> nq)
{
	if(l>r) return;
	if(!nq.size()) return; int mid=(l+r)>>1;
	for(auto i:nd[mid]) ok1[i]=1,dfn[i]=low[i]=vis[i]=flag[i]=0; top=0; cntscc=0; cntd=0;
	//cout<<"G "<<mid<<endl;
	for(auto i:ne[mid]) e[i.fi.fi].pb(mp(i.fi.se,i.se));//cout<<i.fi.fi<<" "<<i.fi.se<<" "<<i.se<<endl;
	for(auto i:nd[mid]) if(!dfn[i]) dfs(i);
	//cout<<"G "<<mid<<endl;
	for(int i=1;i<=cntscc;i++)
	{
		dp[i]=0; if(sdn[i].size()>1) dp[i]=1000000000;
		for(auto j:sdn[i])
		{
			int nmx=-1;
			for(auto p:e[j])
			{
				if(dp[flag[p.fi]]>nmx) nmx=dp[flag[p.fi]],to[j]=p;
			}
			dp[i]=max(dp[i],nmx+1);
		}
		//cout<<i<<" "<<dp[i]<<endl;
	}
//	cout<<"FF "<<ok1[11]<<" "<<flag[11]<<" "<<dp[flag[11]]<<endl;
	vector<pair<pair<int,int>,int>> ql,qr;
	for(auto i:nq) if(mid==0||ok1[i.fi.fi]&&dp[flag[i.fi.fi]]>=i.fi.se) ans[i.se]=calc(i.fi.fi,i.fi.se,mid),qr.pb(i); else ql.pb(i);
	for(auto i:nd[mid]) ok1[i]=0,e[i].clear();
	solve(l,mid-1,ql); solve(mid+1,r,qr);
}

signed main()
{
    cin.tie(0); cout.tie(0); ios::sync_with_stdio(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++)
	{
		cin>>w[i]; if(!bh[w[i]]) bh[w[i]]=++cntd,num[cntd]=w[i];
		a[i]=bh[w[i]];
	}
	for(int i=1;i+k<=n;i++)
	{
		ull nr=0; for(int j=i;j<=i+k;j++) nr=nr*B+a[j];
		if(!dbh.count(nr)) dbh[nr]=++cntdd; cs[bh1[i]=dbh[nr]]++;
	}
	for(int i=1;i+k-1<=n;i++)
	{
		ull nr=0; for(int j=i;j<=i+k-1;j++) nr=nr*B+a[j];
		if(!dbh.count(nr)) dbh[nr]=++cntdd; cs[bh2[i]=dbh[nr]]++;
	}
	for(int i=1;i<=cntdd;i++) for(int j=1;j<=cs[i];j++) nd[j].pb(i);
	for(int i=1;i+k<=n;i++) 
	{
		if(us1[bh1[i]]) continue; us1[bh1[i]]=1;
		for(int j=1;j<=min(cs[bh1[i]],cs[bh2[i]]);j++) ne[j].pb(mp(mp(bh2[i],bh1[i]),a[i+k]));
		for(int j=1;j<=min(cs[bh1[i]],cs[bh2[i+1]]);j++) ne[j].pb(mp(mp(bh1[i],bh2[i+1]),0));
	}
	cin>>q;
	vector <pair<pair<int,int>,int>> qu;
	for(int i=1;i<=q;i++)
	{
		cin>>m; ull nr=0; for(int j=1;j<=k;j++) cin>>u,nr=nr*B+bh[u]; int ncs=dbh[nr];
		qu.pb(mp(mp(ncs,2*m-1),i));
	}
	solve(0,n,qu);
	for(int i=1;i<=q;i++)
	{
		//cout<<"G "<<i<<endl;
		for(auto j:ans[i]) cout<<num[j]<<" "; cout<<endl;
	}
}
```
