SG 函数拍脸上了，问题是怎么维护。

枚举删掉的点 $x$，去掉链 $\{1\rightarrow x\}$ 后会被分成若干个子树，那么删掉点 $x$ 的贡献就是所有子树 sg 值的异或和，最后取 $\text{mex}$ 即可。

一个最直观的想法是树剖维护轻子树信息，这样单个树是 $O(n\log n)$ 的，但递归做子树就变成 $O(n^2\log n)$ 了。

考虑将 sg 值用类似 dp 的方法转移。具体地，对于一个子树，记录下删去每个点的贡献。发现子树向父亲转移的过程中，一个子树内点的变化是一致的，即异或上其他子树的 sg 值。套上启发式合并后问题变为单点插入，全局异或，全局求 $\text{mex}$，01Trie 维护即可。 

时间复杂度 $O(n\log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define il inline
using namespace std;
const int maxn=100010;
const int MAXN=maxn*400;
il int read(){
	int x=0;
	char c=getchar();
	for(;!(c>='0'&&c<='9');c=getchar());
	for(;c>='0'&&c<='9';c=getchar())
		x=(x<<1)+(x<<3)+c-'0';
	return x;
}
struct edge{
	int v,to;
}e[maxn<<1];
int head[maxn],ecnt;
void addedge(int u,int v){
	e[++ecnt].v=v,e[ecnt].to=head[u],head[u]=ecnt;
}
int rt[maxn],cnt;
int trie[MAXN][2],sz[MAXN];
int siz[maxn],zson[maxn];
int sg[maxn],f[maxn],ex_xor[maxn];
set<int>s[maxn];
bool vis[maxn];
int T,n,m;
void clear(){
	for(int i=1;i<=n;i++){
		s[i].clear(),vis[i]=0;
		sg[i]=f[i]=ex_xor[i]=0;
		siz[i]=zson[i]=rt[i]=head[i]=0;
	}
	for(int i=1;i<=cnt;i++)
		sz[i]=trie[i][0]=trie[i][1]=0;
	ecnt=cnt=0;
	
}
bool chk(int t,int v){
	int x=rt[t];
	for(int i=19;~i&&x;i--)
		x=trie[x][(v>>i)&1];
	return x;
}
void Insert(int t,int v){
	if(chk(t,v)) return ;
//	printf("Insert(%d,%d)\n",t,v);
	if(!rt[t]) rt[t]=++cnt;
	int x=rt[t]; sz[x]++;
	for(int i=19;~i;i--){
		int c=(v>>i)&1;
		if(!trie[x][c]) trie[x][c]=++cnt;
		x=trie[x][c],sz[x]++;
	}
}
int getsg(int t){
	int x=rt[t],v=ex_xor[t],sg=0;
	for(int i=19;~i;i--){
		if(sz[trie[x][(v>>i)&1]]==(1<<i))
			x=trie[x][(v>>i)&1^1],sg^=1<<i;
		else x=trie[x][(v>>i)&1];
	}return sg;
}
void dfs1(int fa,int x){
	siz[x]=1,vis[x]=1;
	for(int i=head[x];i;i=e[i].to)
		if(e[i].v^fa){
			dfs1(x,e[i].v),siz[x]+=siz[e[i].v];
			if(siz[zson[x]]	<siz[e[i].v]) zson[x]=e[i].v;
		}
}
void dfs2(int fa,int x){
	int XOR=0;
	if(zson[x]){
		dfs2(x,zson[x]);
		f[x]=f[zson[x]];
		XOR^=sg[zson[x]];
	}
	else f[x]=x;
	for(int i=head[x];i;i=e[i].to)
		if(e[i].v!=fa&&e[i].v!=zson[x]) 
			dfs2(x,e[i].v),XOR^=sg[e[i].v];
	ex_xor[f[x]]^=XOR^sg[zson[x]];
	for(int i=head[x];i;i=e[i].to)
		if(e[i].v!=fa&&e[i].v!=zson[x])
			for(int y:s[f[e[i].v]]){
				Insert(f[x],(y^XOR^sg[e[i].v])^ex_xor[f[e[i].v]]^ex_xor[f[x]]);
				s[f[x]].insert((y^XOR^sg[e[i].v])^ex_xor[f[e[i].v]]^ex_xor[f[x]]);
			}
	Insert(f[x],XOR^ex_xor[f[x]]);
	s[f[x]].insert(XOR^ex_xor[f[x]]);
	sg[x]=getsg(f[x]); 
} 
int main(){
	T=read();
	while(T--){
		n=read(),m=read();
		for(int i=1;i<=m;i++){
			int x=read(),y=read();
			addedge(x,y),addedge(y,x);
		}
		int XOR=0;
		for(int i=1;i<=n;i++)
			if(!vis[i]) dfs1(0,i),dfs2(0,i),XOR^=sg[i];
//		printf("%d\n",XOR);
		puts(XOR?"Alice":"Bob");
		clear(); 
	}
	return 0;
}
```
