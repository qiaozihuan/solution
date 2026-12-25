笑点解析：倍增被卡常了，三分钟紧急拼了个树剖。

VP 往年各省省选时做到了这个题，但是各种降智了。

先考虑特殊性质怎么做，发现一种颜色产生贡献当且仅当 $s$ 到 $t$ 的路径上**先后**包括了该颜色的钥匙与宝箱。

这是一个二元限制，把其看成矩形，直接扫描线二维数点即可解决。

思考怎么拓展到一般情况，考虑对每一种颜色建一个虚树，把每一个钥匙作为起点在虚树上遍历，考察一把钥匙产生贡献的充要条件。

我们换一种方式思考，把**当前颜色**的钥匙看成 $1$，箱子看成 $-1$，则同一颜色的钥匙 $x$ 和箱子 $y$ 产生贡献当且仅当路径 $(x,y)$ 的权值为 $0$ 且 $(x,y)$ 路径上不存在其它点使得权值为 $0$，当然还有一个平凡的条件就是 $s$ 到 $t$ 的路径上先后经过了 $x$ 和 $y$。

由于路径是有向的，所以不难证明贡献不重，而贡献明显不漏，所以正确性很有保障。

问题就转化到了特殊性质上，类似地做即可。

```cpp
#include<bits/stdc++.h>

using namespace std;

namespace Fread {
	const int SIZE=1<<21;char buf[SIZE],*S,*T;
	inline char getchar() {if(S==T){T=(S=buf)+fread(buf,1,SIZE,stdin);if(S==T)return '\n';}return *S++;}
}
namespace Fwrite {
	const int SIZE=1<<21;
	char buf[SIZE],*S=buf,*T=buf+SIZE;
	inline void flush(){fwrite(buf,1,S-buf,stdout);S=buf;}
	inline void putchar(char c){*S++=c;if(S==T)flush();}
	struct POPOSSIBLE{~POPOSSIBLE(){flush();}}ztr;
}
#define getchar Fread :: getchar
#define putchar Fwrite :: putchar
namespace Fastio{
	struct Reader{
	    template<typename T>
    	Reader& operator >> (T& x) {
        	char c=getchar();T f=1;
        	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}x=0;
        	while(c>='0'&&c<='9'){x=x*10+(c-'0');c=getchar();}x*=f;
	        return *this;
    	}
	    Reader(){}
	}cin;
	struct Writer{
	    template<typename T>
	    Writer& operator << (T x) {
	        if(x==0){putchar('0');return *this;}
	        if(x<0){putchar('-');x=-x;}
	        static int sta[45];int top=0;
	        while(x){sta[++top]=x%10;x/=10;}
	        while(top){putchar(sta[top]+'0');--top;}
	        return *this;
    	}
    	Writer& operator << (char c) {putchar(c);return *this;}
    	Writer(){}
	}cout;
}
#define fi first
#define endl '\n'
#define sec second
#define mk make_pair
#define cin Fastio :: cin
#define cout Fastio :: cout
typedef pair<int,int> pii;

const int B=20;
const int N=1e6+10;
int n,m,opt[N],c[N];
struct TreeArray{
	int tr[N];inline int lowbit(const int &x){return x&(-x);}
	inline void add(int i,int x){for(;i<=n;i+=lowbit(i)) tr[i]+=x;}
	inline int ask(int i){int res=0;for(;i;i-=lowbit(i)) res+=tr[i];return res;}
	inline int ask(int l,int r){return ask(r)-ask(l-1);}
}t;
int rev[N],f[N][B+1],dep[N],id[N],idx,ans[N],siz[N],son[N],top[N],father[N];
vector < int > v[N],g[N],d[N];
vector < pii > p[N],Q[N];

inline void push(int x,int y,int z){//dfn[s]>=x,dfn[y]>=y,res+=z
	if(x&&y&&x<=n&&y<=n) p[y].emplace_back(x,z);
}
inline void push(int xl,int xr,int yl,int yr){
	if(xl>xr||yl>yr) return ;
	push(xl,yl,1);push(xr+1,yl,-1);push(xl,yr+1,-1);push(xr+1,yr+1,1);
}
void dfs(int x,int y){
	dep[x]=dep[father[x]=f[x][0]=y]+1;id[x]=++idx;siz[x]=1;
	for(int i=1;i<=B;++i) f[x][i]=f[f[x][i-1]][i-1];
	for(int i:v[x]) if(i!=y){dfs(i,x),siz[x]+=siz[i];(siz[son[x]]<siz[i])&&(son[x]=i);}
} 
void dfs2(int x,int topf){
	top[x]=topf;if(son[x]) dfs2(son[x],topf);
	for(int i:v[x]) if(!top[i]) dfs2(i,i);
}
inline void Add(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	int now=x;
	for(int i=B;~i;--i) if(dep[f[now][i]]>dep[y]) now=f[now][i];
	if(f[now][0]!=y){
		if(opt[x]==1) push(id[x],id[x]+siz[x]-1,id[y],id[y]+siz[y]-1);
		else push(id[y],id[y]+siz[y]-1,id[x],id[x]+siz[x]-1);
	}else {
		if(opt[x]==1){
			push(id[x],id[x]+siz[x]-1,1,id[now]-1);
			push(id[x],id[x]+siz[x]-1,id[now]+siz[now],n);
		}else {
			push(1,id[now]-1,id[x],id[x]+siz[x]-1);
			push(id[now]+siz[now],n,id[x],id[x]+siz[x]-1);
		}
	}
}
inline int LCA(int x,int y){
	while(top[x]!=top[y]) dep[top[x]]>dep[top[y]]?x=father[top[x]]:y=father[top[y]];
	return dep[x]<dep[y]?x:y;
}
void dfs(int x,int y,int st,int val){
	if(c[x]==c[st]&&x!=st){
		if(opt[x]==1) ++val;
		else if(val) --val;
		else return Add(st,x);
	}
	for(auto i:g[x]) if(i!=y) dfs(i,x,st,val);
}
inline void addedge(int x,int y){g[x].emplace_back(y);g[y].emplace_back(x);}
inline void build(vector<int>& d,int ix){
	sort(d.begin(),d.end(),[](const int x,const int y){return id[x]<id[y];});
	int len=d.size();for(int i=1;i<len;++i) d.emplace_back(LCA(d[i],d[i-1]));
	sort(d.begin(),d.end(),[](const int x,const int y){return id[x]<id[y];});
	d.erase(unique(d.begin(),d.end()),d.end());len=d.size();
	for(int i=1;i<len;++i) addedge(LCA(d[i],d[i-1]),d[i]);
	for(auto x:d) if(opt[x]==1&&c[x]==ix) dfs(x,0,x,0);
	for(auto x:d) g[x].clear();
}
void Solve(){
	dfs(1,0);dfs2(1,1);
	for(int i=1;i<=n;++i) d[c[i]].emplace_back(i);
	for(int i=1;i<=n;++i) build(d[i],i);
	for(int i=1,s,t;i<=m;++i){
		cin>>s>>t;Q[id[t]].emplace_back(id[s],i);
	}
	for(int i=1;i<=n;++i){
		for(auto x:p[i]) t.add(x.fi,x.sec);
		for(auto x:Q[i]) ans[x.sec]=t.ask(x.fi);
	}
	for(int i=1;i<=m;++i) cout<<ans[i]<<'\n';
}

int main(){
	cin>>n>>m;for(int i=1;i<=n;++i) cin>>opt[i]>>c[i];
	for(int i=1,x,y;i<n;++i){cin>>x>>y;v[x].emplace_back(y);v[y].emplace_back(x);}
	Solve();
	return 0;
} 
```
