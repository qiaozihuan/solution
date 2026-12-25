我们发现，在用 dfs 遍历整棵树的过程中，当前点到所有点的距离 $d_i$ 变化的情况无非就是下面两种：

- 属于当前点子树的点，$d_i\leftarrow d_i-1$

- 不属于当前点子树的点，$d_i\leftarrow d_i+1$

于是问题就转化为了区间加，区间数 $k$ 的个数点分块裸题裸。

然后只是简单规避了一下会产生大常数点写法，把块长调小了一点就过了。

```cpp
#include<bits/stdc++.h>
#define blk(x) (x-1)/T+1
using namespace std;
const int maxn=100004,T=220;
int n,m,u,v,x,k,t,cnt,res[maxn],d[maxn],sz[maxn],dfn[maxn];
int tag[maxn],blkl[maxn],blkr[maxn],blkcnt[maxn][550];
vector< int > g[maxn];
struct item{ int id,val;};
vector< item > q[maxn];

inline void read(int &x){
	char c=getchar();x=0;
	for(;c<'0'||c>'9';c=getchar());
	for(;c>='0'&&c<='9';c=getchar()) x=x*10+(c^48);
}

void write(int x){
	if(x>9)
		write(x/10);
	putchar(x%10+48);
}

void build(){
	for(int i=1;i<=n;i++){
		int b=blk(i);
		blkcnt[d[i]][b]++;
		if((i-1)%T==0)
			blkl[b]=i;
		blkr[b]=i;
	}
}

void add(int l,int r,int v){
	int bl=blk(l),br=blk(r),lside=blkl[br],rside=blkr[bl];
	if(bl==br){
		for(int i=l;i<=r;i++)
			blkcnt[d[i]][bl]--;
		for(int i=l;i<=r;i++){
			d[i]+=v;
			blkcnt[d[i]][bl]++;
		}
		return ;
	}
	for(int i=l;i<=rside;i++)
		blkcnt[d[i]][bl]--;
	for(int i=l;i<=rside;i++){
		d[i]+=v;
		blkcnt[d[i]][bl]++;
	}
	for(int i=lside;i<=r;i++)
		blkcnt[d[i]][br]--;
	for(int i=lside;i<=r;i++){
		d[i]+=v;
		blkcnt[d[i]][br]++;
	}
	for(int i=bl+1;i<br;i++)
		tag[i]+=v;
}

int query(int l,int r,int k){
	int br=blk(r),lside=blkl[br],ret=0;
	for(int i=1;i<br;i++)
		if(k-tag[i]>=0)
			ret+=blkcnt[k-tag[i]][i];
	for(int i=lside;i<=r;i++)
		ret+=(d[i]==k?1:0); 
	return ret;
}

void dfs1(int ver,int fa,int dep){
	sz[ver]=1;
	dfn[ver]=++cnt;
	d[cnt]=dep;
	for(int i:g[ver]){
		if(i==fa)
			continue;
		dfs1(i,ver,dep+1);
		sz[ver]+=sz[i];
	}
}

void dfs2(int ver,int fa){
	for(item i:q[ver])
		res[i.id]=query(1,n,i.val);
//	debug();
	for(int i:g[ver]){
		if(i==fa)
			continue;
		add(dfn[i],dfn[i]+sz[i]-1,-1);
		add(1,dfn[i]-1,1);
		add(dfn[i]+sz[i],n,1);
		dfs2(i,ver);
		add(dfn[i],dfn[i]+sz[i]-1,1);
		add(1,dfn[i]-1,-1);
		add(dfn[i]+sz[i],n,-1);
	}
}

void clear(){
	cnt=0;
	memset(res,0,sizeof(res));
	memset(sz,0,sizeof(sz));
	memset(tag,0,sizeof(tag));
	memset(dfn,0,sizeof(dfn));
	for(int i=1;i<=n;i++){
		g[i].clear();
		q[i].clear();
	}
	for(int i=1;i<=n;i++){
		int b=blk(i);
		blkcnt[d[i]+tag[b]][b]=0;
	}
}



int main(){
//	freopen("dat.txt","r",stdin);
//	freopen("my_answer.txt","w",stdout);
	read(t);
	while(t--){
		read(n),read(m);
		for(int i=1;i<n;i++){
			read(u),read(v);
			g[u].push_back(v);
			g[v].push_back(u);
		}
		for(int i=1;i<=m;i++){
			read(x),read(k);
			q[x].push_back((item){i,k});
		}
		dfs1(1,0,0);
		build();
		dfs2(1,0);
		for(int i=1;i<=m;i++){
			write(res[i]);
			puts("");
		}
		clear();
	}
	return 0;
}
```
后话：本来这篇题解的标题行有一个一级标题写的“大家好，我非常喜欢...”的，然后因为这个没过审，致敬经典失败。
