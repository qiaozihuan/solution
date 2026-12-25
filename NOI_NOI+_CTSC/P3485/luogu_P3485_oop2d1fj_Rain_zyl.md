## 题目大意

给定一个边带权的有向图，边权为字母，多次询问 $s$ 到 $t$ 的最短回文路径长度，并要求给出方案。

## 题目分析

考虑一个超级显然的暴力，设 $dp_{i,j}$ 表示 $s=i$，$t=j$ 的答案。

转移只需要对于每种颜色枚举 $i$ 的入边和 $j$ 的出边，使用 bfs 转移即可，复杂度 $O(n^4V)$，$V=26$。

我们充分发扬暴力精神，使用 bitset 维护还未加入的状态，复杂度 $O(\frac{n^4V}{w})$，**常数极小**，通过此题。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define Root 1,1,n
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N=4e2+5,M=1e5+5,inf=(1LL<<31)-1;
int n,m,type,h[N],to[M],nxt[M],cnt,w[M];
struct edg{
	int y,w;
};
vector<edg>p[N];
bitset<401>v[401][27],V[401][27],d[401],f,g;
inline void add_(int a,int b,int c){
	if(v[a][c][b])return;
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt,w[cnt]=c;
	p[b].pb({a,c}),v[a][c][b]=V[b][c][a]=1;
}
inline int id(int x,int y){
	return (x-1)*n+y;
}
int dist1[N*N],pr1[N*N],col1[N*N];
inline void bfs1(){
	repn(i)repn(j)d[i][j]=1;
	rep(i,1,n*n)dist1[i]=inf;
	queue<Pi>q;
	repn(x)q.push({x,x}),dist1[id(x,x)]=0,d[x][x]=0;
	while(!q.empty()){
		int x=q.front().first,y=q.front().second;
		q.pop();
		rep(col,1,26){
			int nx=V[x][col]._Find_first();
			while(nx<=n){
				f=d[nx]&v[y][col];
				int ny=f._Find_first();
				while(ny<=n){
					d[nx][ny]=0;
					dist1[id(nx,ny)]=dist1[id(x,y)]+2,pr1[id(nx,ny)]=id(x,y),col1[id(nx,ny)]=col;
					q.push({nx,ny});
					ny=f._Find_next(ny);
				}
				nx=V[x][col]._Find_next(nx);
			}
		}
	}
}
int dist2[N*N],pr2[N*N],col2[N*N];
inline void bfs2(){
	repn(i)repn(j)d[i][j]=1;
	rep(i,1,n*n)dist2[i]=inf;
	queue<Pi>q;
	repn(x)e(x)q.push({x,y}),dist2[id(x,y)]=1,d[x][y]=0;
	while(!q.empty()){
		int x=q.front().first,y=q.front().second;
		q.pop();
		rep(col,1,26){
			int nx=V[x][col]._Find_first();
			while(nx<=n){
				f=d[nx]&v[y][col];
				int ny=f._Find_first();
				while(ny<=n){
					d[nx][ny]=0;
					dist2[id(nx,ny)]=dist2[id(x,y)]+2,pr2[id(nx,ny)]=id(x,y),col2[id(nx,ny)]=col;
					q.push({nx,ny});
					ny=f._Find_next(ny);
				}
				nx=V[x][col]._Find_next(nx);
			}
		}
	}
}
int st[N*N],tp,a[N];
inline void Main(){
	n=read(),m=read();
	while(m--){
		int x=read(),y=read();char c;cin>>c;
		add_(x,y,c-'a'+1);
	}
	bfs1(),bfs2();
	int q=read();
	rep(i,1,q)a[i]=read();
	rep(i,1,q-1){
		int s=a[i],t=a[i+1];
		int len=min(dist1[id(s,t)],dist2[id(s,t)]);
		if(len==inf)puts("-1");
		else {
			cout <<len<<' ';
				int T=len/2;tp=0;
				if(len==dist1[id(s,t)]){
					while(T--){
						st[++tp]=col1[id(s,t)];
						int nx=pr1[id(s,t)];
						s=(nx-1)/n+1,t=(nx-1)%n+1;
					}
					rep(i,1,tp)putchar('a'+st[i]-1);
					per(i,tp,1)putchar('a'+st[i]-1);
				}else {
					while(T--){
						st[++tp]=col2[id(s,t)];
						int nx=pr2[id(s,t)];
						s=(nx-1)/n+1,t=(nx-1)%n+1;
					}
					rep(i,1,tp)putchar('a'+st[i]-1);
					rep(c,1,26)if(v[s][c][t]){
						putchar('a'+c-1);
						break;
					}
					per(i,tp,1)putchar('a'+st[i]-1);
				}
			puts("");
		}
	}
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}	
```
