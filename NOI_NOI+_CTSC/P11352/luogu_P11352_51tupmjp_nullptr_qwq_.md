考虑对于一张给定的 DAG，怎么判 $-1$。注意到一个点 $x$ 的权值可以确定当且仅当对于所有 $y\ne x$，都有 $y$ 可以到达 $x$ 或者 $x$ 可以到达 $y$，表示权值可以确定。首先原图如果不是弱连通的一定全部为 $-1$，否则考虑求出原图的拓扑序。注意到拓扑序大的一定无法到达拓扑序小的。那么按照拓扑序倒序加点，当前加入 $x$ 时如果存在至少两个点的入度为 $0$（包含 $x$），那么 $x$ 就一定无法抵达拓扑序大于 $x$ 的所有点（比如另一个零入度的点）。可以简单做一遍 $O(n+m)$ 的拓扑排序求出。正反图各自跑一遍，表示判定拓扑序大于以及小于它的检查可达性。

考虑拓展到求权值，令边权为操作编号，对于正常图倒序加点的过程中，如果出现了一个零入度点，那么必须要求其通过一个前驱被消掉。容易对于所有前驱按照拓扑序排序，就是若干段分段函数，每个取 $\max$，容易线段树维护。

时间复杂度 $O(n\log n)$。

```cpp
// 私は猫です

#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define pb push_back
#define mkp make_pair
#define fi first
#define se second
#define inf 1000000000
#define infll 1000000000000000000ll
#define pii pair<int,int>
#define rep(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define per(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define dF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define cmh(sjy) while(sjy--)
#define lowbit(x) (x&(-x))
#define HH printf("\n")
#define eb emplace_back
#define poly vector<int>
using namespace std;
ll read(){
	ll x=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return x*f;
}
namespace Fastio{struct Reader{template<typename T>Reader&operator>>(T&x){x=0;short f=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-')f*=-1;c=getchar();}while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+(c^48),c=getchar();x*=f;return*this;}Reader&operator>>(double&x){x=0;double t=0;short f=1,s=0;char c=getchar();while((c<'0'||c>'9')&&c!='.'){if(c=='-')f*=-1;c=getchar();}while(c>='0'&&c<='9'&&c!='.')x=x*10+(c^48),c=getchar();if(c=='.')c=getchar();else{x*=f;return*this;}while(c>='0'&&c<='9')t=t*10+(c^48),s++,c=getchar();while(s--)t/=10.0;x=(x+t)*f;return*this;}Reader&operator>>(long double&x){x=0;long double t=0;short f=1,s=0;char c=getchar();while((c<'0'||c>'9')&&c!='.'){if(c=='-')f*=-1;c=getchar();}while(c>='0'&&c<='9'&&c!='.')x=x*10+(c^48),c=getchar();if(c=='.')c=getchar();else{x*=f;return*this;}while(c>='0'&&c<='9')t=t*10+(c^48),s++,c=getchar();while(s--)t/=10.0;x=(x+t)*f;return*this;}Reader&operator>>(__float128&x){x=0;__float128 t=0;short f=1,s=0;char c=getchar();while((c<'0'||c>'9')&&c!='.'){if(c=='-')f*=-1;c=getchar();}while(c>='0'&&c<='9'&&c!='.')x=x*10+(c^48),c=getchar();if(c=='.')c=getchar();else{x*=f;return*this;}while(c>='0'&&c<='9')t=t*10+(c^48),s++,c=getchar();while(s--)t/=10.0;x=(x+t)*f;return*this;}Reader&operator>>(char&c){c=getchar();while(c==' '||c=='\n'||c=='\r')c=getchar();return*this;}Reader&operator>>(char*str){int len=0;char c=getchar();while(c==' '||c=='\n'||c=='\r')c=getchar();while(c!=' '&&c!='\n'&&c!='\r')str[len++]=c,c=getchar();str[len]='\0';return*this;}Reader&operator>>(string&str){str.clear();char c=getchar();while(c==' '||c=='\n'||c=='\r')c=getchar();while(c!=' '&&c!='\n'&&c!='\r')str.push_back(c),c=getchar();return*this;}Reader(){}}cin;const char endl='\n';struct Writer{const int Setprecision=6;typedef int mxdouble;template<typename T>Writer&operator<<(T x){if(x==0){putchar('0');return*this;}if(x<0)putchar('-'),x=-x;static short sta[40];short top=0;while(x>0)sta[++top]=x%10,x/=10;while(top>0)putchar(sta[top]+'0'),top--;return*this;}Writer&operator<<(double x){if(x<0)putchar('-'),x=-x;mxdouble _=x;x-=(double)_;static short sta[40];short top=0;while(_>0)sta[++top]=_%10,_/=10;if(top==0)putchar('0');while(top>0)putchar(sta[top]+'0'),top--;putchar('.');for(int i=0;i<Setprecision;i++)x*=10;_=x;while(_>0)sta[++top]=_%10,_/=10;for(int i=0;i<Setprecision-top;i++)putchar('0');while(top>0)putchar(sta[top]+'0'),top--;return*this;}Writer&operator<<(long double x){if(x<0)putchar('-'),x=-x;mxdouble _=x;x-=(long double)_;static short sta[40];short top=0;while(_>0)sta[++top]=_%10,_/=10;if(top==0)putchar('0');while(top>0)putchar(sta[top]+'0'),top--;putchar('.');for(int i=0;i<Setprecision;i++)x*=10;_=x;while(_>0)sta[++top]=_%10,_/=10;for(int i=0;i<Setprecision-top;i++)putchar('0');while(top>0)putchar(sta[top]+'0'),top--;return*this;}Writer&operator<<(__float128 x){if(x<0)putchar('-'),x=-x;mxdouble _=x;x-=(__float128)_;static short sta[40];short top=0;while(_>0)sta[++top]=_%10,_/=10;if(top==0)putchar('0');while(top>0)putchar(sta[top]+'0'),top--;putchar('.');for(int i=0;i<Setprecision;i++)x*=10;_=x;while(_>0)sta[++top]=_%10,_/=10;for(int i=0;i<Setprecision-top;i++)putchar('0');while(top>0)putchar(sta[top]+'0'),top--;return*this;}Writer&operator<<(char c){putchar(c);return*this;}Writer&operator<<(char*str){int cur=0;while(str[cur])putchar(str[cur++]);return*this;}Writer&operator<<(const char*str){int cur=0;while(str[cur])putchar(str[cur++]);return*this;}Writer&operator<<(string str){int st=0,ed=str.size();while(st<ed)putchar(str[st++]);return*this;}Writer(){}}cout;}using namespace Fastio;
#define cin Fastio::cin
#define cout Fastio::cout
#define endl Fastio::endl
template<typename T>inline void chkmax(T &x,const T &y){ x=std::max(x,y); }
template<typename T>inline void chkmin(T &x,const T &y){ x=std::min(x,y); }
const int mod=998244353,maxn=200005;
int dsu[maxn],compnum;
int find(int x){ return dsu[x]==x?x:dsu[x]=find(dsu[x]); }
void merge(int x,int y){ x=find(x),y=find(y); if(x==y)return; dsu[x]=y,--compnum; }
int t1[maxn],t2[maxn],n,m,in[maxn],tag[maxn],q[maxn],ans[maxn];
int a[maxn],b[maxn],c[maxn];
vector<pii>g[maxn],e[maxn];
namespace seg{
	#define ls (o<<1)
	#define rs (o<<1|1)
	int t[maxn<<2];
	void init(){ memset(t,0,sizeof t); }
	void update(int o,int l,int r,int ql,int qr,int val){
		if(ql<=l&&qr>=r)return chkmax(t[o],val),void();
		int mid=(l+r)>>1;
		if(ql<=mid)update(ls,l,mid,ql,qr,val);
		if(qr>mid)update(rs,mid+1,r,ql,qr,val);
	}
	int query(int o,int l,int r,int pos){
		if(l==r)return t[o];
		int mid=(l+r)>>1;
		return max((pos<=mid)?query(ls,l,mid,pos):query(rs,mid+1,r,pos),t[o]);
	}
}
int id[maxn];
void Part1(){
	memset(in,0,sizeof in);
    F(u,1,n)for(auto it:g[u])++in[it.fi];
    int qL=1,qR=0;
    F(i,1,n)if(!in[i])q[++qR]=i;
    vector<int>vec;
    int tot=0;
    while(qL<=qR){
    	const int u=q[qL++];
    	vec.push_back(u);
    	id[u]=++tot;
    	for(auto it:g[u]){
    		const int v=it.fi;
    		if(!--in[v])q[++qR]=v;
    	}
    }
    seg::init();
    dF(i,n,1){
    	const int u=vec[i-1];
    	vector<pii>vec;
    	vec.push_back(mkp(0,0));
    	for(auto it:e[u]){
    		const int v=it.fi,w=it.se;
 			if(id[v]<id[u])vec.push_back(mkp(id[v],w));
    	}
    	sort(vec.begin(),vec.end());
    	const int siz=vec.size();
    	dF(j,siz-2,0)chkmin(vec[j].se,vec[j+1].se);
    	F(j,1,siz-1)seg::update(1,1,n,vec[j-1].fi+1,vec[j].fi,vec[j].se);
    }
    F(i,1,n)a[i]=seg::query(1,1,n,id[i]);
}
void Part2(){
	memset(in,0,sizeof in);
    F(u,1,n)for(auto it:e[u])++in[it.fi];
    int qL=1,qR=0;
    F(i,1,n)if(!in[i])q[++qR]=i;
    vector<int>vec;
    int tot=0;
    while(qL<=qR){
    	const int u=q[qL++];
    	vec.push_back(u);
    	id[u]=++tot;
    	for(auto it:e[u]){
    		const int v=it.fi;
    		if(!--in[v])q[++qR]=v;
    	}
    }
    seg::init();
    dF(i,n,1){
    	const int u=vec[i-1];
    	vector<pii>vec;
    	vec.push_back(mkp(0,0));
    	for(auto it:g[u]){
    		const int v=it.fi,w=it.se;
 			if(id[v]<id[u])vec.push_back(mkp(id[v],w));
    	}
    	sort(vec.begin(),vec.end());
    	const int siz=vec.size();
    	dF(j,siz-2,0)chkmin(vec[j].se,vec[j+1].se);
    	F(j,1,siz-1)seg::update(1,1,n,vec[j-1].fi+1,vec[j].fi,vec[j].se);
    }
    F(i,1,n)b[i]=seg::query(1,1,n,id[i]);
}
void solve(){
	cin>>n>>m,compnum=n;
	F(i,1,n)dsu[i]=i;
	int mntim=0;
	F(i,1,m){
		int u,v; cin>>u>>v;
		g[u].push_back(mkp(v,i));
		e[v].push_back(mkp(u,i));
		merge(u,v);
		if(!mntim&&compnum==1)mntim=i;
	}
	if(!mntim){
		F(i,1,n)cout<<"-1 ";
		return;
	}
	memset(in,0,sizeof in);
    F(u,1,n)for(auto it:g[u])++in[it.fi];
    int qL=1,qR=0;
    F(i,1,n)if(!in[i])q[++qR]=i;
    vector<int>vec;
    while(qL<=qR){
    	const int u=q[qL++];
    	vec.push_back(u);
    	for(auto it:g[u]){
    		const int v=it.fi;
    		if(!--in[v])q[++qR]=v;
    	}
    }
    int siz=0;
    vector<int>qwq=vec;
    reverse(vec.begin(),vec.end()),memset(in,0,sizeof in);
    for(int u:vec){
    	for(auto it:g[u]){
    		const int v=it.fi;
    		if(!in[v]++)--siz;
    	}
    	if(!siz++)t1[u]=1;
    }
    siz=0,memset(in,0,sizeof in),reverse(vec.begin(),vec.end());
    for(int u:vec){
    	for(auto it:e[u]){
    		const int v=it.fi;
    		if(!in[v]++)--siz;
    	}
    	if(!siz++)t2[u]=1;
    }
    F(i,1,n)if(t1[i]&&t2[i])tag[i]=1;
    F(i,1,n)if(!tag[i])ans[i]=-1;
    Part1(),Part2();
    F(i,1,n)if(tag[i])ans[i]=max(a[i],b[i]);
    F(i,1,n)cout<<ans[i]<<' ';
}
signed main(){
	const int zsy=1;
	F(____,1,zsy)solve();
}
```
