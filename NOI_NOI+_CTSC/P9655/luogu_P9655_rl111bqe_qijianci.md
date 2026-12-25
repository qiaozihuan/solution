比较暴力的一种做法，简单易懂。

首先我们容易得到一个 $O(n^2)$ 的暴力来求出以每个节点为根的最大联通块。

考虑自下而上递推的优化这个过程。

为方便起见我们下面用 $1$ 表示左括号，用 $0$ 表示右括号。

若当前节点为 $1$ ：

> 若儿子为 $1$，则当前节点与儿子构成的最大连通块下方的 $0$ 节点构成连通块。
> 
> 若儿子为 $0$，则当前节点与儿子下方的连通块可直接并起来。

若当前节点为 $0$：

> 那么不用操作等上方的节点来更新它即可。

举个例子

![](https://cdn.luogu.com.cn/upload/image_hosting/h75u10e9.png)

此时整个树的根节点为 $1$，它的右儿子为 $1$，那么它可以与红连通块下方的 $0$ 构成连通块。它的左儿子为 $0$,那么它可以与左儿子下方的黄联通块合并。

最后构成的就是这样一个紫色的大连通块。

![](https://cdn.luogu.com.cn/upload/image_hosting/cxe3v4xh.png)

具体实现我们可以用三个数组分别记录与当前连通块可以合并的联通块，当前联通块不算上合并连通块的叶子节点，当前联通块下的 $0$ 节点。

转移的时候若儿子为 $0$ 节点就直接放入叶节点集合，并合并下方连通块和记录下方 $0$ 节点。若儿子为 $1$ 节点就找儿子连通块和与儿子联通块合并的块下方的 $0$ 节点放入叶节点集合，并合并下方连通块和记录下方 $0$ 节点。

容易证明这样每个节点只会被当作叶节点放入一次。

最后每个节点答案就是叶节点与自身构成的联通块大小加上与之合并的连通块大小。

算答案的部分可用类似建虚树的方法解决。

复杂度找叶节点部分 $O(n)$,算答案 $O(n \log n)$。

所以总复杂度 $O(n \log n)$。

下面是代码，细节不懂的可以看注释。

```
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,f[N],a[N],fa[N],ans;
int dfn[N],dfc,dep[N],st[N<<2][21],pos[N],num;
string s;
vector<int>e[N];
vector<int>t1[N],t2[N],t3[N];
\\t1表示的是与当前联通块可以合并的连通块
\\t2表示的是当前联通块下的0节点
\\t3表示的是当前联通块的叶子节点
int Min(int x,int y){return dep[x]<dep[y]?x:y;}
int lca(int x,int y){
	x=pos[x],y=pos[y];
	if(x>y)swap(x,y);
	int k=__lg(y-x+1);
	return Min(st[x][k],st[y-(1<<k)+1][k]);
}
bool v[N];
void calc(int x,int now){
	v[now]=true;
	t3[x].push_back(now);
    \\放入叶节点集合
	for(auto u:e[now]){
		if(u==fa[now])continue;
		if(!a[u])t2[x].push_back(u);
        \\记录下方的0节点
		else if(t3[u].size())t1[x].push_back(u);
        \\与下方合并
	}
}
void sol(int x,int now){
	for(auto u:t2[now])calc(x,u);
	for(auto u:t1[now])sol(x,u);
}
void dfs(int x){
	st[pos[x]=++num][0]=x;
	dfn[x]=++dfc,dep[x]=dep[fa[x]]+1;
	for(auto u:e[x]){
		if(u==fa[x])continue;
		fa[u]=x,dfs(u),st[++num][0]=x;
		if(a[x]){
			if(a[u])sol(x,u);
			else calc(x,u);
		}
	}
}
int c[N];
bool cmp(int x,int y){return dfn[x]<dfn[y];}
void gtans(int x){
	for(auto u:e[x]){
		if(u==fa[x])continue;
		gtans(u);
	} int cnt=0;
	if(t3[x].empty())return;
	for(auto u:t1[x])f[x]+=f[u];
    \\记得加上合并的联通块的答案
	for(auto u:t3[x])c[++cnt]=u;
	c[++cnt]=x,sort(c+1,c+1+cnt,cmp);
	for(int i=cnt;i>1;--i)c[++cnt]=lca(c[i],c[i-1]);
	sort(c+1,c+1+cnt,cmp);
	for(int i=2;i<=cnt;++i){
		int L=lca(c[i-1],c[i]);
		f[x]+=dep[c[i]]-dep[L];
	} ans=max(ans,++f[x]);
    \\类似建虚树算答案
}
signed main(){
	ios::sync_with_stdio(false);
	int i,j,k,l,r,x,y,z;
	cin>>n>>s;
	for(i=0;i<s.size();++i)a[i+1]=(s[i]=='(');
	for(i=2;i<=n;++i){
		cin>>x>>y;
		e[x].push_back(y);
		e[y].push_back(x);
	} dfs(1);
	for(j=1;(1<<j)<=num;++j)
		for(i=1;i+(1<<j)-1<=num;++i)
			st[i][j]=Min(st[i][j-1],st[i+(1<<(j-1))][j-1]);
	gtans(1),printf("%d\n",ans);
	return 0;
}
```
