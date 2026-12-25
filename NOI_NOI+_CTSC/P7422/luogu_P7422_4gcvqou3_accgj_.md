[题目链接](https://www.luogu.com.cn/problem/P7422)

-------


题目大意：给出一张无向连通图，点有点权（颜色），要求选择一个点 $x$ 与一个大小小于等于 $k$ 的点集，要求点集中的点颜色一样，且与 $x$ 的颜色不同，要满足点集中的任意一点到点 $1$ 的所有简单路径都经过点 $x$，且点集中的任意两个点，二者分别到点 $x$ 的简单路径不存在公共边，求方案数。

-------

无向连通图，必定经过与路径必不交，就能马上想到点双与圆方树。

在圆方树上就变成了在一个子树内选择一些点，使得这些点颜色相同且与子树的根的颜色不同。

发现颜色太多，然后注意到不同颜色间没有贡献，便考虑虚树，当然，也可以直接用线段树合并维护各个颜色的出现次数。

因为最多只选 20 个点，所以可以直接存下方案数。

之后就是比较常规的东西了。

总得来说比较简单，~~就是一开始读错了题~~。

代码（一开始读错了题，写了点分讨，没删干净）：

``````cpp
#include<bits/stdc++.h>
using namespace std;

char *p1,*p2,buf[1000000];
#define nc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++)
inline int read()
{
	int x=0;char ch=nc();
	while(ch<'0' or ch>'9')ch=nc();
	while(ch>='0' and ch<='9')x=(x<<3)+(x<<1)+ch-'0',ch=nc();
	return x;
}


const long long mod=998244353;

int n,m,k;

struct graph
{
	struct edg
	{
		int nxt,to;
	}e[2000001];
	int head[1000001],cnt;
	inline void add(int u,int v){e[++cnt].nxt=head[u];head[u]=cnt;e[cnt].to=v;}
	struct asd
	{
		int dfn,low,scc;bool x;
	}a[1000001];
	int dfn=0,scc=0;
	stack<int> s;
	
}g1;
int col[1000001];
struct graph2
{
	struct edg
	{
		int nxt,to;
	}e[2000001];
	int head[1000001],cnt;
	inline void add(int u,int v){e[++cnt].nxt=head[u];head[u]=cnt;e[cnt].to=v;}
	struct asd
	{
		int dfn,dep,son,size,fa,adsize,top;
		int dep2;
		multiset<pair<int,int> > adv;
	}a[1000001];
	int dfn=0;
	inline void dfs(int u,int fa)
	{
		a[u].fa=fa;a[u].size=1;a[u].son=0;a[u].dep=a[fa].dep+1;
		a[u].dep2=a[fa].dep2;
		if(u<=n)a[u].dep2++;
		if(u<=n)a[u].adsize=1;
		for(int i=head[u];i;i=e[i].nxt)
		{
			if(e[i].to==fa)continue;
			dfs(e[i].to,u);a[u].size+=a[e[i].to].size;
			a[u].adsize+=a[e[i].to].adsize;
			if(a[e[i].to].size>a[a[u].son].size)a[u].son=e[i].to;
		}
	}
	int adm[1000001];
	inline void dfs2(int u,int top)
	{
		a[u].top=top;a[u].dfn=++dfn;adm[dfn]=u;
		if(!a[u].son)return;
		dfs2(a[u].son,top);
		a[u].adv.insert({a[a[u].son].dfn+a[a[u].son].size-1,a[u].son});
		for(int i=head[u];i;i=e[i].nxt)
		{
			if(e[i].to==a[u].fa or e[i].to==a[u].son)continue;
			dfs2(e[i].to,e[i].to);
			a[u].adv.insert({a[e[i].to].dfn+a[e[i].to].size-1,e[i].to});
		}
	}
	inline int lca(int u,int v)
	{
		while(a[u].top!=a[v].top)
		{
			if(a[a[u].top].dep>a[a[v].top].dep)u=a[a[u].top].fa;
			else v=a[a[v].top].fa;
		}
		if(a[u].dep>a[v].dep)swap(u,v);
		return u;
	}
	inline int getlca(int u,int v){return a[u].dep+a[v].dep-2*a[lca(u,v)].dep;}
	inline int getlca2(int u,int v){return a[u].dep2+a[v].dep2-2*a[lca(u,v)].dep2;}
	inline int getl(int u,int v)
	{
		pair<int,int> add={a[v].dfn,-1};
		pair<int,int> adx=*a[u].adv.lower_bound(add);
		return adx.second;
	}
}g2;




int adcol[1000001];
map<int,int> admc;

vector<int> adc[500002];

long long ans;

bool cmp(int a,int b)
{
	return g2.a[a].dfn<g2.a[b].dfn;
}
long long tot1,tot2,tot3;
struct graph3
{
	struct edg
	{
		int nxt,to;
	}e[2000001];
	int head[1000001],cnt;
	inline void add(int u,int v){e[++cnt].nxt=head[u];head[u]=cnt;e[cnt].to=v;}
	struct asd
	{
		int size;
		bool mark;
	}a[1000001];
	int dfn=0;
	int adx[1000001];
	stack<int> s;
	int totnum;
	
	inline void dfs(int u,int fa,int c)
	{
		if(col[u]==c)a[u].size=1;
		else a[u].size=0;
		long long *tot=new long long [21];
		for(int i=0;i<=20;i++)tot[i]=0;
		tot[0]=1;
		
		
		for(int i=head[u];i;i=e[i].nxt)
		{
			int v=e[i].to;
			
			dfs(e[i].to,u,c);a[u].size+=a[e[i].to].size;
			
			tot1-=ans;
			((ans+=1ll*(g2.a[v].dep2-g2.a[u].dep2-(v<=n))*a[v].size%mod)>=mod)&&(ans-=mod);
			//((ans+=1ll*(g2.getlca2(xv,v)-1)*a[v].size%mod*(a[1].size-a[v].size)%mod)>=mod)&&(ans-=mod);
			tot1+=ans;
			tot1=(tot1%mod+mod)%mod;
			
			
		}
		if(col[u]!=0 and col[u]!=c)
		{
			for(int i=head[u];i;i=e[i].nxt)
			{
				int v=e[i].to;
				for(int i=k-1;i>=0;i--)((tot[i+1]+=tot[i]*a[v].size%mod)>=mod)&&(tot[i+1]-=mod);
			}
			
			for(int i=1;i<=k;i++)
			{
				((ans+=tot[i])>=mod)&&(ans-=mod);
				((tot3+=tot[i])>=mod)&&(tot3-=mod);
			}
		}
	}
	
	inline void solve(int c)
	{
		cnt=0;totnum=0;
		for(int i=1;i<=adx[0];i++)
		{
			head[adx[i]]=0;
			a[adx[i]].size=a[adx[i]].mark=0;
		}
		adx[0]=0;
		
		for(int i=0;i<adc[c].size();i++)adx[++adx[0]]=adc[c][i];
		nth_element(adx+1,adx+1,adx+1+adx[0],cmp);
		totnum=adx[0];
		if(adx[1]!=1)adx[++adx[0]]=1;
		sort(adx+1,adx+1+adx[0],cmp);
		while(!s.empty())s.pop();
		int adn=adx[0];
		for(int i=1;i<=adn;i++)
		{
			if(s.empty())
			{
				s.push(adx[i]);
				continue;
			}
			int lc=g2.lca(adx[i],s.top());
			if(lc==s.top())
			{
				if(adx[i]!=s.top())s.push(adx[i]);continue;
			}
			
			int ax=s.top();
			while(g2.a[s.top()].dfn>g2.a[lc].dfn)
			{
				ax=s.top();
				s.pop();
				if(g2.a[s.top()].dfn>g2.a[lc].dfn)
				{
					add(s.top(),ax);
				}
			}
			add(lc,ax);
			if(s.top()==lc)
			{
				if(adx[i]!=s.top())s.push(adx[i]);
			}
			else 
			{
				s.push(lc);
				if(lc!=adx[i])s.push(adx[i]);
				adx[++adx[0]]=lc;
			}
		}
		while(!s.empty())
		{
			int x=s.top();s.pop();
			if(s.empty())break;
			add(s.top(),x);
		}
		dfs(1,0,c);
	}
}g3;
inline void tarjan(int u);
int main()
{
	n=read();m=read();k=read();
	for(int i=1;i<=n;i++)col[i]=read(),adcol[i]=col[i];
	sort(adcol+1,adcol+n+1);
	int adx=unique(adcol+1,adcol+n+1)-(adcol+1);
	for(int i=1;i<=adx;i++)admc[adcol[i]]=i;
	for(int i=1;i<=n;i++)col[i]=admc[col[i]],adc[col[i]].push_back(i);
	for(int i=1;i<=m;i++)
	{
		int u=read(),v=read();g1.add(u,v);g1.add(v,u);
	}
	tarjan(1);
	g2.dfs(1,0);g2.dfs2(1,1);
	for(int i=1;i<=adx;i++)g3.solve(i);
	
	printf("%lld\n",ans);
	return 0;
}
inline void tarjan(int u)
{
	g1.a[u].dfn=g1.a[u].low=++g1.dfn;g1.s.push(u);
	for(int i=g1.head[u];i;i=g1.e[i].nxt)
	{
		if(!g1.a[g1.e[i].to].dfn)
		{
			tarjan(g1.e[i].to);
			g1.a[u].low=min(g1.a[u].low,g1.a[g1.e[i].to].low);
			if(g1.a[g1.e[i].to].low>=g1.a[u].dfn)
			{
				++g1.scc;
				while(1)
				{
					g2.add(g1.s.top(),g1.scc+n);
					g2.add(g1.scc+n,g1.s.top());
					g1.a[g1.s.top()].scc=g1.scc;
					g1.a[g1.s.top()].x=0;
					if(g1.s.top()==g1.e[i].to)
					{
						g1.s.pop();
						break;
					}
					g1.s.pop();
				}
				g2.add(u,g1.scc+n);
				g2.add(g1.scc+n,u);
			}
		}
		else
		{
			g1.a[u].low=min(g1.a[u].low,g1.a[g1.e[i].to].dfn);
		}
	}
}


``````
