思路很顺的 dp 题，还是有训练意义的，还能整理一下经典的 dp 想法。

看到题目以后，发现是要求把每个树连在一起，且连在一起的这个环的长度要大于 $Y$，好像是很经典的背包。以此继续向下思考，如果把所有的未被连接的树都看作一个单独的物品，如果能处理出来每个物品所含有长度的数量和每个长度的总和，应该就可以求出答案了。

事实也是如此，$n\le 1500$ 表明了是可以在每一棵小树算出所有长度的数量的，那就可以来写转移方程了。这里可以把长度大于 $Y$ 的都归到 $Y$ 一类中，共同转移，这样其实是相同的。
$$
f_{i,j+k}=f_{i,j+k}+cnt_{i,j}\times f_{i-1,k}
$$
$$
g_{i,j+k}=g_{i,j+k}+cnt_{i,j}\times g_{i-1,k}+sum_{i,j}\times f_{i-1,k}
$$
$cnt_{i,j}$ 是第 $i$ 个小树上长度为 $j$ 的数量，$sum_{i,j}$ 是第 $i$ 个小树上长度为 $j$ 的边的总和。再根据上面 dp 转移就好了。

时间复杂度在 dp 只转移有值的地方时，再加上一些小优化就能达到 $O(nY\sqrt Y)$ 了。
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
	inline void read(char &x){char a=gc();for(;blank(a)&&(a^-1);a=gc());if(!blank(a)&&(a^-1))x=gc();}
	inline void read(int &x){int ret=0,f=0;char ch=gc();while(!isdigit(ch)){if(ch=='-')f=1;ch=gc();}while(isdigit(ch)){ret=(ret<<1)+(ret<<3)+(ch^48);ch=gc();}x=(f?-ret:ret);}
	template<typename t,typename ...T> inline void read(t &x,T&...y){read(x),read(y...);}
	inline void write(int x){if(x<0)pc('-'),x=-x;if(x>9)write(x/10);pc(x%10+48);}
	inline void write(const char *x){fputs(x,stdout);}
	inline void write(const string &x){fputs(x.c_str(),stdout);}
	inline void writeln(int x){write(x),pc('\n');}
	inline void writetr(int x){write(x),pc(' ');}
	inline void writeln(string x){write(x),pc('\n');}
	inline void writetr(string x){write(x),pc(' ');}
	template<typename t,typename ...T> inline void write(t x,T...y){write(x),write(y...);}
}
using namespace lry;
constexpr int N=1500+10,M=2500+10,inf=0x3f3f3f3f3f3f3f3f,mod=1000000007;
struct node{int y,w;};
vector<node> G[N];
int n,m,X,Y,fa[N][20],dep[N],d[N];
bool vis[N];
int f[N];
inline void dfs(int x,int f){
	dep[x]=dep[f]+1;
	vis[x]=1;
	fa[x][0]=f;
	for(int i=1;i<20;i++) fa[x][i]=fa[fa[x][i-1]][i-1];
	for(auto i:G[x]){
		int y=i.y,w=i.w;
		if(y==f) continue;
		d[y]=d[x]+w;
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
	return d[x]+d[y]-d[LCA(x,y)]*2;
}
inline int find(int x){
	return f[x]==x?x:f[x]=find(f[x]);
}
int a[N][M][2];
int mp[N],tot,fac[M];
int dp[N][M][2],cnt[M],sum[M];
signed main(){
	fac[0]=1;
	for(int i=1;i<M;i++) fac[i]=fac[i-1]*i%mod;
	read(n,m,X,Y);
	for(int i=1;i<=n;i++) f[i]=i;
	for(int i=1,x,y,w;i<=m;i++){
		read(x,y,w);
		G[x].push_back({y,w});
		G[y].push_back({x,w});
		int fx=find(x),fy=find(y);
		if(fx!=fy) f[fx]=fy;
	}
	int ct=0;
	for(int i=1;i<=n;i++) if(!vis[i]) dfs(i,0),ct++;
//	for(int i=1;i<=n;i++) cout<<d[i]<<" ";cout<<endl;
//	Y=max(Y-(cnt-1)*X,0ll);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(i==j) continue; 
			if(find(i)!=find(j)) continue;
//			cout<<i<<" "<<j<<" "<<dis(i,j)<<endl;
			int x=find(i);
			if(!mp[x]) mp[x]=++tot;
			a[mp[x]][min(dis(i,j),Y)][0]++;
			a[mp[x]][min(dis(i,j),Y)][1]+=dis(i,j);
			a[mp[x]][min(dis(i,j),Y)][1]%=mod;
		}
	}
	int st=min(Y,X*tot);
	memset(dp,0,sizeof dp);
	dp[0][st][0]=1; dp[0][st][1]=X*tot;
	for(int i=1;i<=tot;i++){
		for(int j=st;j<=Y;j++) cnt[j]=sum[j]=0;
		for(int j=0;j<=Y;j++){
			if(!a[i][j][0]) continue;
			for(int k=st;k<=Y;k++){
				if(!dp[i-1][k][0]) continue;
				cnt[min(j+k,Y)]=(cnt[min(j+k,Y)]+dp[i-1][k][0]*a[i][j][0]%mod)%mod;
				sum[min(j+k,Y)]=(sum[min(j+k,Y)]+dp[i-1][k][0]*a[i][j][1]%mod+dp[i-1][k][1]*a[i][j][0]%mod)%mod;
			}
		}
		for(int j=st;j<=Y;j++) dp[i][j][0]=cnt[j],dp[i][j][1]=sum[j];
	}
	writeln(dp[tot][Y][1]*fac[tot-1]%mod*((mod+1)/2)%mod);
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}
```
