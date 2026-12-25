把网格看成网格图，边权当作两个端点限制的最小值，考虑建出 Kruskal 重构树，并在之上 DP。

不难发现起点可以任意选（从随便一个边界进去后肯定能随便走），终点只能是边界。思考如何刻画终点是边界，发现时光倒流比较容易，问题及转化为丢金币，问初始最多带多少金币。

不难发现我们的策略一定是先去兄弟节点丢金币，再去父亲的父亲丢金币，因为父亲的父亲限制不会比兄弟更松，由上至下动规一下最多丢多少金币即可，实现上使用了桶排，瓶颈在并查集，特殊处理一下可以 $O(nm\alpha(nm))$，以下代码采用 $O(nm\log nm)$。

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
#define endl '\n'
#define cin Fastio :: cin
#define cout Fastio :: cout
typedef pair<int,int> pii;

bool st;
const int N=2e6+10;
int n,m,ans,idx,val[N],p[N],fa[N],lim[N],ls[N],rs[N],f[N],g[N],tot,siz[N];
vector < pii > v[N];
bool ed;

inline bool cmp(int x,int y){return val[x]>val[y];}
inline bool cmp1(int x,int y){return lim[x]<lim[y];}
inline int Id(int x,int y){return (x-1)*m+y;}
inline int Revy(int id){return id%m?id%m:m;}
inline int Revx(int id){return (id-1)/m+1;}
int root(int x){return x==fa[x]?x:fa[x]=root(fa[x]);}
inline bool same(int x,int y){return root(x)==root(y);}
inline void Push(int x,int y){v[min(val[x],val[y])].emplace_back(x,y);}
inline void merge(int x,int y){
	int z=min(val[x],val[y]);x=root(x);y=root(y);
	fa[x]=fa[y]=++tot;val[tot]=z;
	ls[tot]=x;rs[tot]=y;siz[tot]=siz[x]+siz[y];
}
inline int Check(int i){
	int x=Revx(i),y=Revy(i);
	return x==1||x==n||y==1||y==m;
}
void ChangeRoot(int x,int v){
//	cout<<x<<' '<<v<<endl;
	if(x<=n*m){
		v+=(v<val[x]);
		if(Check(x)) ans=max(ans,v);
	}else {
		ChangeRoot(ls[x],min(v+f[rs[x]],val[x]));
		ChangeRoot(rs[x],min(v+f[ls[x]],val[x]));
	}
}

int main(){
	cerr<<(&st-&ed)/1048576.0<<endl;
	cin>>n>>m;tot=n*m;
	for(int i=1;i<=tot;++i) cin>>val[i],siz[i]=1;
	for(int i=1;i<=(tot<<1);++i) fa[i]=i;
	for(int i=1;i<=tot;++i){
		int x=Revx(i),y=Revy(i);
//		cout<<i<<' '<<
		if(x!=1&&!same(i,Id(x-1,y))) Push(i,Id(x-1,y));
		if(x!=n&&!same(i,Id(x+1,y))) Push(i,Id(x+1,y));
		if(y!=1&&!same(i,Id(x,y-1))) Push(i,Id(x,y-1));
		if(y!=m&&!same(i,Id(x,y+1))) Push(i,Id(x,y+1));
	}
	for(int i=1000000;i;--i) for(auto j:v[i]) if(!same(j.first,j.second)) merge(j.first,j.second);
	for(int i=1;i<=tot;++i) f[i]=min(val[i],siz[i]);
	ChangeRoot(tot,0);cout<<ans<<endl;
	return 0;
}
```
