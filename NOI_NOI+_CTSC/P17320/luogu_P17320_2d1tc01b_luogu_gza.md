考虑第一个粉色点会将树分为若干个连通块，不妨设棕色点在其中一个连通块（下文称棕色点连通块）里面，其他连通块中的点的贡献是显然的。

一些手玩就会发现棕色点选完以后粉色点再选，实际上会给答案加上棕色点连通块删去棕色点后的最大连通块大小。棕色点为了让答案最小，显然会选择棕色点连通块的重心来放置棕色点。

现在问题转化为了求【每个子树去掉重心后的最大连通块大小】和【整棵树扣掉每个子树后去掉重心后的最大连通块大小】。

这两者其实是等价的，我们先尝试把重心算出来。有性质：树的重心一定是 dfs 序第 $\lceil \frac n2 \rceil$ 个点的祖先。我们找出 dfs 序第 $\lceil \frac n2 \rceil$ 个点后倍增往上跳即可。

那怎么算去掉重心后的最大连通块大小呢？子树的情形是容易的，整棵树扣掉一个子树后 siz 可能会改变，但是只会改变重心的一个儿子的子树大小，因此维护每个点的儿子子树大小最大和次大即可。

我代码严格按照这个写的，可以看看。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace gza{
	#define int long long
	#define pb push_back
	#define MT int TTT=R;while(TTT--)
	#define pc putchar
	#define R read()
	#define fo(i,a,b) for(int i=a;i<=b;i++)
	#define rep(i,a,b) for(int i=a;i>=b;i--)
	#define m1(a,b) memset(a,b,sizeof a)
	namespace IO
	{
		inline int read()
		{
		    int x=0;
		    char ch=getchar();
		    bool f=0;
		    while(!isdigit(ch)){if(ch=='-') f=1;ch=getchar();}
		    while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
		    if(f) x=-x;
		    return x;    
		}
		template<typename T> inline void write(T x)
		{
		    if(x<0) pc('-'),x=-x;
		    if(x>9) write(x/10);
		    pc(x%10+'0');
		}
	};
	using namespace IO;
	
	const int N=5e5+10,L=19;
	int C,n;
	vector<int> g[N];
	int dfn[N],dfo[N],siz[N],mxs[N],sec[N],mxso[N],seco[N],tim;
	int fa[N][L];
	int maxp[N],omaxp[N];
	void dfs(int u,int fa)
	{
		gza::fa[u][0]=fa;
		dfo[dfn[u]=++tim]=u,siz[u]=1;
		for(auto j:g[u]) if(j!=fa) dfs(j,u),siz[u]+=siz[j];
	}
	int get(int u,int x)
	{
		if(!u) return 0;
		if(dfn[u]<=dfn[x]&&dfn[x]+siz[x]-1<=dfn[u]+siz[u]-1) return siz[u]-siz[x];
		return siz[u];
	}
	int get(int l,int r,int x)
	{
		if(x<l) return x;
		return r+(x-(l-1));
	}
	void main(){
		n=R;
		fo(i,1,n-1)
		{
			int u=R,v=R;
			g[u].pb(v),g[v].pb(u);
		}
		dfs(1,0);
		fo(i,1,n)
		{
			for(auto j:g[i]) if(j!=fa[i][0])
			{
				if(siz[j]>mxs[i]) sec[i]=mxs[i],seco[i]=mxso[i],mxs[i]=siz[j],mxso[i]=j;
				else if(siz[j]>sec[i]) sec[i]=siz[j],seco[i]=j;
			}
		}
		fo(j,1,18) fo(i,1,n) fa[i][j]=fa[fa[i][j-1]][j-1];
		fo(i,1,n)
		{
			int all=siz[i],rt=dfo[dfn[i]+(siz[i])/2];
			rep(j,18,0) if(fa[rt][j])
			{
				if(siz[fa[rt][j]]*2<all) rt=fa[rt][j]; 
			}
			if(siz[rt]*2<all) rt=fa[rt][0];
			maxp[i]=max(all-siz[rt],mxs[rt]);
		}
		fo(i,2,n)
		{
			int all=n-siz[i],rt=dfo[get(dfn[i],dfn[i]+siz[i]-1,(all+1)/2)];
			// if(i==3) cout<<all<<' '<<rt<<endl;
			rep(j,18,0) if(fa[rt][j]) if(get(fa[rt][j],i)*2<all) rt=fa[rt][j];
			if(get(rt,i)*2<all) rt=fa[rt][0];
			omaxp[i]=max({all-get(rt,i),get(mxso[rt],i),get(seco[rt],i)});
		}
		// cout<<omaxp[3]<<endl;
		int res=0;
		fo(x,1,n)
		{
			//x pink
			int ans=1e18;
			for(auto j:g[x]) if(j!=fa[x][0]) ans=min(ans,n-siz[j]+maxp[j]);
			ans=min(ans,siz[x]+omaxp[x]);
			// if(ans==5) cout<<x<<endl;
			res=max(res,ans);
		}
		write(res),puts("");
	}
}
signed main(){
	gza::main();
}
```
