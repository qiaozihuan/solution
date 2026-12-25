首先观察到，如果所有边都是 $1$，那么我们需要从 $s$ 开始走一条欧拉路径（不可能经过三次及以上来反向）。那么我们先把所有 $1$ 边加入，这时如果我们走到了一个不是起点所在的连通块，我们还需要原路走回来来把不需要取反的边走对。所以有解的必要条件之一是此时 $s$ 所在连通块存在 $s$ 为起点的欧拉路径或回路，其他连通块存在欧拉回路。

此时连通块长啥样不重要了，把它们缩起来。剩下的问题是我们要选一些 $0$ 边，使得从 $s$ 开始可以遍历所有有 $1$ 边的连通块（下面称为关键点）。首先这些边应该组成一棵以 $s$ 为根的外向树，不然可以删掉非树边。设选了 $x$ 条 $0$ 边，$1$ 边有 $y$ 条，那么答案应该是 $2x+y$（这些 $0$ 边至少走两次，按照 dfs 序走可以得到下界；$1$ 边只要走一次）。所以只要选的边数尽可能少即可。

发现没有重边，那么每个有 $1$ 边的连通块至少得有三个边，所以关键点只有 $k\le 10$ 个。设 $f_{x,S}$ 表示以 $x$ 为根，已经包含了 $S$ 内的关键点的最小边数。转移有两种：

1. 再给 $x$ 拼一个子树。枚举一个边 $(x,y)$ 已经 $y$ 子树内关键点集合 $T$（应该有 $T\neq\varnothing,T\subsetneq S$，因为空的子树没意义），有 $f_{x,S}\leftarrow f_{x,S-T}+f_{y,T}+1$。
2. 把根向上换成 $y$。枚举一个边 $(y,x)$，有 $f_{y,S}\leftarrow f_{x,S}+1$。

第一个转移只要按照 $S$ 从小到大做即可，枚举子集转移；第二个转移对于相同的 $S$ 来说是最短路，跑 dijkstra 即可。时间 $O(3^kn+2^km\log{m})$。
```cpp
#include<iostream>
#include<queue>
#include<map>
#include<queue>
#define ll long long
#define PII pair<long long,int>
#define fi first
#define se second
#define mp make_pair
using namespace std;
const int N=1.5e3+5,M=5e3+5,INF=1e9;
int n,m,s,tot=1;
int deg[N],fa[N],Size[N],head[N],ver[M*2],Next[M*2],id[N],f[1<<10][N],ve[N],p[N],np[N];
bool v[N];

inline int read(){
	int x=0,f=1;
	char c=getchar();
	while(c<48||c>57){
		if(c=='-') f=-1;
		c=getchar();
	}
	while(c>=48&&c<=57){
		x=(x<<3)+(x<<1)+c-48;
		c=getchar();
	}
	return f==-1?-x:x;
}

struct rec{
	int x,y,z;
	rec(){}
	rec(const int &_x,const int &_y,const int &_z):x(_x),y(_y),z(_z){}
}e[M];

void add_edge(int x,int y){
	ver[++tot]=y,Next[tot]=head[x],head[x]=tot; 
}

int get(int x){ return fa[x]==x?x:fa[x]=get(fa[x]);}

void merge(int x,int y){
	x=get(x),y=get(y);
	if(x==y) return;
	if(Size[x]>Size[y]) swap(x,y);
	Size[fa[x]=y]+=Size[x];
}

priority_queue<PII> q;

void solve(){
	n=read(),m=read(),s=read();
	for(int i=1;i<=n;i++) Size[fa[i]=i]=1;
	for(int i=1;i<=m;i++){
		int x=read(),y=read(),z=read();
		e[i]=rec(x,y,z);
		if(z) deg[x]--,deg[y]++;
	}
	if(deg[s]==0){
		for(int i=1;i<=n;i++){
			if(deg[i]){
				puts("-1");
				return;
			}
		}
	}
	else if(deg[s]==-1){
		int t=0;
		for(int i=1;i<=n;i++){
			if(i==s) continue;
			if(deg[i]==1){
				if(t){
					puts("-1");
					return;
				}
				t=i;
			}
			else if(deg[i]){
				puts("-1");
				return;
			}
		}
	}
	else{
		puts("-1");
		return;
	}
	for(int i=1;i<=m;i++){
		if(e[i].z) merge(e[i].x,e[i].y);
	}
	for(int i=1;i<=m;i++){
		if(!e[i].z){
			add_edge(get(e[i].x),get(e[i].y));
			add_edge(get(e[i].y),get(e[i].x));
		}
	}
	int cnt=0,idx=0;
	for(int i=1;i<=n;i++){
		if(fa[i]==i){
			np[ve[cnt]=i]=cnt,p[cnt]=-1;
			if(Size[i]>1) id[idx]=i,p[cnt]=idx,idx++;
			cnt++;
		}
	}
	for(int i=0;i<1<<idx;i++){
		for(int j=0;j<cnt;j++) f[i][j]=INF;
	}
	for(int i=0;i<cnt;i++){
		if(p[i]==-1) f[0][i]=0;
		else f[1<<p[i]][i]=0; 
	}
	for(int i=0;i<1<<idx;i++){
		while(q.size()) q.pop();
		for(int j=0;j<cnt;j++){
			for(int k=i;k;k=(k-1)&i){
				for(int l=head[ve[j]];l;l=Next[l]){
					int y=np[ver[l]];
					if(!(l&1)) f[i][j]=min(f[i][j],f[k][j]+f[i^k][y]+2);
				}
			}
			q.push(mp(-f[i][j],j)),v[j]=0;
		}
		while(q.size()){
			int x=q.top().se;
			q.pop();
			if(v[x]) continue;
			v[x]=1;
			for(int j=head[ve[x]];j;j=Next[j]){
				int y=np[ver[j]];
				if((j&1)&&f[i][y]>f[i][x]+2){
					f[i][y]=f[i][x]+2;
					q.push(mp(-f[i][y],y));
				}
			}
		}
	}
	int ans=f[(1<<idx)-1][np[get(s)]];
	for(int i=1;i<=m;i++){
		if(e[i].z) ans++;
	}
	printf("%d",ans>=INF?-1:ans); 
}

int main(){
	int o,T=1;
	while(T--) solve();
	return 0;
}
```
