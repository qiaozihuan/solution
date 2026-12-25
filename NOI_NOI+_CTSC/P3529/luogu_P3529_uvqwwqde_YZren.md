# [PRO-Programming Contest](https://www.luogu.com.cn/problem/P3529)

## 思路

- 这个题可以用最大流，但是看了标签，所以我用了费用流。

- 首先基础的暴力建图应该没什么问题，一个人可以拆成多个时间段（就是做完该题的结束时间），显然为了最优肯定是从头就开始，连续的时间，这些时间段向该题可以做的题目连费用为时间，流量为一的边就可以了，这很好想到，直接跑最小费用最大流，尽力优化应该是可以拿到九十一分的。

::::info[Code]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
namespace quick{
#define tp template<typename Type>
	namespace in{
		inline char getc(){
			static char buf[1<<23],*p1=buf,*p2=buf;
			return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;
		}
		inline int read(char *s){
			*s=getc();
			while(isspace(*s)){*s=getc();if(*s==EOF) return 0;}
			while(!isspace(*s)&&*s!=EOF){s++;*s=getc();}
			*s='\0'; return 1;
		}
		tp inline int read(Type &x){
			x=0;bool k=false;char c=getc();
			while(!isdigit(c)){k|=(c=='-');c=getc();if(c==EOF) return 0;}
			while(isdigit(c)){x=(x<<1)+(x<<3)+(c^48);c=getc();}
			x*=(k?-1:1); return 1;
		}
		template <typename Type,typename... Args>
		inline int read(Type &t,Args &...args){
			int res=0;
			res+=read(t);res+=read(args...);
			return res;
		}
	}
	using in::read;
	namespace out{
		char buf[1<<23];int p1=-1;const int p2=(1<<23)-1;
		inline void flush() {
			fwrite(buf,1,p1+1,stdout);
			p1=-1;
		}
		inline void putc(const char &c){
			if(p1==p2) flush();
			buf[++p1]=c;
		}
		inline void write(char *s){
			while(*s!='\0') putc(*s),s++;
		}
		tp inline void write(Type x){
			static char buf[30];int p=-1;
			if(x<0) {putc('-');x=-x;}
			if(x==0) putc('0');
			else for(;x;x/=10) buf[++p]=x%10+48;
			for(;p!=-1;p--) putc(buf[p]);
		}
		inline void write(char c) {putc(c);}
		template <typename Type,typename... Args>
		inline void write(Type t,Args ...args){
			write(t);write(args...);
		}
	}
	using out::write;
	using out::flush;
	tp inline Type max(const Type a,const Type b){
		if(a<b) return b;
		return a;
	}
	tp inline Type min(const Type a,const Type b){
		if(a<b) return a;
		return b;
	}
	tp inline Type abs(const Type a){
		return a>=0?a:-a;
	}
#undef tp
}
using namespace quick;
const int maxn=1e5+10;
int n,m,r,t,k,cur[maxn],S,T,dis[maxn],Uto,Vto,u,v,pos[maxn];
std::vector<int> num[510];
std::bitset<maxn> vis;
struct node{
	int to,val,cost,id;
};
std::vector<node> vec[maxn];
inline void add(int u,int v,int val,int w){Uto=vec[u].size(),Vto=vec[v].size(),vec[u].push_back({v,val,w,Vto}),vec[v].push_back({u,0,-w,Uto});}
std::queue<int> q;
inline bool Spfa(){
	f(i,S,T) dis[i]=INT_MAX,cur[i]=0;
	dis[S]=0; q.push(S); vis[S]=1;
	while(!q.empty()){
		int p=q.front(); q.pop(); vis[p]=0;
		for(auto y:vec[p]) if(y.val&&dis[y.to]>dis[p]+y.cost){
			dis[y.to]=dis[p]+y.cost;
			if(!vis[y.to]) q.push(y.to),vis[y.to]=1;
		}
	}
	return dis[T]!=INT_MAX;
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	vis[x]=1; int delta=inc;
	f(i,cur[x],(int)vec[x].size()-1){
		cur[x]=i;
		if(!vis[vec[x][i].to]&&vec[x][i].val&&dis[vec[x][i].to]==dis[x]+vec[x][i].cost){
			int d=dfs(vec[x][i].to,min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!delta) break;
		}
	} vis[x]=0;
	return inc-delta;
}
inline void work(){
	read(n,m,r,t,k); int tot=n+m;
	f(i,1,n) add(S,i,t/r,0);
	f(i,1,k) read(u,v),num[u].push_back(v);
	f(i,1,n){
		int siz=num[i].size();
		f(j,1,siz) if(j*r<=t){
			++tot; add(i,tot,1,0); pos[tot]=j;
			for(auto y:num[i]) add(tot,y+n,1,j*r);
		}
	}
	T=tot+1;
	f(i,1,m) add(i+n,T,1,0);
	int Maxflow=0,Mincost=0,tmp;
	while(Spfa()) tmp=dfs(S,INT_MAX),Maxflow+=tmp,Mincost+=tmp*dis[T];
	write(Maxflow,' ',Mincost,'\n');
	f(i,1,n) for(auto x:vec[i]) if(!x.val&&x.to>=n+m) for(auto y:vec[x.to]) if(!y.val&&y.to>=n&&y.to<=n+m) write(i,' ',y.to-n,' ',r*(pos[x.to]-1),'\n');
}
signed main(){work();flush();return !!!!!("YZren");}
```
::::

- 考虑优化，毕竟基础建图的空间开销太大了，如果做过[美食节](https://www.luogu.com.cn/problem/P2050)就可以注意到，不需要将每个人的每个时间段都建出来，毕竟如果一个人在当前时间段都没有做出题，那么他下一个时间段也不会做题，那么就可以边跑费用流边建图，即跑完一次 dfs 后就看每个点的最后一个时间段流量是否为一，如果不为一才为这个点建新的时间段。

::::info[Code]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
namespace quick{
#define tp template<typename Type>
	namespace in{
		inline char getc(){
			static char buf[1<<23],*p1=buf,*p2=buf;
			return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;
		}
		inline int read(char *s){
			*s=getc();
			while(isspace(*s)){*s=getc();if(*s==EOF) return 0;}
			while(!isspace(*s)&&*s!=EOF){s++;*s=getc();}
			*s='\0'; return 1;
		}
		tp inline int read(Type &x){
			x=0;bool k=false;char c=getc();
			while(!isdigit(c)){k|=(c=='-');c=getc();if(c==EOF) return 0;}
			while(isdigit(c)){x=(x<<1)+(x<<3)+(c^48);c=getc();}
			x*=(k?-1:1); return 1;
		}
		template <typename Type,typename... Args>
		inline int read(Type &t,Args &...args){
			int res=0;
			res+=read(t);res+=read(args...);
			return res;
		}
	}
	using in::read;
	namespace out{
		char buf[1<<23];int p1=-1;const int p2=(1<<23)-1;
		inline void flush() {
			fwrite(buf,1,p1+1,stdout);
			p1=-1;
		}
		inline void putc(const char &c){
			if(p1==p2) flush();
			buf[++p1]=c;
		}
		inline void write(char *s){
			while(*s!='\0') putc(*s),s++;
		}
		tp inline void write(Type x){
			static char buf[30];int p=-1;
			if(x<0) {putc('-');x=-x;}
			if(x==0) putc('0');
			else for(;x;x/=10) buf[++p]=x%10+48;
			for(;p!=-1;p--) putc(buf[p]);
		}
		inline void write(char c) {putc(c);}
		template <typename Type,typename... Args>
		inline void write(Type t,Args ...args){
			write(t);write(args...);
		}
	}
	using out::write;
	using out::flush;
	tp inline Type max(const Type a,const Type b){
		if(a<b) return b;
		return a;
	}
	tp inline Type min(const Type a,const Type b){
		if(a<b) return a;
		return b;
	}
	tp inline Type abs(const Type a){
		return a>=0?a:-a;
	}
#undef tp
}
using namespace quick;
const int maxn=1e5+10;
int n,m,r,t,k,cur[maxn],S,T,dis[maxn],Uto,Vto,u,v,pos[maxn],tot,len[maxn];
std::vector<int> num[510];
std::bitset<maxn> vis;
struct node{
	int to,val,cost,id;
};
std::vector<node> vec[maxn];
inline void add(int u,int v,int val,int w){Uto=vec[u].size(),Vto=vec[v].size(),vec[u].push_back({v,val,w,Vto}),vec[v].push_back({u,0,-w,Uto});}
std::queue<int> q;
inline bool Spfa(){
	f(i,S,tot) dis[i]=INT_MAX,cur[i]=0;
	dis[S]=0; q.push(S); vis[S]=1;
	while(!q.empty()){
		int p=q.front(); q.pop(); vis[p]=0;
		for(auto y:vec[p]) if(y.val&&dis[y.to]>dis[p]+y.cost){
			dis[y.to]=dis[p]+y.cost;
			if(!vis[y.to]) q.push(y.to),vis[y.to]=1;
		}
	}
	return dis[T]!=INT_MAX;
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	vis[x]=1; int delta=inc;
	f(i,cur[x],(int)vec[x].size()-1){
		cur[x]=i;
		if(!vis[vec[x][i].to]&&vec[x][i].val&&dis[vec[x][i].to]==dis[x]+vec[x][i].cost){
			int d=dfs(vec[x][i].to,min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!delta) break;
		}
	} vis[x]=0;
	return inc-delta;
}
inline void work(){
	read(n,m,r,t,k); tot=n+m+1;
	f(i,1,n) add(S,i,t/r,0);
	f(i,1,k) read(u,v),num[u].push_back(v);
	f(i,1,n) f(j,1,1) if(j*r<=t){
		++tot; add(i,tot,1,0); pos[tot]=j;
		for(auto y:num[i]) add(tot,y+n,1,j*r);
		len[i]++;
	}
	T=n+m+1;
	f(i,1,m) add(i+n,T,1,0);
	int Maxflow=0,Mincost=0,tmp;
	while(Spfa()){
		tmp=dfs(S,INT_MAX),Maxflow+=tmp,Mincost+=tmp*dis[T];
		f(i,1,n) if(!vec[i][len[i]].val){
			len[i]++; tot++; add(i,tot,1,0); pos[tot]=len[i];
			for(auto y:num[i]) add(tot,y+n,1,len[i]*r);
		}//就是这样建图
	} 
	write(Maxflow,' ',Mincost,'\n');
	f(i,1,n) for(auto x:vec[i]) if(!x.val&&x.to>=n+m) for(auto y:vec[x.to]) if(!y.val&&y.to>=n&&y.to<=n+m) write(i,' ',y.to-n,' ',r*(pos[x.to]-1),'\n');
}
signed main(){work();flush();return !!!!!("YZren");}
```
::::

- 输出方案就比较板了，看这条边是否流量为空即可，注意一下这个点有可能本来就是空的，判断一下这个点的区间是否合理即可。就是先枚举每个人，看他哪些时间段的流量为空就是一个分配方式的结束时间，减去用时即可，再看这个时间段对应的题目哪个为空就是做哪个题。
