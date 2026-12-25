## [砍树](https://www.luogu.com.cn/problem/P12447)

将 $1$ 定为根。

**根据询问形式，我们可以把所有点按深度排序，然后逐个加入。**

考虑当前已经加入的包含根的连通块为 $S$，待加入的点是 $i$，如何求出 $i$ 的父亲编号。

对于已有连通块中的一条边 $(u,v)$，询问 $(i,u,v)$ 即可知道点 $i$ 位于这条边的哪一侧。

由此可以考虑分治，进一步地，由于二叉树的优良性质，总能找到一条边，把 $S$ 分成大小相差至多 $1$ 的两部分。

每次加入点就跑一遍分治，单次分治的询问次数为 $O(\log_2n)$，总询问次数为 $O(n \log_2 n)$。

但是会带有一些常数，需要注意的地方是，排序的比较函数尽量写得严格一些，否则 `std::sort` 可能会调用 $30000 \sim 40000$ 次询问。

手写排序是最保险的。

### $\text{Code}$

```c++
#include <bits/stdc++.h>
using namespace std;

const int maxn=520;
int n,tot,cnt;
int p[maxn],l[maxn],r[maxn],siz[maxn];
vector<int> e[maxn],proc,nxt;
bool vis[maxn];
map<int,int> mp[maxn][maxn];

inline int query(int x,int y,int z){
	if(mp[x][y].count(z)) return mp[x][y][z];
	if(y==0) return 2;
	if(z==0) return 1;
	if(y==z) return 0;
	if(x==z) return 2;
	if(y==z) return 1;
	int res=0;
	printf("? %d %d %d\n",x,y,z);
	fflush(stdout);
	scanf("%d",&res);
	return mp[x][y][z]=res;
}

inline void print(){
	puts("!");
	for(int i=1;i<n;i++) printf("%d %d\n",l[i],r[i]);
	fflush(stdout);
	return ;
}

inline bool cmp(int x,int y){
	int res=query(1,x,y);
	return res==1;
}

int lp,rp,minn;

void dfs1(int u,int fa,int tot){
	siz[u]=1;
	for(int v:e[u]) if(v!=fa&&vis[v]) dfs1(v,u,tot),siz[u]+=siz[v];
	if(max(siz[u],tot-siz[u])<minn){
		minn=max(siz[u],tot-siz[u]);
		lp=u,rp=fa;
	}
	return ;
}

void dfs2(int u,int fa){
	nxt.push_back(u);
	for(int v:e[u]) if(v!=fa&&vis[v]) dfs2(v,u);
	return ;
}

int get(int id,vector<int> g){
	if((int)g.size()==1) return g[0];
	for(int i=1;i<=n;i++) siz[i]=vis[i]=0;
	for(int i:g) vis[i]=1;
	lp=rp=0,minn=0x3f3f3f3f;
	dfs1(g[0],0,(int)g.size());
	nxt.clear();
	cnt++;
	if(query(id,lp,rp)==1) dfs2(lp,rp);
	else dfs2(rp,lp);
	return get(id,nxt);
}

void add(int u){
	int fa=get(u,proc);
	e[fa].push_back(u);
	e[u].push_back(fa);
	l[++tot]=fa,r[tot]=u;
	proc.push_back(u);
	return ;
}

int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++) p[i]=i;
	sort(p+2,p+1+n,cmp);
	proc.push_back(1);
	for(int i=2;i<=n;i++){
		cnt=0;
		add(p[i]);
	}
	print();
	return 0;
}
```
