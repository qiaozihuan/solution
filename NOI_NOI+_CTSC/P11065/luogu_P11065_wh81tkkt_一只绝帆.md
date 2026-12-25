感觉是妙妙题，可能还是见的太少了。

耐心读完题，询问相当于问两个点什么时候联通，所以我们离线，按照 $h$ 从大到小激活一个点，每激活一个点都把它和它能支配的点的连通性合并，使用启发式合并即可维护。

现在的唯一问题是怎么找到“它能支配的点”，并且不会 TLE。

首先题目保证了相邻位置高度差不超过 $1$，这保证了一个点的支配区域真的是联通的，考虑 $\rm bfs$。

不妨把题目给的支配式子变形，记 $\max_{(u,v)\text{ is enable}}h_{u,v}+p_{u,v}-h_{x,y}-|u-x|-|v-y|$ 为 $(x,y)$ 这个点的有利值，由于题目保证了 $p_{u,v}\le 9$，所以每个点的有利值 $\le 9$。

你发现一个点有继续 $\rm bfs$ 下去的必要，当且仅当它的有利值被更新得更大，这意味着通过它搜继续下去有可能扩展更多的点。

所以只需要在有利值被更新的时候继续 $\rm bfs$ 即可，复杂度相当于 $\max p$ 次遍历全图。

复杂度 $\mathcal O(nm\max p+(nm+q)\log^2(nm))$。

```cpp
#include<bits/stdc++.h>
#define F(i,a,b) for(int i=a,i##E=b;i<=i##E;i++)
#define UF(i,a,b) for(int i=a,i##E=b;i>=i##E;i--)
#define sz(x) int(x.size())
using namespace std;typedef long long ll;
#define vec vector
template<typename T>
void operator+=(vec<T> &a,const T&b) {a.push_back(b);}
#define gc() getchar()
//#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
//char *p1,*p2,buf[1<<21];
int read() {
	int s=0,w=0;char ch=gc();
	while(ch<'0'||ch>'9') w|=(ch=='-'),ch=gc();
	while(ch>='0'&&ch<='9') s=(s<<3)+(s<<1)+(ch^48),ch=gc();
	return w?-s:s;
} const int N=305,Q=2e5+5,M=N*N+N;
int n,m,q,h[N][N],p[N][N],r[N][N],ans[Q],f[M];
set<pair<int,int>> s[M];
vec<tuple<int,int,int>> que[N][N];
vec<pair<int,int>> nei(int x,int y) {
	using P=pair<int,int>;
	vec<pair<int,int>> ans;
	for(auto[dx,dy]:{P{0,1},P{0,-1},P{1,0},P{-1,0}}) {
		if(x+dx>=1&&x+dx<=n&&y+dy>=1&&y+dy<=m) {
			ans+=make_pair(x+dx,y+dy);
		}
	} return ans;
}
int id(int x,int y) {
	return (x-1)*m+y;
}
int find(int x) {return f[x]^x?f[x]=find(f[x]):x;}
void init(int x,int y) {
	f[id(x,y)]=id(x,y);
	s[id(x,y)].insert({x,y});
} 
void mer(int x,int y,int H) {
	x=find(x);y=find(y);
	if(x==y) return;
	if(sz(s[x])>sz(s[y])) swap(x,y);
	f[x]=y;
	for(auto[i,j]:s[x]) {
		for(auto[u,v,id]:que[i][j]) {
			if(s[y].count({u,v})) {
				ans[id]=H;
			}
		}
	}
	for(auto a:s[x]) {
		s[y].insert(a);
	} s[x]={};
}
void bfs(int x,int y,int H) {//cerr<<"BFS::"<<x<<' '<<y<<' '<<H<<endl;
	queue<pair<int,int>> q;
	if(p[x][y]>r[x][y]) r[x][y]=p[x][y],q.push({x,y});
	while(!q.empty()) {
		auto[i,j]=q.front();q.pop();//cerr<<"new::"<<i<<' '<<j<<endl;
		for(auto[u,v]:nei(i,j)) {
			if(h[x][y]-h[u][v]+p[x][y]-abs(x-u)-abs(y-v)>r[u][v]) {
				r[u][v]=h[x][y]-h[u][v]+p[x][y]-abs(x-u)-abs(y-v);
				q.push({u,v});
			}
			if(h[x][y]-h[u][v]+p[x][y]-abs(x-u)-abs(y-v)>=0) /*cerr<<"BING:"<<x<<' '<<y<<' '<<u<<' '<<v<<' '<<H<<endl,*/mer(id(x,y),id(u,v),H);
		}
	}
}
int main() {
	n=read();m=read();q=read();
	int mi=1e9;
	memset(r,-1,sizeof r);
	F(i,1,n) F(j,1,m) h[i][j]=read(),mi=min(mi,h[i][j]),init(i,j);
	vec<vec<pair<int,int>>> V(n+m+2);
	F(i,1,n) F(j,1,m) p[i][j]=read();
	F(i,1,n) F(j,1,m) h[i][j]-=mi,V[h[i][j]]+=make_pair(i,j);
	F(i,1,q) {
		int a=read(),b=read(),c=read(),d=read();
		que[a][b]+=make_tuple(c,d,i);
		que[c][d]+=make_tuple(a,b,i);
		ans[i]=-1;
	}
	UF(H,n+m,0) for(auto[i,j]:V[H]) bfs(i,j,H+mi);
	F(i,1,q) printf("%d\n",ans[i]);
	return 0;
}
```
