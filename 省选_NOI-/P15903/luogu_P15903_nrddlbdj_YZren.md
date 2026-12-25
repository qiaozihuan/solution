# [[TOPC 2025] Move Stone](https://www.luogu.com.cn/problem/P15903)

## 前置芝士

只需要会费用流就可以了。

## 思路

- 暴力建边很简单吧，只需要源点向有值的点建费用为零流量为点权的边，每个点向汇点建一条流量为一费用为一的边，然后有值的点向没值的点建流量为一费用为移动代价的边即可，显然边数为 $n^4$ 的级别，是要爆空间的，考虑优化。

- 其实优化藏在题目中，考虑将每行和每列建点，有值的点向所在的行和列建流量为 $a_{i,j}-1$ 费用一的边，每行和每列对应的没值的点建流量为一费用为一的边，直接跑费用流。

- 显然每次移动的费用为二了，所以将答案除以二，但是我们只考虑了移动一次的答案，显然最多移动两次，所以记录一下最大流，所以最后答案就是 $ans+2\times (n^2-\text{maxflow}) $ 了。

::::info[Code]
```cpp
#include<bits/stdc++.h>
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
	tp inline void swap(Type &a,Type &b){
		a^=b^=a^=b;
	}
	tp inline Type abs(const Type a){
		return a>=0?a:-a;
	}
#undef tp
}
using namespace quick;
const int maxn=250000+1010;
int n,dis[maxn],cur[maxn],Uto,Vto,S,T,ans,v[510][510];
std::bitset<maxn> vis;
std::queue<int> q; 
struct node{int to,val,cost,id;}; std::vector<node> vec[maxn];
inline void add(int x,int y,int val,int cost){Uto=vec[x].size();Vto=vec[y].size();vec[x].push_back({y,val,cost,Vto});vec[y].push_back({x,0,-cost,Uto});}
inline bool Spfa(){
	f(i,S,T) dis[i]=INT_MAX,cur[i]=0;
	q.push(S); dis[S]=0; vis[S]=1;
	while(!q.empty()){
		int p=q.front(); q.pop(); vis[p]=0;
		for(auto y:vec[p]) if(dis[y.to]>dis[p]+y.cost&&y.val){
			dis[y.to]=dis[p]+y.cost;
			if(!vis[y.to]) q.push(y.to),vis[y.to]=1;
		}
	}
	return dis[T]!=INT_MAX;
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	int delta=inc;	vis[x]=1;
	for(int i=cur[x];i<(int)vec[x].size();i++){
		cur[x]=i;
		if(dis[vec[x][i].to]==dis[x]+vec[x][i].cost&&vec[x][i].val&&!vis[vec[x][i].to]){
			int d=dfs(vec[x][i].to,min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!d) dis[vec[x][i].to]=INT_MAX;
			if(!delta) break;
		}
	} vis[x]=0;
	return inc-delta;
}
inline void Dinic(){
	int tmp=0,res=0;
	while(Spfa()) tmp=dfs(S,INT_MAX),res+=tmp,ans+=dis[T]*tmp;
	write(ans/2+(n*n-res)*2);
}
inline int getid(int x,int y){return (x-1)*n+y;}
inline void work(){
	read(n); S=0; T=n*n+2*n+1;
	f(i,1,n) f(j,1,n){
		read(v[i][j]);
		if(v[i][j]) add(S,getid(i,j),v[i][j],0);
		add(getid(i,j),T,1,0);
	}
	f(i,1,n) f(j,1,n) if(v[i][j]>1){
		add(getid(i,j),n*n+i,v[i][j]-1,1);
		add(getid(i,j),n*n+j+n,v[i][j]-1,1);
	}
	f(i,1,n) f(j,1,n) if(!v[i][j]){
		add(n*n+i,getid(i,j),1,1);
		add(n*n+j+n,getid(i,j),1,1);
	}
	Dinic();
}
signed main(){work();flush();return !!!!!("YZren");}
```
::::
