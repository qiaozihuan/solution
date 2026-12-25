感谢 [Syx](https://www.luogu.com.cn/user/852144) 帮助我调题！

____

这题比较复杂，需要对异或、01-trie 和树的性质有较深的理解。

首先这个两条不相交路径一定不好做，所以转换一下，我们发现一定存在一个点，使得这两条路径一个在子树内，一个在子树外。

然后我们就把问题拆成了两个问题，分别处理之后合并就行了。

发现边权还是不好做，可以再转化一步，由异或的性质我们知道，一个数异或两遍是会变成 $0$ 的，所以一条路径 $(x,y)$ 的异或和就是 $(1,x)$ 异或上 $(1,y)$，于是我们把边权转化成了点权。

现在可以分类讨论了，在子树内的情况就是求子树内两点的最大异或和，我们发现我们可以很容易通过 01-trie 算出这个最大异或和，但是每次都要重新算一遍的话，复杂度肯定是会爆炸的。

解决方法是每次不重新算，把子树内的信息合并，也就是将子树的所有 01-trie 进行启发式合并，这样就可以快速得到根节点的信息。

至于在子树外的情况，和 [P8511 [Ynoi Easy Round 2021] TEST_68](https://www.luogu.com.cn/problem/P8511) 是完全一样的。我们发现如果求出了一条全局的最长异或路径，那么所有不包含这条路径的子树都可以用这个答案，而只有根节点到这两个点的两条链不符合这条要求。

所以对两条链再进行 dfs，从两个点往上递归，每次在递归之后向下计算答案，因为只有两条链所以时间复杂度是对的。

总时间复杂度 $O(n \log n \log V)$，$V$ 是值域，瓶颈在于启发式合并。


```cpp
#include<bits/stdc++.h>
#define N 30005
using namespace std;
int n,num,h[N],val[N],syx[N],srx[N];
int rr[N],vis[N],f[N],dep[N],siz[N],son[N];
int top[N],idx,w[N],dfn[N];
struct edge{
	int u,v,w,nxt;
}e[N*2];
void add(int u,int v,int w){
	e[++num]={u,v,w,h[u]};h[u]=num;
}
struct trie{
	int a[N<<6][2],cnt=1;
	int id[N<<6],mx=0,p=0,q=0,qwq=0;
	void clear(){
		for(int i=0;i<=cnt;++i)a[i][0]=a[i][1]=id[i]=0;cnt=1;p=q=mx=qwq=0;
	}
	void insert(int x){
		int u=1;
		for(int i=31;i>=0;--i){
			int ch=(val[x]>>i)&1;
			if(!a[u][ch])a[u][ch]=++cnt;
			u=a[u][ch];
		}
		id[u]=x;
	}
	void query(int x){
		int u=1,ans=0;
		for(int i=31;i>=0;--i){
			int ch=(val[x]>>i)&1;
			if(a[u][!ch])u=a[u][!ch],ans|=(1ll<<i);
			else u=a[u][ch];
		}
		qwq=ans;
		if(ans>mx){
			mx=ans;p=x,q=id[u];
		}
	}
}A;
void dfs1(int u,int fa){
	f[u]=fa;
	A.insert(u);A.query(u);
	for(int i=h[u];i;i=e[i].nxt){
		int v=e[i].v;
		if(v==f[u]||v==fa)continue;
		val[v]=val[u]^e[i].w;
		dfs1(v,u);
	}
}
void dfs2(int u,int lst){
	if(!u)return;
	dfs2(f[u],u);
	rr[u]=A.mx;vis[u]=1;
	A.insert(u);A.query(u);
	if(u==lst)return;
	for(int i=h[u];i;i=e[i].nxt){
		int v=e[i].v;
		if(v!=lst&&v!=f[u])dfs1(v,u);
	}
}
void solve1(){
	dfs1(1,0);
	int p=A.p,q=A.q;
	int maxn=A.mx;
	A.clear();dfs2(p,p);
	A.clear();dfs2(q,q);
	for(int i=1;i<=n;++i)syx[i]=(vis[i]?rr[i]:maxn);
	A.clear();
}
void dfs3(int u){
	dep[u]=dep[f[u]]+1;siz[u]=1;
	for(int i=h[u];i;i=e[i].nxt){
		int v=e[i].v;
		if(v==f[u])continue;
		dfs3(v);siz[u]+=siz[v];
		if(siz[v]>siz[son[u]])son[u]=v;
	}
}
void dfs4(int u,int t){
	dfn[u]=++idx;w[idx]=u;
	if(!son[u])return;
	dfs4(son[u],t);
	for(int i=h[u];i;i=e[i].nxt){
		int v=e[i].v;
		if(v==f[u]||v==son[u])continue;
		dfs4(v,v);
	}
}
void dfs5(int u,int cl){
	for(int i=h[u];i;i=e[i].nxt){
		int v=e[i].v;
		if(v==f[u]||v==son[u])continue;
		dfs5(v,0);
		srx[u]=max(srx[u],srx[v]);
	}
	if(son[u])dfs5(son[u],1),srx[u]=max(srx[u],srx[son[u]]);
	A.query(u);srx[u]=max(srx[u],A.qwq);
	A.insert(u);
	for(int i=h[u];i;i=e[i].nxt){
		int v=e[i].v;
		if(v==f[u]||v==son[u])continue;
		for(int j=dfn[v];j<=dfn[v]+siz[v]-1;++j){
			int vv=w[j];A.query(vv);
			srx[u]=max(srx[u],A.qwq);A.insert(vv);
		}
	}
	if(!cl)A.clear();
}
void solve2(){
	dfs3(1);dfs4(1,1);dfs5(1,0);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<n;++i){
		int u,v,w;cin>>u>>v>>w;
		add(u,v,w);add(v,u,w);
	}
	solve1();solve2();
	int ans=0;
	for(int i=2;i<=n;++i)ans=max(ans,syx[i]+srx[i]);
	cout<<ans;
	return 0;
}
```
