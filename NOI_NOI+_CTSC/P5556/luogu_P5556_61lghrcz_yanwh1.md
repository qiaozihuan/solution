# 题目大意
给你一棵树，需要完成以下两个操作：

- 将编号分别为 $x,y$ 两点间的简单路径上的点的值异或上一个值 $z$。

- 判断 $x,y$ 两点间的简单路径上的点的值的集合，是否存在两个不相等的子集（包括空集），使得两个子集的异或和相同。

# 思路解析
在看到树上路径问题时，第一个想法一定是树剖。并且看到两个操作都与异或和相关，于是我们考虑线性基：

对于询问操作，我们首先考虑暴力将路径上每一个点的值加入线性基数组，如果无法插入，那就说明我们可以通过已插入的数通过异或得到无法插入的数，那么就一定可以得到两个不相等且异或和相同的子集。

再看一眼数据范围，就能发现：$v_{i},z < 2^{30}$，所以线性基最多只能插入三十一个数，于是我们可以暴力插入。

剩下的修改操作就是基础了，直接上线段树或树状数组都行。
# 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
inline int read(){
    int f=0,t=0;
    char c=getchar();
    while(!isdigit(c)) t|=(c=='-'),c=getchar();
    while(isdigit(c)) f=(f<<3)+(f<<1)+c-48,c=getchar();
    return t?-f:f;
}
inline void write(int x) {
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar('0'+x%10);
}const int N=1e5+5;
int w[N],head[N],to[N<<1],nxt[N<<1],xxj[31],cnt,n,q;
inline void add(int u,int v){nxt[++cnt]=head[u],to[cnt]=v,head[u]=cnt;}
int f[N],son[N],dep[N],sz[N],top[N],dfn[N],qwe[N],tr[N],tot;
inline void dfs1(int u,int fa){
	f[u]=fa,dep[u]=dep[fa]+1,sz[u]=1;
	for(rint i=head[u];i;i=nxt[i]){
		int v=to[i];if(v==fa)continue;
		dfs1(v,u);sz[u]+=sz[v];
		if(sz[v]>sz[son[u]])son[u]=v;
	}
}inline void dfs2(int u,int t){
	dfn[u]=++tot,qwe[tot]=u,top[u]=t;
	if(!son[u])return;
	dfs2(son[u],t);
	for(rint i=head[u];i;i=nxt[i]){
		int v=to[i];if(v==f[u]||v==son[u])continue;
		dfs2(v,v);
	}
}inline void update(int l,int r,int x){
	for(;l<=n;l+=l&-l)tr[l]^=x;r++;
	for(;r<=n;r+=r&-r)tr[r]^=x;
}inline int query(int p){
	int ans=0;
	for(;p;p-=p&-p)ans^=tr[p];
	return ans;
}inline void update_tree(int u,int v,int x){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		update(dfn[top[u]],dfn[u],x);
		u=f[top[u]];
	}if(dep[u]>dep[v])swap(u,v);
	update(dfn[u],dfn[v],x);
}inline int up(int x){
	for(rint i=30;i>=0;i--){
		if(!(x>>i))continue;
		if(!xxj[i]){
			xxj[i]=x;
			return 0;
		}x^=xxj[i];
	}return 1;
}inline int query_tree(int u,int v){
	int flag=0;
	while(u!=v){
		if(dep[u]<dep[v])swap(u,v);
		flag|=up(query(dfn[u]));u=f[u];
		if(flag==1)break;
	}flag|=up(query(dfn[u]));
	return flag;
}signed main(){
	n=read(),q=read();
	for(rint i=1;i<=n;i++)w[i]=read();
	for(rint i=1;i<n;i++){
		int u=read(),v=read();
		add(u,v),add(v,u);
	}dfs1(1,0),dfs2(1,1);
	for(rint i=1;i<=n;i++)update(i,i,w[qwe[i]]);
	while(q--){
		char c=getchar();
		while(c<'A'||c>'Z')c=getchar();
		if(c=='U'){
			int u=read(),v=read(),x=read();
			update_tree(u,v,x);
		}if(c=='Q'){
			int u=read(),v=read();
			if(query_tree(u,v))printf("YES");
			else printf("NO");
			puts("");
			for(rint i=30;i>=0;i--)xxj[i]=0;
		}
	}
	return 0;
}
```
