为啥要圆方树来着。

## 思路
考虑寻找分形中心，即找图中的一个三元环，使得这个环断开后剩下大小正好为 $\frac{n}{3}$，然后递归判断每一个连通块是否合法。

考虑怎么找这个三元环，容易发现三元环的 $3$ 个点在 dfs 树上必定是祖先后代关系且是长度为 $3$ 的链。

那么可以直接找到 dfs 树上大小为 $\frac{n}{3}$ 的点 $p$，那么如果图合法中心的环就是 $p,fa_p,fa_{fa_p}$，然后判断一下这些边是否存在并判断断开这些边后剩余连通块是否合法即可。

## 代码
```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
#define mkp make_pair
#define fi first
#define se second
#define pb emplace_back

namespace kanade
{
	int read()
	{
		int ans=0,fs=1;
		char ch=getchar();
		while(ch<'0'||ch>'9')
		{
			if(ch=='-')fs=-1;
			ch=getchar();
		}
		while(ch>='0'&&ch<='9')
		{
			ans=ans*10+ch-'0';
			ch=getchar();
		}
		return ans*fs;
	}
	
	int E[1500010][2];
	int bcj[1000010],ds[1000010],sz[1000010],T[1000010];
	map<pii,int>mp;
	
	int find(int x)
	{
		while(x!=bcj[x])
		{
			x=bcj[x]=bcj[bcj[x]];
		}
		return x;
	}
	
	void merge(int a,int b)
	{
		a=find(a),b=find(b);
		if(a==b)return ;
		if(sz[a]<sz[b])swap(a,b);
		bcj[b]=a,sz[a]+=sz[b];
	}

	struct edge
	{
		int to,ne,o;
	}e[3000010];
	int H[1000010];
	int cnt=1;
	
	void add(int a,int b)
	{
		e[++cnt].to=b;
		e[cnt].ne=H[a];
		e[cnt].o=0;
		H[a]=cnt;
	}
	
	
	vector<int>pre;
	void clear(int n)
	{
		mp.clear();
		pre.clear();
		cnt=1;
		for(int i=1;i<=n;i++)
		{
			pre.pb(i);
			bcj[i]=i,ds[i]=T[i]=0,sz[i]=1;
			H[i]=0;
		}
	}
	
	int F[1000010];
	int tim;
	void dfs(int u,int fa)
	{
		T[u]=tim,F[u]=fa,sz[u]=1;
		for(int i=H[u];i;i=e[i].ne)
		{
			int v=e[i].to;
			if(e[i].o)continue;
			if(T[v]!=tim)
			{
				dfs(v,i);
				sz[u]+=sz[v]; 
			}	
		}
	}
	
	void get(int u,vector<int>&knd)
	{
		T[u]=tim;
		knd.pb(u);
		for(int i=H[u];i;i=e[i].ne)
		{
			int v=e[i].to;
			if(e[i].o)continue;
			if(T[v]!=tim)get(v,knd);
	
		}
	}
	
	int chk(vector<int>A,int rt)
	{
		int n=A.size(); 
		if(n==1)return 1;
		tim++;
		dfs(rt,0);
		for(auto p:A)
		{
			if(sz[p]==n/3)
			{
				int a=e[F[p]^1].to,b=e[F[a]^1].to;
				if(a&&b&&sz[a]-sz[p]==n/3&&n-sz[a]==n/3)
				{
					
					int o=(p<b)?2*mp[mkp(p,b)]:2*mp[mkp(b,p)];
					if(!o)return 0;
					e[o].o=e[o^1].o=1;
					e[F[p]^1].o=e[F[p]].o=1;
					e[F[a]^1].o=e[F[a]].o=1;
					vector<int>mfy,ena,mzk;
					tim++;
					get(p,mfy),get(a,ena),get(b,mzk);
					if(mfy.size()!=n/3||ena.size()!=n/3||mzk.size()!=n/3)return 0;
					return chk(mfy,p)&&chk(ena,a)&&chk(mzk,b);
				}
				return 0;
			}
		}
		return 0;
	}

	int main()
	{
		int t=1;
		while(t--)
		{
			int n=read(),m=read(),tf=1;
		 	clear(n);
		 	for(int i=1;i<=m;i++)
		 	{
		 		E[i][0]=read(),E[i][1]=read();
		 		if(E[i][0]>E[i][1])swap(E[i][1],E[i][0]);
		 		ds[E[i][0]]++,ds[E[i][1]]++;
		 		if(E[i][0]==E[i][1]||mp[mkp(E[i][0],E[i][1])])tf=0;
		 		mp[mkp(E[i][0],E[i][1])]=i;
		 		merge(E[i][0],E[i][1]);
			}
			int tot=n,need=0;
			while(tot>1)
			{
				if(tot%3!=0)
				{
					tf=0;
					break;
				}
				need+=tot;
				tot/=3;
			}
			if(!tf||sz[find(1)]!=n||need!=m)
			{
				cout<<"ne\n";
				continue;
			}
			for(int i=1;i<=m;i++)
			{
				int a=E[i][0],b=E[i][1];
				add(a,b),add(b,a);
			}
			tf=chk(pre,1);
			if(!tf)cout<<"ne\n";
			else cout<<"da\n";
		}
		return 0;
	}
}

int main()
{
	
	kanade::main();
	return 0;
}
```
