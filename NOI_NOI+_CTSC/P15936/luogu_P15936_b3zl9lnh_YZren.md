# [A Hard Problem](https://www.luogu.com.cn/problem/P15936)

## 简要题意

- 给你一个序列，有些地方为 $-1$ 有些知道准确值，让你在满足约束的情况下补全这个序列，使 $\sum_{\{u,v\} \in E} \operatorname{popcount}(V_u \oplus V_v)$ 的值最小。

- 约束就是要求一个数的某二进制位与一个数的某二进制位相同或不同（可以是同一个数）。

## 思路

- 对于二进制位的操作，可以考虑拆位分别统计贡献，对于每个数的每一位可以选一或零，所以可以分成两部分（一部分是一，一部分是零），显然对于异或操作，在同一部分的数是不会产生贡献的，通过给的边将其两端的数按位建一条边，考虑最小割就可以了。

- 再考虑约束，注意到约束的个数不多，所以可以枚举每个约束的状态（对于节点值不同的要求需要枚举哪个选一），对每个状态单独建图。

- 限制两个位相同，只需要在它们之间建一条流量为正无穷的边，它们就一定在同一个部分；两个位不同就只需要枚举它和哪边建一条流量为正无穷的边即可。

- 每个数的建边方式也比较简单，如果这个数是负一，它在图上就相当于一个中间点的地位，不需要管，否则枚举它的每一位，如果这位为一就和汇点建流量为一的边，否则就和源点建流量为一的边。

::::info[Code]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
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
const int maxn=16e3+10;
int Uto,Vto,dis[maxn],S,T,cur[maxn],n,m,Q,val[maxn],u,v,V[maxn];
struct edge{
	int to,val,id;
};
std::vector<edge> vec[maxn],all[maxn];
std::vector<int> Graph[maxn];
std::queue<int> q;
inline void add(int x,int y,int w){Uto=vec[x].size(),Vto=vec[y].size(),vec[x].push_back({y,w,Vto}),vec[y].push_back({x,0,Uto});}
inline bool bfs(){
	f(i,S,T) dis[i]=-1,cur[i]=0;
	q.push(S); dis[S]=0;
	while(!q.empty()){
		int p=q.front(); q.pop();
		for(auto y:vec[p]) if(dis[y.to]==-1&&y.val) dis[y.to]=dis[p]+1,q.push(y.to);
	}
	return dis[T]!=-1;
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	int delta=inc;
	f(i,cur[x],(int)vec[x].size()-1){
		cur[x]=i;
		if(dis[vec[x][i].to]==dis[x]+1&&vec[x][i].val){
			int d=dfs(vec[x][i].to,min(vec[x][i].val,delta));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			if(!d) dis[vec[x][i].to]=-1;
			delta-=d; if(!delta) break;
		}
	}
	return inc-delta;
}
inline int dinic(){
	int res=0;
	while(bfs()) res+=dfs(S,0x7f7f7f7f7f7f);
	return res;
}
struct node{
	int t,u,i,v,j;
	inline void modify(){
		read(t,u,i,v,j); u++; v++;
	}
} need[maxn];
inline void work(){
	read(n,m); S=0; T=16*n+1; int ans=0x7f7f7f7f7f;
	f(i,1,m){
		read(u,v); u++; v++;
		f(j,0,15) add(j*n+u,j*n+v,1),add(j*n+v,j*n+u,1);
	}
	f(i,1,n){
		read(V[i]); if(V[i]==-1) continue;
		f(j,0,15){
			if((V[i]>>j)&1) add(j*n+i,T,0x7f7f7f7f7f7f);
			else add(S,j*n+i,0x7f7f7f7f7f7f);
		}
	}
	f(i,S,T) all[i]=vec[i];
	read(Q); f(i,0,Q-1) need[i].modify();
	f(s,0,(1<<Q)-1){
		f(i,S,T) vec[i]=all[i];
		f(i,0,Q-1){
			if(need[i].t==1){
				if((s>>i)&1) add(S,need[i].i*n+need[i].u,0x7f7f7f7f7f7f),add(need[i].j*n+need[i].v,T,0x7f7f7f7f7f7f);
				else add(S,need[i].j*n+need[i].v,0x7f7f7f7f7f7f),add(need[i].i*n+need[i].u,T,0x7f7f7f7f7f7f);
			}
			else add(need[i].i*n+need[i].u,need[i].j*n+need[i].v,0x7f7f7f7f7f7f),add(need[i].j*n+need[i].v,need[i].i*n+need[i].u,0x7f7f7f7f7f7f);
		}
		ans=min(ans,dinic());
	}
	write(ans==0x7f7f7f7f7f?-1:ans);
}
signed main(){work();flush();return !!!!!("YZren");}
```
::::
