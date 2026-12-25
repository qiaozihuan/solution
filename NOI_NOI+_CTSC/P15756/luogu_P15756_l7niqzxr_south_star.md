考虑求 $M$：给座位黑白染色，相邻座位连边，得到一个二分图，则转化为求二分图最大独立集。根据经典结论，最大独立集大小等于总顶点数减去最大匹配数。于是我们网络流建模，跑一组最大匹配。

考虑求一个这个结论的构造解：选择所有没有匹配的点。而已经匹配的点，两者选一个。那么我们可以知道，所有没有匹配的点答案都是 $1$。

有匹配的，钦定一定选好像不太好做。我们不妨钦定它匹配的点一定不选，重新找增广路，这个东西从终点 bfs 一遍就好了。删掉不选的点后最大独立集大小依然需要是 $M$，所以若可以选，则无增广路。

实现是简单的，注意 isap 跑二分图时间复杂度是错的，要用 dinic，时间复杂度 $O(HW\sqrt{HW})$。

qoj 上 hos 好像有更优解法，我没看懂，这里提一嘴，感兴趣的可以再去看看。

### code

```cpp
#include<bits/stdc++.h>
#define IL inline
#define LOCAL
namespace prework{
    const int SZ=(1<<20);
    char ibf[SZ],*p1,*p2;
	#define pii pair<int,int>
    #define fr(i,l,r) for(int i=l;i<=r;i++)
    #define gr(i,r,l) for(int i=r;i>=l;i--)
    #ifdef ONLINE_JUDGE
    #define FIO(iname,oname) void(0)
    #else
    #define FIO(iname,oname)\
    if(iname!="stdin") freopen(iname ".in", "r", stdin);\
    if(oname!="stdout") freopen(oname ".out", "w", stdout)
    #endif
    #ifndef LOCAL
    inline char gc(){return p1==p2&&(p2=(p1=ibf)+fread(ibf,1,SZ,stdin),p1==p2)?EOF:*p1++;}
    #elif __linux__
    #define gc getchar_unlocked
    #else
    #define gc _getchar_nolock
    #endif
    inline int read(){
        int x=0;char ch=gc();bool fg=0;
        while(!isdigit(ch)) fg|=(ch=='-'),ch=gc();
        while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch-'0'),ch=gc();
        return (fg?(~(x-1)):x);
    }
}
using namespace std;
using namespace prework;
const int N=2e5+20,M=1e6+10,inf=1e9,W=410;
int e[M],to[M],hom[N],v[M];
int dep[N],n,m,s,t,mxl;
inline void bid(int x,int y,int z){e[++e[0]]=y,to[e[0]]=hom[x],v[e[0]]=z,hom[x]=e[0];}
inline void add(int x,int y,int z){bid(x,y,z);bid(y,x,0);}
inline bool bfs(){
	fr(i,1,t) dep[i]=-1;
	queue<int>q;
	q.push(s),dep[s]=0;
	while(q.size()){
		int u=q.front();q.pop();
		for(int i=hom[u];i;i=to[i]) if(v[i]){
			if(dep[e[i]]!=-1) continue;
			dep[e[i]]=dep[u]+1,q.push(e[i]);
		}
	}
	return dep[t]!=-1;
}
IL int dfs(int x,int lt){
	if(x==t) return lt;
	int k=lt,p;
	for(int i=hom[x];i;i=to[i]){
		if(dep[e[i]]!=dep[x]+1||(!v[i])) continue;
		p=dfs(e[i],min(k,v[i]));
		v[i]-=p,v[i^1]+=p,k-=p;
		if(!k) return lt;
	}
	return lt-k;
}
inline void dinic(){while(bfs()) mxl+=dfs(s,inf);}
char mp[W][W];
int flg[N][2],vis[N][2],as[W][W];
int dx[4]={0,0,-1,1},dy[4]={1,-1,0,0};
IL int num(int x,int y){return (x-1)*m+y;}
IL void wrk(){
	flg[t][0]=1,flg[t][1]=0;
	flg[s][0]=0,flg[s][1]=1;
	queue<pii>q;q.push({t,0}),q.push({s,1});
	while(q.size()){
		auto [x,y]=q.front(); q.pop();
		for(int i=hom[x];i;i=to[i]) if(v[i]==y&&!flg[e[i]][y])
			flg[e[i]][y]=1,q.push({e[i],y});
	}
}
signed main(){
	e[0]=1,n=read(),m=read(),s=n*m+1,t=n*m+2;
	fr(i,1,n) scanf("%s",mp[i]+1);
	fr(i,1,n) fr(j,1,m) if(mp[i][j]=='.'){
		if((i+j)&1){add(num(i,j),t,1);continue;}
		add(s,num(i,j),1);
		fr(o,0,3){
			int x=i+dx[o],y=j+dy[o];
			if(mp[x][y]=='.') add(num(i,j),num(x,y),1);
		}
	}
	dinic(),wrk();
	fr(i,1,n) fr(j,1,m) if(mp[i][j]=='.'){
		int tp=(i+j)&1,id=num(i,j),ck=0;
		for(int x=hom[id];x;x=to[x]) if(e[x]<s)
			ck|=v[x]!=tp;
		if(!ck) as[i][j]=1;
		else as[i][j]=!flg[id][tp];
	}
	fr(i,1,n){
		fr(j,1,m) printf("%d",as[i][j]);
		puts("");
	}
    return 0;
}
```
