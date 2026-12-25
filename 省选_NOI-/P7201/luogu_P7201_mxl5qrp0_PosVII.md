**前言**

------------

好题，这得算紫题吧。

赛时快读打挂了，倒霉。

**思路**

------------

没有环，说明该图一定是个森林，建立一个虚点连上所有树即可。

在树上，又要最优解，考虑使用树形动态规划。

考虑定义状态：$dp_{i,j}$ 表示在 $i$ 号结点，已经分享了 $j$ 个答案时需要 džumbus 数量的最小值。

此时我们还要确定 $i$ 结点的状态：已经达到需求量但没有做出贡献 $2$、已经达到需求量且已做出贡献 $1$、未达到需求量 $0$。

然后就是正常的树形动态规划，难点只有：当 $i$ 结点还是 $2$ 时，它可以和其孩子中的一个 $1$ 或 $2$ 完成分享。

其它的转移过程见代码吧。

**code**

------------

```
#include<bits/stdc++.h>
using namespace std;
template<typename G> inline void read(G &x) {x=0;G f=1;char ch=getchar();while((ch<'0'||ch>'9')&&ch!='-') ch=getchar();if(ch=='-') f=-1,ch=getchar();while(ch>='0'&&ch<='9') {x=x*10+(ch^48);ch=getchar();}x*=f;}
const int MAXN=3e3+5;
int head[MAXN],nxt[MAXN],to[MAXN],val[MAXN],cnt;
void add(int u,int v) {
	nxt[++cnt]=head[u],head[u]=cnt,to[cnt]=v;
	nxt[++cnt]=head[v],head[v]=cnt,to[cnt]=u;
}
int fa[MAXN];
int fin(int x) {
	if(fa[x]==x) return x;
	return fa[x]=fin(fa[x]);
}
void uni(int x,int y) {
	int dx=fin(x),dy=fin(y);
	if(dx<dy) swap(dx,dy);
	fa[dx]=dy;
}
int n,m,q,siz[MAXN];
long long dp[MAXN][MAXN][3],ans[MAXN],x;
void dfs(int p,int las) {
	dp[p][0][0]=0,dp[p][0][2]=val[p],siz[p]=1;
	for(int l=head[p];l;l=nxt[l]) {
		int tmp=to[l];
		if(tmp!=las) {
			dfs(tmp,p);
			siz[p]+=siz[tmp];
			for(int j=siz[p];j>=0;--j) {
				for(int k=min(j,siz[tmp]);k>=0;--k) {
					dp[p][j][0]=min(dp[p][j][0],dp[p][j-k][0]+min(dp[tmp][k][0],min(dp[tmp][k][1],dp[tmp][k][2])));
					dp[p][j][2]=min(dp[p][j][2],dp[p][j-k][2]+dp[tmp][k][0]);
					dp[p][j][1]=min(dp[p][j][1],dp[p][j-k][1]+min(dp[tmp][k][0],dp[tmp][k][1]));
					if(j-k>=1) dp[p][j][1]=min(dp[p][j][1],min(dp[p][j-k-1][2]+dp[tmp][k][1],dp[p][j-k-1][1]+dp[tmp][k][2]));
					if(j-k>=2) dp[p][j][1]=min(dp[p][j][1],dp[p][j-k-2][2]+dp[tmp][k][2]);
				}
			}
		}
	}
}
int u,v;
int main() {
	memset(dp,0x3f,sizeof(dp));
	read(n),read(m);val[n+1]=2e9;
	for(int i=1;i<=n;++i) {
		read(val[i]);
		fa[i]=i;
	}
	for(int i=1;i<=m;++i) {
		read(u),read(v);
		add(u,v),uni(u,v);
	}
	for(int i=1;i<=n;++i) {
		if(fin(i)==i) add(i,n+1);
	}
	dfs(n+1,0);
	ans[n+1]=LONG_LONG_MAX;
	for(int i=n;i;--i) {
		ans[i]=min(ans[i+1],dp[n+1][i][0]); 
	}
	read(q);
	while(q--) {
		read(x);
		int idx=upper_bound(ans+1,ans+1+n,x)-ans-1;
		printf("%d\n",idx);
	}
	return 0;
}
```
