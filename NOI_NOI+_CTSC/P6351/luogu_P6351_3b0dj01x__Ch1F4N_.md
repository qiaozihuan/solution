模拟赛放这题 $10^6$ 的版本结果我 $O(n \log n)$ 被卡常了，看来要戒 vector 了。

考虑倒着做变成加边维护边双树，显然我们要做的操作形如合并两棵树，维护深度相对关系，以及把一条路径上所有点全部合并，前者可以直接启发式合并的时候维护出来，后者直接考虑树上并查集暴力做即可，因为暴力合并一个点少一个点，所以总时间复杂度是 $O(n \log n)$ 的。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e5+114;
namespace IO{
    const int SIZE=1<<21;
    static char ibuf[SIZE],obuf[SIZE],*iS,*iT,*oS=obuf,*oT=oS+SIZE-1;
    int qr;
    char qu[55],c;
    bool f;
    #define getchar() (IO::iS==IO::iT?(IO::iT=(IO::iS=IO::ibuf)+fread(IO::ibuf,1,IO::SIZE,stdin),(IO::iS==IO::iT?EOF:*IO::iS++)):*IO::iS++)
    #define putchar(x) *IO::oS++=x,IO::oS==IO::oT?flush():0
    #define flush() fwrite(IO::obuf,1,IO::oS-IO::obuf,stdout),IO::oS=IO::obuf
    #define puts(x) IO::Puts(x)
    template<typename T>
    inline void read(T&x){
        for(f=1,c=getchar();c<48||c>57;c=getchar())f^=c=='-';
        for(x=0;c<=57&&c>=48;c=getchar()) x=(x<<1)+(x<<3)+(c&15); 
        x=f?x:-x;
    }
    template<typename T>
    inline void write(T x){
        if(!x) putchar(48); if(x<0) putchar('-'),x=-x;
        while(x) qu[++qr]=x%10^48,x/=10;
        while(qr) putchar(qu[qr--]);
    }
    inline void Puts(const char*s){
        for(int i=0;s[i];++i)
            putchar(s[i]);
        putchar('\n');
    }
    struct Flusher_{~Flusher_(){flush();}}io_flusher_;
}
using IO::read;
using IO::write;
int n,m,q;
int uni[maxn];//一个点被合并到哪个点上
int fa[maxn];//父亲
int found(int u){
	return uni[u]=(uni[u]==u?u:found(uni[u]));
}
int vis[maxn];//属于哪个连通块
vector<int> vec[maxn];//连通块内点集
int dep[maxn];
vector<int> E[maxn];
vector<int> emp;
void dfs(int rt,int depth){
	dep[rt]=depth;
	fa[rt]=0;
	queue<int> q;
	q.push(rt);
	while(q.size()>0){
		int u=q.front();
		q.pop();
		for(int v:E[u]){
			if(v!=fa[u]){
				fa[v]=u;
				dep[v]=dep[u]+1;
				q.push(v);
			}
		}
	}
}
void rebuild(int u,int rt,int depth,int to){
	rt=found(rt);
	for(int v:vec[u]){
		if(found(v)==v){
			if(found(fa[v])!=0) E[found(fa[v])].push_back(v),E[v].push_back(found(fa[v]));
			emp.push_back(v);
		}
	}
	dfs(rt,depth);
	for(int x:emp) E[x].clear(),vis[x]=to,vec[to].push_back(x);
	emp.clear();
	swap(vec[u],emp);
	emp.clear();
}
int LCA(int u,int v){
	while(u!=v){
		if(dep[found(fa[u])]>=dep[found(fa[v])]) u=found(fa[u]);
		else v=found(fa[v]);
	}
	return u;
}
void merge(int u,int v){
	int lca=LCA(u,v);
	while(u!=v){
		if(dep[found(fa[u])]>=dep[found(fa[v])]) uni[found(u)]=lca,u=found(fa[u]);
		else uni[found(v)]=lca,v=found(fa[v]);
	}
	return ;
}
int X[maxn],Y[maxn];
int use[maxn];
int stk[maxn<<1],tp,ask[maxn<<1][2];
char ty[maxn<<1];
string ans[maxn<<1];
unordered_map<int,int> id[maxn];
int main(){
	read(n),read(m),read(q);
	for(int i=1;i<=m;i++) read(X[i]),read(Y[i]),id[X[i]][Y[i]]=id[Y[i]][X[i]]=i;
	for(int i=1;i<=n;i++) uni[i]=i,fa[i]=0,dep[i]=1,vec[i].push_back(i),vis[i]=i;
	for(int i=1;i<=q;i++){
		tp++;
		ty[i]=getchar();
		if(ty[i]=='Z'){
			int u,v;
			read(u),read(v);
			stk[tp]=id[u][v];
			use[stk[tp]]=1;
		}
		else read(ask[tp][0]),read(ask[tp][1]);
	}
	for(int i=1;i<=m;i++){
		if(use[i]==0){
			tp++;
			ty[tp]='Z';
			stk[tp]=i;
		}
	}
	for(int i=tp;i>=1;i--){
		if(ty[i]=='Z'){
			int u=X[stk[i]],v=Y[stk[i]];
			u=found(u),v=found(v);
			if(vis[u]!=vis[v]){
				if(vec[vis[u]].size()>vec[vis[v]].size()) swap(u,v);
				//cerr<<vec[vis[u]].size()<<' '<<vec[vis[v]].size()<<'\n';
				//u 合并到 v 上
				rebuild(vis[u],u,dep[v]+1,vis[v]);
				fa[u]=v;
				//cout<<'\n';
			}else{
				if(u!=v) merge(u,v);
			}
		}else{
			int u=ask[i][0],v=ask[i][1];
			u=found(u),v=found(v);
			ans[i]=(u==v?"TAK":"NIE");
		}
	}
	for(int i=1;i<=tp;i++){
		if(ty[i]=='P'){
			for(char c:ans[i]) putchar(c);
			putchar('\n');
		}
	}
	return 0;
}//真的卡不动了，球球给我放过去把 /ll
```
