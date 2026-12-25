提供一个巨大麻烦 nt 做法。

## 题意

计数把大小为 $n$ 的序列 $a_i$ 划分成两个子序列 $a_{1,i},a_{2,i}$ 的方案数，使得 $\forall i\neq j,a_{1,i}\oplus a_{1,j}\geq k_1$ 且 $\forall i\neq j , a_{1,i}\oplus a_{1,j}\geq k_2$。
 
## 题目分析

不妨设 $k_1<k_2$。

------------

- Part 1：$k_1=k_2$ 时。

容易想到建图。把满足 $a_i\oplus a_j<k_1$ 的 $i,j$ 连边，如果连出来的不是二分图，那么一定无解，否则合法方案相当于对二分图染色，方案数就是 $2^{cntk}$，其中 $cntk$ 表示连通块数量，时间复杂度 $O(n^2)$。

考虑优化找二分图的过程。求出该完全图的【最小异或生成树】，那么较严的限制都在树边上，在树上连边染色即可。

找【最小异或生成树】是 CF888G，可以用该题题解方法做到 $O(n\log n\log V)$。

------------

- Part 2：$k_1=1$ 时。

此时第一个子序列没有限制。

同样容易想到建图。把满足 $a_i\oplus a_j<k_2$ 的 $i,j$ 连边，连完之后是一般图独立集计数，时间复杂度是指数级。

考虑优化这个图的形态，我们对满足 $a_i\oplus a_j<2^{\lfloor\log_2 k_2\rfloor+1}$ 的 $i,j$ 连边，这样连完之后图的形态显然是若干个团，对每个团分别考虑即可。

在一个团中，选零个数或一个数显然合法，选 $\geq 3$ 个数显然不合法（$a_i\oplus a_j\geq k_2$，$a_j\oplus a_k\geq k_2$ 意味着 $a_i\oplus a_k\leq 2^{\lfloor\log_2 k_2\rfloor}<k_2$）。选两个数则需要满足 $a_i\oplus a_j\geq k_2$，满足条件数对计数可以用字典树，找团依然用 【最小异或生成树】，时间复杂度 $O(n\log V+n\log n\log V)$。

------------

- Part 3：没有特殊性质时。

考虑把以上两个做法拼起来，建出 $<k_1$ 的二分图和 $<2^{\lfloor\log_2 k_2\rfloor+1}$ 的团。

容易发现二分图每个连通块都包含在一个团内，那么对每个团分讨即可。

1. 若该团内不存在 $size>2$ 的二分图连通块：那么就是 Part 2。

2. 若该团内存在超过三个 $size>2$ 的二分图连通块：那么显然不合法，因为团里必须有 $\geq 3$ 个数都在第二个序列中，与 Part 2 中得到的结论矛盾。

3. 否则暴力枚举每个 $size>2$ 的二分图连通块的染色方式，然后对 $O(1)$ 种染色方式分别判断每个孤立点是否能选即可。

总时间复杂度 $O(n\log n\log V)$，瓶颈在于找二分图（最小异或生成树）。码量较大，被薄纱了。

------------

## 代码

注意需要特判某个序列为空的情况（题目规定这种划分方式不合法）。

```cpp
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

//快读快写。

#define mp make_pair
#define pb push_back
#define fi first
#define se second
#define int long long
#define ull unsigned long long
#define mod 1000000007
mt19937 rnd(time(0));
mt19937_64 rndl(time(0));
#define N 200005
int num,p,ch[N<<6][2],l[N<<6],r[N<<6],n,b[N];
int head[N],ver[N],nxt[N],c[N],tot,id;
struct node{
	int x,id;
	bool operator<(const node b)const {
		return x<b.x;
	}
}a[N];
int mu[N],mv[N],cntb;
void ad(int u,int v){
	nxt[++tot]=head[u],ver[head[u]=tot]=v;
}
void add(int u,int v){
	//cout<<u<<" "<<v<<endl;
	cntb++; mu[cntb]=u; mv[cntb]=v;
	ad(u,v);ad(v,u);
}
void insert(int x,int p,int id,int dep){
	if(dep==-1)return ;
	int s=(x>>dep)&1;
	if(ch[p][s])r[ch[p][s]]=id;
	else ch[p][s]=++num,l[num]=r[num]=id;
	insert(x,ch[p][s],id,dep-1);
}
int query(int x,int p,int dep){
	if(dep==-1){
		id=l[p];return 0;
	}
	int s=(x>>dep)&1;
	if(ch[p][s])return query(x,ch[p][s],dep-1);
	return query(x,ch[p][s^1],dep-1)+(1ll<<dep);
}
void solve(int p,int dep){
	if(!p||dep==-1)return ;
	int x=ch[p][0],y=ch[p][1];
	if(x&&y){
		if(r[x]-l[x]+1>r[y]-l[y]+1)swap(x,y);
		int ans=(1ll<<62),u=-1,v=-1;
		for(int i=l[x];i<=r[x];i++){
			int k=query(a[i].x,y,dep-1);
			if(ans>k)ans=k,u=i,v=id;
		}
		add(a[u].id,a[v].id);
	}
	solve(x,dep-1);solve(y,dep-1);
}
void dfs(int u,int now){
	c[u]=now;
	for(int i=head[u];i;i=nxt[i]){
		int v=ver[i];if(c[v]!=-1)continue;
		dfs(v,now^1);
	}
}

int k1,k2,ans=1;

int ck(int x)
{
	vector <int> na,nb;
	for(int i=1;i<=n;i++) if(c[i]==0) na.pb(b[i]); else nb.pb(b[i]);
	for(int i=1;i<na.size();i++) if((na[i]^na[i-1])<x) return 0;
	for(int i=1;i<nb.size();i++) if((nb[i]^nb[i-1])<x) return 0;
	return 1;
}

int fa[200005],vis[200005],cntk;
vector <int> dn1[200005],e[200005];
int getfa(int x) {return fa[x]==x?x:fa[x]=getfa(fa[x]);}
void solve1()
{
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=cntb;i++) if((b[mu[i]]^b[mv[i]])<k1) fa[getfa(mu[i])]=getfa(mv[i]);
	for(int i=1;i<=n;i++) if(!vis[getfa(i)]) cntk++,vis[getfa(i)]=1;
	for(int i=1;i<=cntk;i++) ans=ans*2%mod;
}
int fa2[200005],vis2[200005];
int getfa2(int x) {return fa2[x]==x?x:fa2[x]=getfa2(fa2[x]);}
vector <int> dn2[200005];

const int maxn = 200005;
struct Tri
{
    int ch[maxn<<6][2];
    int sz[maxn<<6];
    int tot;
    void init()
    {
    	for(int i=0;i<=tot;i++) ch[i][0]=ch[i][1]=sz[i]=0; 
		tot=2;
    }
    void insert(int x)
    {
    	//cout<<"G "<<x<<endl;
        int u=1;sz[u]++;
        for(int i=60;i>=0;i--)
        {
            int p = (x>>i)&1;
            if(!ch[u][p])ch[u][p]=tot++;
            u=ch[u][p]; sz[u]++;
        }
    }
    int get(int x,int y)
    {
        int u=1;
        long long ans = 0;
        for(int i=60;i>=0;i--)
        {
            int p = (x>>i)&1^1;
            int q = (y>>i)&1;
            if(q==0)ans+=sz[ch[u][p]],u=ch[u][p^1];
            else u=ch[u][p];
            if(u==1) return ans;
        }
        return ans+sz[u];
    }
}T;

void dfs1(int x,int op)
{
	c[x]=op;
//	cout<<"PP "<<x<<" "<<c[x]<<endl;
	for(auto i:e[x])
	{
		if(c[i]!=-1) continue; dfs1(i,op^1);
	}
}

int calc2(int x)
{
	if(!dn2[x].size()) return 1;
	int na=dn2[x].size()+1;
	T.init();
	for(auto i:dn2[x])
	{
		na+=T.get(b[i],k2); T.insert(b[i]);
	}
	return na%mod;
}
void solve2()
{
	int lim=1; while(lim<k2) lim*=2;
	for(int i=1;i<=n;i++) fa2[i]=i;
	for(int i=1;i<=cntb;i++) if((b[mu[i]]^b[mv[i]])<lim) fa2[getfa2(mu[i])]=getfa2(mv[i]);
	for(int i=1;i<=n;i++) dn2[getfa2(i)].pb(i);
	for(int i=1;i<=n;i++) ans=ans*calc2(i)%mod;
}
int calc6(int x,int q1)
{
	int nu=0,nv=0;
	//cout<<"G "<<x<<" "<<q1<<endl;
	for(auto i:dn1[q1])
	{
	//	cout<<i<<" "<<c[i]<<endl;
		if(c[i]!=0) continue;
		if(!nu) nu=i;
		else if(!nv) nv=i;
		else return 0;	
	}
	if(nu&&nv) return (b[nu]^b[nv])>=k2?1:0;
	if(nu)
	{
		int na=1;
		for(auto j:dn2[x])
		{
			if(getfa(j)==getfa(nu)) continue;
			if((b[j]^b[nu])>=k2) na++;
		}
		return na;
	}
	//cout<<dn1[q1].size()<<" "<<nu<<" "<<nv<<endl;
	exit(4);
}
int calc4(int x,int q1)
{
	//return 1;
	int na=0;
	for(auto i:dn1[q1]) c[i]=-1;
	dfs1(q1,0);
	na+=calc6(x,q1);
	for(auto i:dn1[q1]) c[i]=-1;
	dfs1(q1,1);
	na+=calc6(x,q1);
	return na;
}
int calc7(int x,int q1,int q2)
{
	int nu=0,nv=0;
	for(auto i:dn1[q1])
	{
		if(c[i]!=0) continue;
		if(!nu) nu=i;
		else if(!nv) nv=i;
		else return 0;	
	}
	for(auto i:dn1[q2])
	{
		if(c[i]!=0) continue;
		if(!nu) nu=i;
		else if(!nv) nv=i;
		else return 0;	
	}
	if(nu&&nv) return (b[nu]^b[nv])>=k2?1:0;
	exit(3);
}
int calc5(int x,int q1,int q2)
{
	int na=0;
	for(auto i:dn1[q1]) c[i]=-1; for(auto i:dn1[q2]) c[i]=-1;
	dfs1(q1,0); dfs1(q2,0);
	na+=calc7(x,q1,q2);
	for(auto i:dn1[q1]) c[i]=-1; for(auto i:dn1[q2]) c[i]=-1;
	dfs1(q1,0); dfs1(q2,1);
	na+=calc7(x,q1,q2);
	for(auto i:dn1[q1]) c[i]=-1; for(auto i:dn1[q2]) c[i]=-1;
	dfs1(q1,1); dfs1(q2,0);
	na+=calc7(x,q1,q2);
	for(auto i:dn1[q1]) c[i]=-1; for(auto i:dn1[q2]) c[i]=-1;
	dfs1(q1,1); dfs1(q2,1);
	na+=calc7(x,q1,q2);
	return na;
}
int calc3(int x)
{
	int lt1=0,lt2=0;
	for(auto i:dn2[x])
	{
		if(dn1[getfa(i)].size()<=1) continue;
		if(!lt1) lt1=getfa(i);
		else if(lt1==getfa(i)) continue;
		else if(!lt2) lt2=getfa(i);
		else if(lt2==getfa(i)) continue;
		else return 0;
	}
	if(!lt1&&!lt2) return calc2(x);
	else if(lt1) return calc4(x,lt1);
	else if(lt1&&lt2) return calc5(x,lt1,lt2);
	else exit(2);
}
void solve3() 
{
	for(int i=1;i<=cntb;i++) if((b[mu[i]]^b[mv[i]])<k1) e[mu[i]].pb(mv[i]),e[mv[i]].pb(mu[i]);
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=cntb;i++) if((b[mu[i]]^b[mv[i]])<k1) fa[getfa(mu[i])]=getfa(mv[i]);
	for(int i=1;i<=n;i++) dn1[getfa(i)].pb(i);
	int lim=1; while(lim<k2) lim*=2;
	for(int i=1;i<=n;i++) fa2[i]=i;
	for(int i=1;i<=cntb;i++) if((b[mu[i]]^b[mv[i]])<lim) fa2[getfa2(mu[i])]=getfa2(mv[i]);
	for(int i=1;i<=n;i++) dn2[getfa2(i)].pb(i);
	for(int i=1;i<=n;i++) ans=ans*calc3(i)%mod;
}

int calc2()
{
	int nmn=(1ll<<62);
	for(int i=2;i<=n;i++) nmn=min(nmn,a[i].x^a[i-1].x);
	return (nmn>=k1)+(nmn>=k2);
}

signed main()
{
	freopen("sabzeruz.in","r",stdin);
	freopen("sabzeruz.out","w",stdout);
	cin>>n>>k1>>k2; num=1;for(int i=1;i<=n;i++)cin>>a[i].x,b[i]=a[i].x,a[i].id=i;
	sort(a+1,a+n+1);
	for(int i=1;i<=n;i++)insert(a[i].x,1,i,60),c[i]=-1;
	solve(1,60);dfs(1,0);
	if(k1>k2) swap(k1,k2); if(!ck(k1)) {cout<<"0"<<endl; return 0;}
	if(k1==k2) solve1(); else if(k1==1) solve2(); else solve3();
	ans-=calc2(); ans=(ans+mod)%mod;
	cout<<ans<<endl;
}
```
