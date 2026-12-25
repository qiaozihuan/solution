前言：这是一道很好的图论相关的结论板子题。

 [题目传送门](https://www.luogu.com.cn/problem/P4126)
# 1. 前置芝士：最小割的必须边与可行边
想必大家都已经知道二分图最大匹配的必须边与可行边的求法了吧：

- `必须边`：$u \to v$ 流量为 $1$，并且 $u$，$v$ 两点在残量网络中不属于一个强连通分量；

- `可行边`：$u \to v$ 流量为 $1$，或者 $u$，$v$ 两点在残量网络中属于一个强连通分量。

类似的，我们可以知道如何求最小割的必须边与可行边：

- `必须边`：$u \to v$ 满流且 $u$，$v$ 在残量网络中不属于一个强联通分量；

- `可行边`：$u \to v$ 满流且 $u$ 与 $S$，$v$ 与 $T$ 在残量网络中属于一个强连通分量。
    


至于如何证明，请各位 dalao 问度娘（~~我有一个很巧妙的证明，只是这里写不下）~~……

# 2.CODE
代码有一点细节：

1. tarjan 求强联通分量是要加 `if(!val[i]) continue;` 这句话，跳过满流的边
2. dinic 要写对当前弧优化（~~这应该不用说了吧）~~

**代码**：

```cpp
//蒟蒻一枚
#include<bits/stdc++.h>
#define re register
#define il inline
#define gc() getchar()
#define rep(i,a,b) for(re int i=a;i<=b;i++)
#define per(i,a,b) for(re int i=a;i>=b;i--)
#define tep(i,x) for(re int i=head[x];~i;i=ne[i])
#define inf 0x3f3f3f3f
using namespace std;
template<typename T> inline void read(T &x){
	T f=1;x=0;char ch=gc();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=gc();}
	while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+(ch&15),ch=gc();
	x*=f;
}
template<typename T> inline void write(T x){
	if(x<0) putchar('-'),x=-x;
   	if(x>9) write(x/10);
   	putchar(('0'+x%10));
}
template <typename T,typename ...Args> inline
void read(T &x,Args &...args){read(x);read(args...);}
template<typename T> inline void write(T x,char c){write(x),putchar(c);}
const int N=10005,M=4e5+10;
int n,m,S,T,head[N],idx=1,to[M],ne[M],val[M];
int cur[N],dep[N];
int Ti,dfn[N],low[N],ins[N],st[N<<1],top,col[N],cnt_scc;
int pos[M],ans1[M],ans2[M];
il void _add(int u,int v,int w){
	to[++idx]=v,ne[idx]=head[u],head[u]=idx,val[idx]=w;
	to[++idx]=u,ne[idx]=head[v],head[v]=idx,val[idx]=0;
}
il bool bfs(){
	memset(dep,-1,sizeof dep);
	queue<int> q;
	q.push(S);dep[S]=0,cur[S]=head[S];
	while(!q.empty()){
		int x=q.front();q.pop();
		tep(i,x){
			int y=to[i];
			if(val[i]&&dep[y]==-1){
				dep[y]=dep[x]+1;
				cur[y]=head[y];
				if(y==T) return 1;
				q.push(y);
			}
		}
	}
	return 0;
}
il int dfs(int x=S,int lim=inf){
	if(x==T) return lim;
	int res=lim;
	for(int i=cur[x];~i&&res;i=ne[i]){
		int y=to[i];
		cur[x]=i;
		if(val[i]&&dep[y]==dep[x]+1){
			int ad=dfs(y,min(val[i],res));
			if(!ad) dep[y]=-1;
			val[i]-=ad,val[i^1]+=ad,res-=ad;
		}
	}
	return lim-res;
}
il void dinic(){
	int res=0,ad;
	while(bfs()) while(ad=dfs()) res+=ad;
	return ;
}
il void tarjan(int x){
	dfn[x]=low[x]=++Ti;
	st[++top]=x,ins[x]=1;
	for(int i=head[x];~i;i=ne[i]){
		int y=to[i];
		if(!val[i]) continue;
		if(!dfn[y]){
			tarjan(y);
			low[x]=min(low[x],low[y]);
		}
		else if(ins[y]) low[x]=min(low[x],dfn[y]);
	}
	if(dfn[x]==low[x]){
		cnt_scc++;
		int u;
		do{
			u=st[top--];
			ins[u]=0;
			col[u]=cnt_scc;
		}while(u!=x);
	}
}
signed main(){
	//ios::sync_with_stdio(false);
	//cin.tie(0);cout.tie(0);
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	memset(head,-1,sizeof head);
	read(n,m,S,T);
	int u,v,w;
	rep(i,1,m){
		read(u,v,w);
		_add(u,v,w);
		pos[i]=idx-1;
	}
	dinic();
	rep(i,1,n) if(!dfn[i]) tarjan(i);
	rep(i,1,m){
		int u=to[pos[i]^1],v=to[pos[i]];
		if(!val[pos[i]]){
			write(col[u]!=col[v]?1:0);putchar(' ');
			write(((col[u]==col[S])&&(col[v]==col[T]))?1:0); putchar('\n');
		}
		else putchar('0'),putchar(' '),putchar('0'),putchar('\n');
	}
	return 0;
}

```
