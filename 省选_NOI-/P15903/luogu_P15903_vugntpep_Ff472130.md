#### solution

暴力费用流会超时。

对于 $a_{i,j}=0$ 的位置，需要从一个地方移一个石头过来，若移过来的原位置与空位同行或同列，那么需要花费 $1$ 的代价，否则需要花费 $2$ 的代价。

令空位个数为 $k$，花费 $1$ 的代价的位置数量为 $x$，那么答案为 $2k-x$，我们肯定想要花费 $1$ 的代价的空位尽可能多，那么我们可以将 $a_{i,j}$ 大于 $1$ 的位置与同行或同列的空位进行匹配，需要匹配的数量尽可能多。

对于 $a_{i,j}>1$ 的位置，源点向其连容量为 $a_{i,j}-1$ 的边，这个位置向同行或同列的空位连容量为极大值的边，对于每个空位向汇点连容量为 $1$ 的边，跑最大流即可。

答案即为空位个数的 $2$ 倍减去最大流。

:::info[code]
```cpp
#include<cstdio>
#include<algorithm>
#include<queue>
using namespace std;
#define ll long long
#define qwq Ff472130
#define f(i,l,r) for (int i=l;i<=r;i++)
#define F(i,l,r) for (int i=l;i>=r;i--)
const int N=4e5+10;
const int M=1e7+10;
const int inf=1e9+10;

inline void read(int &x) {
	x=0;
	char ch=getchar();
	while (ch<48) ch=getchar(); 
	while (ch>=48) x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
}

int s,t,cnt;
int head[N],tot=1;
struct Edge{int next,to,w;}e[M];

inline void add(int u,int v,int w) {
	e[++tot]={head[u],v,w};
	head[u]=tot;
	e[++tot]={head[v],u,0};
	head[v]=tot;
}

int del[N],dis[N];
inline bool spfa() {
	queue<int> q;
	f(i,1,cnt) dis[i]=inf;
	dis[s]=0;del[s]=head[s];
	q.push(s);
	while (!q.empty()) {
		int now=q.front();
		q.pop();
		for (int i=head[now];i;i=e[i].next) {
			int v=e[i].to,w=e[i].w;
			if (dis[v]!=inf||!w) continue;
			dis[v]=dis[now]+1;
			del[v]=head[v];
			if (v==t) return 1;
			q.push(v);
		}
	}
	return 0;
}

inline int dfs(int now,int sum) {
	if (now==t) return sum;
	int res=0;
	for (int i=del[now];i&&sum;i=e[i].next) {
		del[now]=i;
		int v=e[i].to,w=e[i].w;
		if (dis[v]!=dis[now]+1||!w) continue;
		int k=dfs(v,min((int)sum,w));
		if (!k) dis[v]=inf;
		sum-=k;res+=k;
		e[i].w-=k;e[i^1].w+=k;
	}
	return res;
}

const int V=500+10;
int n;
int id[V][V],ix[V],iy[V];

int main() {
	read(n);
	f(i,1,n) f(j,1,n) id[i][j]=++cnt;
	f(i,1,n) ix[i]=++cnt,iy[i]=++cnt;
	s=++cnt;t=++cnt;
	int ans=0;
	f(i,1,n) f(j,1,n) {
		int v;read(v);
		if (v>1) add(s,id[i][j],v-1),add(id[i][j],ix[i],inf),add(id[i][j],iy[j],inf);
		if (!v) ans++,add(ix[i],id[i][j],inf),add(iy[j],id[i][j],inf),add(id[i][j],t,1);
	}
	ans*=2;
	while (spfa()) ans-=dfs(s,inf);
	printf("%d\n",ans);
	return 0;
}
```
:::
