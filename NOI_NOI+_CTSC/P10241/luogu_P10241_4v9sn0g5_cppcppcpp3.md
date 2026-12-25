[Link](https://www.luogu.com.cn/problem/P10241)

来篇 dsu on tree。

题目就是把 LIS 的问题搬到了树上。考虑任何一个合法的方案都可以拆成一段从底向上的所选 $a_i$ 递增的序列和一段从上往下的所选 $a_i$ 递增（即从底向上 $a_i$ 递减）的序列。

考虑在一个方案起点和终点的 LCA 处计入它的贡献。沿用处理序列 LIS 的 dp 思路，这里设 $dp_{u,0/1}$ 表示从子树中某个点到 $u$ 的 $a_i$ 最长递增/递减子序列长度。对 $a_i$ 离散化，用两个权值树状数组分别维护子树内满足 $a_x<a_u$ 的 $\max dp_{x,0}$ 和满足 $a_x>a_u$ 的 $\max dp_{x,1}$。先处理完轻儿子清空 BIT，再处理重儿子并保留其对 BIT 的修改。

令 $w_1(u),w_2(u)$ 分别为已经在 BIT 中满足 $a_x<a_u$ 的 $\max dp_{x,0}$ 和满足 $a_x>a_u$ 的 $\max dp_{x,1}$。在暴力插入轻子树 $subtree(v)$ 前，更新答案的方式有两种：

- 以 $u$ 为 LCA 的方案选择了 $a_u$：对于 $subtree(v)$ 中所有 $a_x<a_u$ 的 $x$，令 $ans\leftarrow \max (ans,w_2(u)+dp_{x,0}+1)$；同理对于 $a_x>a_u$ 的 $x$，令 $ans\leftarrow \max (ans,w_1(u)+dp_{x,1}+1)$。
- 以 $u$ 为 LCA 的方案不选 $a_u$：对于一个 $x$，更新 $ans=\max(ans,dp_{x,0}+w_2(x),dp_{x,1}+w_1(x))$。

然后直接将 $subtree(v)$ 内所有点的 $dp$ 值插入 BIT 即可。最后令 $dp_{i,0}=w_1(u)+1,dp_{i,1}=w_2(u)+1$，并以此更新答案、把 $u$ 插入 BIT。

时间复杂度 $O(n\log^2 n)$。

```cpp
// Problem: P10241 [THUSC 2021] 白兰地厅的西瓜
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P10241
// Memory Limit: 512 MB
// Time Limit: 1000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;

static char buf[1000000],*p1=buf,*p2=buf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++
inline int wrd(){int x=0,f=1;char c=getchar();while(c<'0' || c>'9'){if(c=='-') f=-1;c=getchar();}while(c>='0' && c<='9') {x=(x<<3)+(x<<1)+c-48;c=getchar();}return x*f;}
inline void write(int x){static char buf[20];static int len=-1;if(x<0)putchar('-'),x=-x;do buf[++len]=x%10,x/=10;while(x);while(len>=0)putchar(buf[len--]+48);}

int n,as,a[N],b[N],len;
vector<int> e[N];

int f[N],sz[N],gs[N],dfn[N],mp[N],tot;

void dfs1(int u,int fa){
	f[u]=fa,sz[u]=1,mp[dfn[u]=++tot]=u;
	for(int v:e[u]){
		if(v==fa) continue;
		dfs1(v,u),sz[u]+=sz[v];
		if(sz[gs[u]]<sz[v]) gs[u]=v;
	}
}

struct BIT1{
	int b[N];
	void add(int x,int k){for(int i=x;i<=n;i+=(i&(-i)))b[i]=max(b[i],k);}
	void del(int x){for(int i=x;i<=n;i+=(i&(-i)))b[i]=0;}
	int ask(int x){int as=0;for(int i=x;i;i-=(i&(-i)))as=max(as,b[i]);return as;}
}T1;
struct BIT2{
	int b[N];
	void add(int x,int k){for(int i=x;i;i-=(i&(-i)))b[i]=max(b[i],k);}
	void del(int x){for(int i=x;i;i-=(i&(-i)))b[i]=0;}
	int ask(int x){int as=0;for(int i=x;i<=n;i+=(i&(-i)))as=max(as,b[i]);return as;}
}T2;

int dp[N][2];

void ins(int u){
	T1.add(a[u],dp[u][0]),T2.add(a[u],dp[u][1]);
	for(int v:e[u]) if(v^f[u]) ins(v);
}
void clr(int u){
	T1.del(a[u]),T2.del(a[u]);
	for(int v:e[u]) if(v^f[u]) clr(v);
}

void dfs2(int u){
	for(int v:e[u]) if(v^f[u] && v^gs[u]) dfs2(v),clr(v);
	if(gs[u]) dfs2(gs[u]);
	for(int v:e[u]){
		if(v==f[u] || v==gs[u]) continue;
		int w1=T1.ask(a[u]-1)+1,w2=T2.ask(a[u]+1)+1;
		for(int i=dfn[v];i<=dfn[v]+sz[v]-1;++i){
			int x=mp[i];
			if(a[x]>a[u]) as=max(as,dp[x][1]+w1);
			if(a[x]<a[u]) as=max(as,dp[x][0]+w2);
			as=max(as,dp[x][1]+T1.ask(a[x]-1));
			as=max(as,dp[x][0]+T2.ask(a[x]+1));
		}
		ins(v);
	}
	dp[u][0]=max(dp[u][0],T1.ask(a[u]-1)+1),
	dp[u][1]=max(dp[u][1],T2.ask(a[u]+1)+1);
	as=max(as,dp[u][0]),as=max(as,dp[u][1]);
	T1.add(a[u],dp[u][0]),T2.add(a[u],dp[u][1]);
}

signed main(){
	n=wrd();
	for(int i=1;i<=n;++i) b[i]=a[i]=wrd();
	sort(b+1,b+n+1),len=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;++i) a[i]=lower_bound(b+1,b+len+1,a[i])-b;
	for(int i=1;i<n;++i){
		int u=wrd(),v=wrd();
		e[u].push_back(v),e[v].push_back(u);
	}
	dfs1(1,0);
	dfs2(1);
	write(as);
}
```
