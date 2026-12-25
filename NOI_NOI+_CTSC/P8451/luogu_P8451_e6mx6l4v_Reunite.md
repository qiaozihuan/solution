简单题。

## 一
---

再怎么绕也离不开多模匹配的中心。稍微考虑一下，发现这个字符串集的生成方式是一个树的形态，考虑建出这个操作树。

操作树的边权为空或者是一个字符串，对应的分别为操作 $2$ 的直接继承和操作 $1$ 的加入一个字符串。操作树上的点也显然地分为没有询问的点和有询问的点了。

那么现在题目就转化为，对于操作树上所有的询问点，查询以其到根的链上所有的边权为模式串，在给定文本串中的出现次数和。正确性是显然的，因为这只是直观化和熟悉化了题意。

按照套路建出 ACAM、fail 树，顺便记录模式串的结尾节点。因为我们都有操作树了，且询问的是从根到当前节点的信息，那直接树上遍历一遍就好了。统计出现次数和是套路的，把匹配转化为 fail 树上的链数点，再转化为子树加，单点求和，不再赘述。

具体地，我们 dfs 这棵树，若该节点是需要从父节点加入一个字符串，那么我们就用树状数组加入新的字符串的贡献。若该节点需要询问，那直接把文本串在 ACAM 上跑一遍，顺便记录贡献即可。离开该节点时再把该节点的贡献撤销即可。

## 二
---

总时间复杂度是 $O(|S||\sum|+(n+q)\log_2|S|)$。

代码十分好写，可以一发过的。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <queue>
using namespace std;

int n,tot,tm;
char c[500005];
int ed[500005];
int op[500005];
int sz[1000005];
int dfn[1000005];
int ans[500005];
int fail[1000005];
int son[1000005][26];
vector <char> g[500005];
vector <int> e[500005];
vector <int> gg[500005];

inline int insert(){
	int len=strlen(c+1),u=0;
	for(int i=1;i<=len;i++){
		if(!son[u][c[i]-'a']) son[u][c[i]-'a']=++tot;
		u=son[u][c[i]-'a'];
	}
	return u;
}

inline void build(){
	queue <int> q;
	for(int i=0;i<26;i++)
		if(son[0][i]) q.push(son[0][i]);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=0;i<26;i++){
			int v=son[u][i];
			if(!v) son[u][i]=son[fail[u]][i];
			else fail[v]=son[fail[u]][i],q.push(v);
		}
	}
	for(int i=1;i<=tot;i++) e[fail[i]].emplace_back(i);

	return ;
}

int t[1000005];
inline void add(int x,int k){while(x<=tm) t[x]+=k,x+=x&-x;return ;}
inline int ask(int x){int s=0;while(x) s+=t[x],x^=x&-x;return s;}

inline void init(int u){dfn[u]=++tm,sz[u]=1;for(int v:e[u]) init(v),sz[u]+=sz[v];}

inline int get(int id){
	int u=0,s=0;
	for(char c:g[id]) u=son[u][c-'a'],s+=ask(dfn[u]);
	return s;
}

inline void dfs(int u){
	if(op[u]==1) add(dfn[ed[u]],1),add(dfn[ed[u]]+sz[ed[u]],-1);
	else ans[u]=get(u);
	for(int v:gg[u]) dfs(v);
	if(op[u]==1) add(dfn[ed[u]],-1),add(dfn[ed[u]]+sz[ed[u]],1);
}

int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		int x;
		scanf("%d%d%s",&op[i],&x,c+1);
		gg[x].emplace_back(i);
		if(op[i]==1) ed[i]=insert();
		else{
			int len=strlen(c+1);
			g[i].resize(len);
			for(int j=1;j<=len;j++) g[i][j-1]=c[j];
		}
	}
	build();
	init(0);
	dfs(0);
	for(int i=1;i<=n;i++) 
		if(op[i]==2) printf("%d\n",ans[i]);

	return 0;
}
```
