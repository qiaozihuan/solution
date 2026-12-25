这道题居然没有题解，我来写一个吧。

这道题很有意思，主要是怎样考虑它的最小值是怎么组成的，看到标签里有最近公共祖先，就来考虑建图。

因为如果把所有的点与其能连的点连在一起，如果是一棵树的话，就可以直接跑最近公共祖先得出答案。

但是发现如果一个点与它相邻的点直接连边，这样会导致不是树，而变成了 DAG，这样就没办法做了。

接着想怎么把这个 DAG 拆成一个树，但是想了一会没办法做。

所以这时候就有一个很天才的想法，就是把行列与竖列分开来考虑，以行为例，把每一行连续的一段缩为一个点，然后向上一列和下一列连边，这样跑出来的最近公共祖先就是行中它们的最近距离。

完成了以后，只需要再将列像上面一样再做一遍，就可以求出它们列之间的最近距离，加在一起就是答案，感性理解一下就是这样子做的话，每一个点都有一个明确的编号与归属，最小距离就是可以确定的，所以答案也就确定下来了。

这种建图真的很神，所以记录一下。下面就是代码了。
```cpp
#include<bits/stdc++.h>
#define int long long
#define up(i,x,y) for(register int i=x;i<=y;i=-~i)
#define dn(i,y,x) for(register int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
// #define faster 1
#define pl p<<1
#define pr p<<1|1
using namespace std;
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
constexpr int N=1000+10,M=1000000+10,inf=0x3f3f3f3f3f3f3f3f;
vector<int> G[M];
int n,m,tot,id[2][N][N];
string s[N];
int dep[M],fa[M][20];
map<pair<int,int>,bool> mp;
inline void dfs(int x,int f){
	dep[x]=dep[f]+1;
	fa[x][0]=f;
	for(int i=1;i<20;i++) fa[x][i]=fa[fa[x][i-1]][i-1];
	for(int y:G[x]){
		if(y==f) continue;
		dfs(y,x);
	}
}
inline int LCA(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	for(int i=19;i>=0;i--){
		if(dep[fa[x][i]]>=dep[y]) x=fa[x][i];
	}
	if(x==y) return x;
	for(int i=19;i>=0;i--){
		if(fa[x][i]!=fa[y][i]) x=fa[x][i],y=fa[y][i];
	}
	return fa[x][0];
}
inline int dis(int x,int y){
	return dep[x]+dep[y]-dep[LCA(x,y)]*2;
}
signed main(){
	read(n,m);
	for(int i=1;i<=n;i++){
		read(s[i]);
		s[i]=" "+s[i];
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(s[i][j]=='#'){
				tot++;
				id[0][i][j]=tot;
				while(j+1<=n&&s[i][j+1]=='#') j++,id[0][i][j]=tot;
			}
		}
	}
	for(int i=1;i<n;i++){
		for(int j=1;j<=n;j++){
			if(s[i][j]=='#'&&s[i+1][j]=='#'&&!mp.count({id[0][i][j],id[0][i+1][j]})){
				mp[{id[0][i][j],id[0][i+1][j]}]=1;
				G[id[0][i][j]].push_back(id[0][i+1][j]);
				G[id[0][i+1][j]].push_back(id[0][i][j]);
			}
		}
	}
	int rt1=1,rt2=tot+1;
	for(int j=1;j<=n;j++){
		for(int i=1;i<=n;i++){
			if(s[i][j]=='#'){
				tot++;
				id[1][i][j]=tot;
				while(i+1<=n&&s[i+1][j]=='#') i++,id[1][i][j]=tot;
			}
		}
	}
	for(int j=1;j<n;j++){
		for(int i=1;i<=n;i++){
			if(s[i][j]=='#'&&s[i][j+1]=='#'&&!mp.count({id[1][i][j],id[1][i][j+1]})){
				mp[{id[1][i][j],id[1][i][j+1]}]=1;
				G[id[1][i][j]].push_back(id[1][i][j+1]);
				G[id[1][i][j+1]].push_back(id[1][i][j]);
			}
		}
	}
	dfs(rt1,0); dfs(rt2,0);
	while(m--){
		int x,y,xx,yy;
		read(x,y,xx,yy);
		writeln(dis(id[0][x][y],id[0][xx][yy])+dis(id[1][x][y],id[1][xx][yy]));
	}
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}
```
