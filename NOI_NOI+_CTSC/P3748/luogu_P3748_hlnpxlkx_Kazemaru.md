## P3748 [六省联考 2017] 摧毁“树状图”

### 大意

认真读题发现钦定的路径一定是最优答案，所以不用对 $x=0/1/2$ 分类讨论。

给定一棵树，选出两条边不交的路径（每条路径至少包含一个点），将这两条路径包含的点都删掉之后剩下连通块最多是多少。

### 思路

记 $d_x$ 表示点 $x$ 的度数，$a_x=d_x-2$。

先看看对于一条路径经过的点集 $S$，分成的连通块数为：

$$\sum_{x\in S}d_x - 2(|S|-1)=\sum_{x\in S}a_x+2$$

---

若选出的两条路径有公共点，其形态一定是从某个点出发延伸出去的 $0\sim 4$ 条链，同样可以推出连通块数为 $\sum a_x+2$，换根求权值前 $4$ 大的链即可。

若选出的两条路径无公共点，一定存在一条边分开它们，枚举这条边 $(u,v)$。

如果 $u$ 和 $v$ 都在选择的路径中，则连通块数为 $\sum a_x+2$，否则为 $\sum a_x +3$。

按照上面的推导，应该是 $\sum a_x+4$，但是它们分出的连通块会通过 $(u,v)$ 这条边相连，是一个连通块，所以是 $\sum a_x + 3$，当 $u$ 和 $v$ 都被选时，多算了 $\{u\}$ 和 $\{v\}$ 两个连通块，但它们被删了，所以是 $\sum a_x + 2$。

记 $f_{u,v,0/1}$ 表示在断掉 $(u,v)$ 这条边后 $u$ 所在连通块选出一条路径的 $\sum a_x$ 最大值，$0/1$ 表示是否经过 $u$，同样换根求。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define f(i,j,k) for(int i=j;i<=k;++i)
#define g(i,j,k) for(int i=j;i>=k;--i)
int n,m,s,l;
const int N=101010,inf=1e9+7;
vector<int>q[N];
int a[N],f[N][3],g[N][4],h[N][4];
inline void ud(int*a,int w){
	f(i,0,3)if(w>a[i]){
		g(j,3,i+1)a[j]=a[j-1];
		a[i]=w;break;
	}
}
void dhs(int x,int fa){
	int v0,v1,w;v0=v1=-inf;
	f(t,0,3)h[x][t]=0;
	for(int y:q[x])if(y!=fa){
		dhs(y,x);
		ud(h[x],h[y][0]+a[y]);
		w=max(f[y][0],f[y][1]);
		if(w>v0)v1=v0,v0=w;
		else if(w>v1)v1=w;
	}
	f[x][0]=v0;
	f[x][1]=h[x][0]+h[x][1]+a[x];
	f[x][2]=v1;
}
void dfs(int x,int fa,int up,int u0,int u1){
	int *p=g[x],z,u[2],v,v0,v1,w;u[0]=u0;u[1]=u1;
	f(t,0,3)p[t]=h[x][t];ud(p,up);
	s=max(s,p[0]+p[1]+p[2]+p[3]+a[x]+2);
	f(p,0,1)f(q,0,1)s=max(s,u[p]+f[x][q]+3-(p&&q));
	for(int y:q[x])if(y!=fa){
		z=p[0]==(v=h[y][0]+a[y]);w=max(f[y][0],f[y][1]);
		v0=max({f[x][w==f[x][0]?2:0],u0,u1});
		v1=(v==p[0]?p[1]+p[2]:v==p[1]?p[0]+p[2]:p[0]+p[1])+a[x];
		dfs(y,x,p[z]+a[x],v0,v1);
	}
}
inline void doing(){
	scanf("%lld",&n);
	f(i,1,m*2)scanf("%lld",&s);
	f(i,1,n)q[i].clear();
	f(i,2,n){
		scanf("%lld %lld",&s,&l);
		q[s].push_back(l);
		q[l].push_back(s); 
	}
	f(i,1,n)a[i]=((int)q[i].size())-2;
	s=l=0;
	if(n<2)return printf("0\n"),void();
	dhs(1,0);dfs(1,0,0,-inf,-inf);
	printf("%lld\n",s);
}
signed main(){
	int t;
	cin>>t>>m;
	while(t--)doing();
	return 0; 
} 
```
