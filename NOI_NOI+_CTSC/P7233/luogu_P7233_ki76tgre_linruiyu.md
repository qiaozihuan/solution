看到这一题发现每个点的取与不取对答案有影响，并且取了一些点后另一些点也必须得取，所以我们考虑最小割。

还是用能获得的最高的收益减去最小的代价，这里最小的代价，就是最小割的值，而最多的收益即为所有正收益的信号塔的总和。

接下来就考虑怎么建图来求解最小割，不妨设 $S$ 及其连通块记为要升级的塔，$T$ 为不升级的塔。

则把所有 $s_i>0$ 的点与源点相连，表示如果把这条边删除会亏损 $s_i$ 的得分，而把 $s_i<0$ 的边连向汇点，把收益取个相反数，即收益为 $-s_i$，连向汇点，表示如果选择了这个点则另外还要失去这么多的收益。

这样建图就完成了，这也是经典的最小割套路了。那就放上代码。
```cpp
#include<bits/stdc++.h>
#define int long long
#define pl p<<1
#define pr p<<1|1
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
using namespace std;
// #define faster 1
namespace lry{
	char buf[MAXSIZE],*p1=buf,*p2=buf;
	char pbuf[MAXSIZE],*pp=pbuf;
	inline int gc(){
		#if faster
			return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;
		#else
			return getchar();
		#endif
	}
	inline void pc(const char &c){
		#if faster
			if(pp-pbuf==MAXSIZE) fwrite(pbuf,1,MAXSIZE,stdout),pp=pbuf;*pp++=c;
		#else
			putchar(c);
		#endif
	}
	inline bool blank(const char x){return !(x^32)||!(x^10)||!(x^13)||!(x^9);}
	inline void read(double &rdx){double t=0;int x=0,s=0,f=1;char c;do c=gc();while(!isdigit(c)&&c!='-'&&c!='.');if (c=='-')f=-1,c=gc();while(isdigit(c)&&c!='.')x=(c^48)+(x<<1)+(x<<3),c=gc();if(c=='.')c=gc();else{rdx=x*f;return;}while(c>='0'&&c<='9')t=t*10+(c^48),s=-~s,c=gc();while(s--)t/=10;rdx=(x+t)*f;}
	inline void read(string &x){x="";char a=gc();for(;blank(a)&&(a^-1);a=gc());for(;!blank(a)&&(a^-1);a=gc())x+=a;}
	inline void read(int &x){int ret=0,f=0;char ch=gc();while(!isdigit(ch)){if(ch=='-')f=1;ch=gc();}while(isdigit(ch)){ret=(ret<<1)+(ret<<3)+(ch^48);ch=gc();}x=(f?-ret:ret);}
	template<typename t,typename ...T> inline void read(t &x,T&...y){read(x),read(y...);}
	inline void write(int x){if(x<0)pc('-'),x=-x;if(x>9)write(x/10);pc(x%10+48);}
	inline void write(const char *x){fputs(x,stdout);}
	inline void write(const string &x){fputs(x.c_str(),stdout);}
	inline void writeln(int x){write(x),pc('\n');}
	inline void writetr(int x){write(x),pc(' ');}
	template<typename t,typename ...T> inline void write(t x,T...y){write(x),write(y...);}
}
using namespace lry;
constexpr int N=50000+10,M=1000000+10,mod=1000000007,inf=0x3f3f3f3f3f3f3f3f;
int T,n,s,t,flow,dis[N];
int x[N],y[N],r[N],v[N];
int head[N],cur[N],to[M],nxt[M],val[M],tot=1;
inline void add(int x,int y,int w){
	to[++tot]=y;
	val[tot]=w;
	nxt[tot]=head[x];
	head[x]=tot;
}
inline bool bfs(){
	memset(dis,0x3f,sizeof dis);
	queue<int> q;
	q.push(s); dis[s]=0;
	while(!q.empty()){
		int x=q.front(); q.pop();
		for(int i=head[x];i;i=nxt[i]){
			int y=to[i];
			if(dis[y]==inf&&val[i]){
				dis[y]=dis[x]+1;
				q.push(y);
			}
		}
	}
	return dis[t]!=inf;
}
inline int dfs(int x,int mf){
	if(x==t) return mf;
	int sum=0;
	for(int i=cur[x];i;i=nxt[i]){
		cur[x]=i;
		int y=to[i];
		if(dis[y]==dis[x]+1&&val[i]){
			int f=dfs(y,min(val[i],mf));
			mf-=f; sum+=f;
			val[i]-=f;
			val[i^1]+=f;
			if(!mf) break;
		}
	}
	if(!sum) dis[x]=inf;
	return sum;
}
inline void dinic(){
	flow=0;
	while(bfs()){
		memcpy(cur,head,sizeof head);
		flow+=dfs(s,inf);
	}
}
signed main(){
	read(T);
	int id=0;
	while(T--){
		tot=1; id++;
		memset(head,0,sizeof head);
		read(n);
		for(int i=1;i<=n;i++) read(x[i],y[i],r[i],v[i]);
		s=0; t=2*n+1;
		int sum=0;
		for(int i=1;i<=n;i++){
			if(v[i]>0) add(s,i,v[i]),add(i,s,0),sum+=v[i];
			else add(i,t,-v[i]),add(t,i,0);
			for(int j=1;j<=n;j++){
				if((x[i]-x[j])*(x[i]-x[j])+(y[i]-y[j])*(y[i]-y[j])<=r[i]*r[i]){
					add(i,j,inf); add(j,i,0);
				}
			}
		}
		dinic();
		write("Case #",id,": ",sum-flow,"\n");
	}
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}
```
