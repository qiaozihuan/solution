某怪兽老师模拟赛的签到题。

## 分析

首先考虑 $k=0$ 怎么算答案。对每个 $i$ 来说，唯一的要求是 $a_i$ 与 $b_i$ 必须恰有一个被选择。那么套路地想到把 $(a_i,b_i+n)$ 连边建二分图（记编号 $\leq n$ 的为左部点，$>n$ 的为右部点），则每个连通块对答案的贡献是左右部点数量的 $\min$，进行 $O(n)$ 的二分图染色即可解决。

再考虑修改。修改一个数相当于修改一条边（可以把 $(x,y)$ 修改成 $(x,i)$ 或 $(i,y)$），那么考虑枚举这条边做分讨。

当 $k=1$ 时，你希望断开一个连通块（因为 $\min(x_1,y_1)+\min(x_2,y_2)<\min(x_1+x_2,y_1+y_2)$），那么显然你需要断开割边并将其连到小连通块内部，其贡献可以在边双缩点后简单维护。注意有特殊情况，当连通块只有两个点 $u,v(u<v)$ 时无法连到内部，但当 $n>1$ 时一定另有一个连通块的左部点数量不多于右部点数量，断开割边后将 $v$ 与该连通块连接有相同的作用。因此只需特判 $n=1$ 时答案为 $1$。

当 $k=2$ 时，你希望连接两个连通块，枚举要断开的边和其两个端点，不妨设该端点所在连通块的左部点数量小于右部点数量，则将其与 右部点数量-左部点数量 最大的连通块连接起来一定最优，那么这也可以简单维护。

## 代码

综上所述，做完了。放上赛时代码。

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
#define int long long
#define ll long long
#define ull unsigned long long
#define mod 998244353
#define G 3
#define Gi 332748118
mt19937 rnd(time(0));
mt19937_64 rndl(time(0));
#define endl "\n"

int T,k,n,a[200005],b[200005],csans,tans;
int cntlt,cnt1[400005],cnt2[400005],flaglt[400005];
int dfn[400005],low[400005],cntd,stk[400005],top,vis[400005],cntb,flagltb[400005],flag[400005],val1[400005],val2[400005];
vector <pair<int,int>> e[400005];

void dfs(int x,int frm)
{
	cnt1[cntlt]+=(x<=n); cnt2[cntlt]+=(x>n); flaglt[x]=cntlt;
	dfn[x]=low[x]=++cntd; stk[++top]=x; vis[x]=1;
	for(auto i:e[x])
	{
		if(i.se==frm) continue;
		if(!dfn[i.fi]) dfs(i.fi,i.se),low[x]=min(low[x],low[i.fi]);
		else if(vis[i.fi]) low[x]=min(low[x],dfn[i.fi]);
	}
	if(dfn[x]==low[x])
	{
		cntb++; while(1) {int nr=stk[top--]; vis[nr]=0; flag[nr]=cntb; flagltb[cntb]=cntlt; val1[cntb]+=(nr<=n); val2[cntb]+=(nr>n); if(nr==x) break;}
	}
}

vector <int> g[400005];

void solve0()
{
	for(int i=1;i<=2*n;i++) e[i].clear();
	for(int i=1;i<=n;i++) e[a[i]].pb(mp(b[i]+n,i)),e[b[i]+n].pb(mp(a[i],i));
	for(int i=1;i<=2*n;i++) dfn[i]=low[i]=stk[i]=vis[i]=flag[i]=val1[i]=val2[i]=flaglt[i]=0; top=0; csans=0; cntlt=0; cntb=0;
	for(int i=1;i<=2*n;i++)
	{
		if(!dfn[i]&&e[i].size()!=0)
		{
			cntlt++; cnt1[cntlt]=cnt2[cntlt]=0; 
			dfs(i,-1); csans+=min(cnt1[cntlt],cnt2[cntlt]);
		}
	}
	for(int i=1;i<=cntb;i++) g[i].clear();
	for(int i=1;i<=2*n;i++) for(auto j:e[i]) if(flag[i]!=flag[j.fi]) g[flag[i]].pb(flag[j.fi]); 
}
void solve1()
{
	cout<<csans<<endl;
}

void dfs2(int x,int fat)
{
	vis[x]=1;
	for(auto i:g[x])
	{
		if(i==fat) continue; dfs2(i,x);
		tans=min(tans,csans-min(cnt1[flagltb[x]],cnt2[flagltb[x]])+min(val1[i],val2[i])+min(cnt1[flagltb[x]]-val1[i],cnt2[flagltb[x]]-val2[i]));
		val1[x]+=val1[i]; val2[x]+=val2[i];
	}
}
void solve2()
{
	tans=csans;
	for(int i=1;i<=cntb;i++) vis[i]=0;
	for(int i=1;i<=cntb;i++) if(!vis[i]) dfs2(i,i);
	cout<<max(tans,1ll)<<endl;
}

multiset <int> ss;

void ck(int k,int p)
{
	if(!ss.size()) return;
	if(p>0)
	{
		int nr=(*ss.begin());
		if(nr<0) tans=max(tans,csans+k+min(p,-nr));
	}
	else
	{
		int nr=(*--ss.end());
		if(nr>0) tans=max(tans,csans+k+min(nr,-p));
	}
}
void dfs3(int x,int fat)
{
	vis[x]=1; if(val1[x]+val2[x]>1) ck(0,cnt2[flagltb[x]]-cnt1[flagltb[x]]);
	for(auto i:g[x])
	{
		if(i==fat) continue; dfs3(i,x);
		ck(-min(cnt1[flagltb[x]],cnt2[flagltb[x]])+min(val1[i],val2[i])+min(cnt1[flagltb[x]]-val1[i],cnt2[flagltb[x]]-val2[i]),val2[i]-val1[i]);
		ck(-min(cnt1[flagltb[x]],cnt2[flagltb[x]])+min(val1[i],val2[i])+min(cnt1[flagltb[x]]-val1[i],cnt2[flagltb[x]]-val2[i]),(cnt2[flagltb[x]]-val2[i])-(cnt1[flagltb[x]]-val1[i]));
		val1[x]+=val1[i]; val2[x]+=val2[i];
	}
}
void solve3()
{
	tans=csans;
	for(int i=1;i<=cntb;i++) vis[i]=0; ss.clear();
	for(int i=1;i<=cntlt;i++) ss.insert(cnt2[i]-cnt1[i]);
	for(int i=1;i<=n;i++) if(!dfn[i]) ss.insert(-1);
	for(int i=n+1;i<=2*n;i++) if(!dfn[i]) ss.insert(1); 
	for(int i=1;i<=cntb;i++) if(!vis[i]) {ss.erase(ss.lower_bound(cnt2[flagltb[i]]-cnt1[flagltb[i]])); dfs3(i,i); ss.insert(cnt2[flagltb[i]]-cnt1[flagltb[i]]);}
	cout<<tans<<endl;
}

signed main()
{
//	freopen("div.in","r",stdin);
//	freopen("div.out","w",stdout);
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0);
	cin>>T>>k;
	while(T--)
	{
		cin>>n;
		for(int i=1;i<=n;i++) cin>>a[i];
		for(int i=1;i<=n;i++) cin>>b[i]; solve0();
		if(k==0) solve1(); else if(k==1) solve2(); else if(k==2) solve3(); 
	}
}

/*

1 1
7
7 7 7 7 7 7 7
5 5 1 7 4 3 1

*/
```
