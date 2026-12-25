发现一定要选择 $w$ 条特别连普通的边快速想到 wqs 二分，给每个这样的边一个权值代到 kruskal 里面去跑最小生成树，如果这样边的数量 $cnt$ 大于等于 $w$ 的话就代表着权值足够小，使其能取到大于等于 $w$ 条特殊边，此时二分下界上调，否则上界下调就好了。跑完以后，和普通 wqs 二分一样把代价加回去就好了。

一定要把代价加回去，不要想着反正是拿原本的边权加起来得到的就不用加回代价，但事实上你二分后得到的拿的数量 $c$ 可能大于 $w$，此时就需要去调换，因为在 kruskal 时用的是加了权值的，所以大于时去换其他边时就要加回代价。
::::info[代码]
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
	inline void read(char &x){char a=gc();for(;blank(a)&&(a^-1);a=gc());if(!blank(a)&&(a^-1))x=a;}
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
constexpr int N=500000+10,inf=0x3f3f3f3f3f3f3f3f,mod=998244353;
constexpr double eps=1e-7;
int n,m,k,w;
bool mark[N];
array<int,3> e[N];
struct node{
	int x,y,id,cal;
	double w;
	inline bool operator<(const node &_)const{
		if(fabs(w-_.w)>eps) return w<_.w;
		return cal>_.cal;
	}
}E[N];
bool vis[N];
int fa[N];
inline int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
inline int check(double x){
	for(int i=1;i<=m;i++){
		if(mark[e[i][0]]&&!mark[e[i][1]]) E[i]={e[i][0],e[i][1],i,1,e[i][2]+x};
		else if(!mark[e[i][0]]&&mark[e[i][1]]) E[i]={e[i][0],e[i][1],i,1,e[i][2]+x};
		else E[i]={e[i][0],e[i][1],i,0,(double)e[i][2]};
	}
	sort(E+1,E+1+m);
	for(int i=1;i<=n;i++) fa[i]=i;
	int cnt=0;
	for(int i=1;i<=m;i++) vis[i]=0;
	for(int i=1;i<=m;i++){
		int x=E[i].x,y=E[i].y;
		if((x=find(x))==(y=find(y))) continue;
		vis[E[i].id]=1; fa[x]=y;
		cnt+=E[i].cal;
	}
	return cnt;
}
signed main(){
	read(n,m,k,w);
	for(int i=1,x;i<=k;i++) read(x),mark[x]=1;
	for(int i=1,x,y,w;i<=m;i++) read(x,y,w),e[i]={x,y,w};
	int cnt=0;
	for(int i=1;i<=m;i++){
		if(mark[e[i][0]]&&!mark[e[i][1]]) cnt++;
		else if(!mark[e[i][0]]&&mark[e[i][1]]) cnt++;
	}
	// cout<<cnt<<endl;
	if(cnt<w) return writeln(-1),0;
	for(int i=1;i<=n;i++) fa[i]=i;
	cnt=0;
	for(int i=1;i<=m;i++){
		int x=e[i][0],y=e[i][1];
		if((x=find(x))==(y=find(y))) continue;
		fa[x]=y; cnt++;
	}
	if(cnt<n-1) return writeln(-1),0;
	// cout<<check(100000)<<endl;
	if(check(1e15)>w) return writeln(-1),0;
	if(check(-1e15)<w) return writeln(-1),0;
	double l=-1e15,r=1e15;
    while(r-l>eps){
        double mid=(l+r)/2;
        if(check(mid)>=w) l=mid;
        else r=mid;
    }
    check(l);
    int S=0,c=0;
    for(int i=1;i<=m;i++){
        if(vis[i]){
            S+=e[i][2];
            if((mark[e[i][0]]&&!mark[e[i][1]])||(!mark[e[i][0]]&&mark[e[i][1]])) c++;
        }
    }
    int ans=S+(c-w)*l;
    writeln(ans);
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}

```

::::
