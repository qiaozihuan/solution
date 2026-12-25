看到这一题，发现 $n$ 很小，想到可以状压，可以算出完成每个成就需要的关卡 $mask$ 和其的难度值 $dif$。做好这些预处理以后，就可以继续考虑怎样去算可达到的最大值了。

看到需要满足 $i<j$ 并且 $dif_i+w\ge dif_j$ 才可以转移，这是很明显的偏序关系，所以想到可以用 CDQ 维护偏序，再在上面 dp。因为 dp 转移方向是从一个 $mask$ 的子集转移到 $mask$ 本身，即
$$
f_{mask}=\max_{S\in mask}f_S+v_{mask}
$$
想要维护这个式子，肯定需要进行枚举子集，即单点修改，区间查询，或者枚举超集，即区间修改，单点查询，它们的时间复杂度都为 $O(2^n)$，都不行……吗？

为什么不把它们组装一下，修改的时候保证后九个位置不变，枚举前九位的超集进行修改，就像下面一样：
```cpp
inline void add(int x,int k){
	int gw=(x>>9),dw=(x&511);
	if(n<=9){
		g[0][dw]=max(g[0][dw],k);
		return;
	}
	for(int i=gw;;i=(i+1)|gw){
		g[i][dw]=max(g[i][dw],k);
		if(i==511) break;
	}
}
```
清空亦然，而查询则相反，固定前九位，枚举后九位的子集查询答案就好了：
```cpp
inline int ask(int x){
	int gw=(x>>9),dw=(x&511),sum=0;
	for(int i=dw;;i=(i-1)&dw){
		sum=max(sum,g[gw][i]);
		if(!i) break;
	}
	return sum;
}
```
这样的时间复杂度就变成了 $O(2^{\frac{n}{2}})$，加上 CDQ 的复杂度就变成了 $O(2^{\frac{n}{2}}m\log m)$，完全跑得过去。

其他的就是 CDQ 的板子了，具体看代码吧。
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
constexpr int N=100000+10,inf=0x3f3f3f3f3f3f3f3f;
constexpr double eps=1e-9;
int n,m,w,dif[N],f[N],g[610][610];
struct node{
	int mask,val,dif,id;
	inline bool operator<(const node &_)const{
		return dif>_.dif;
	}
}a[N],tmp[N];
inline void add(int x,int k){
	int gw=(x>>9),dw=(x&511);
	if(n<=9){
		g[0][dw]=max(g[0][dw],k);
		return;
	}
	for(int i=gw;;i=(i+1)|gw){
		g[i][dw]=max(g[i][dw],k);
		if(i==511) break;
	}
}
inline void clear(int x){
	int gw=(x>>9),dw=(x&511);
	if(n<=9){
		g[0][dw]=0;
		return;
	}
	for(int i=gw;;i=(i+1)|gw){
		g[i][dw]=0;
		if(i==511) break;
	}
}
inline int ask(int x){
	int gw=(x>>9),dw=(x&511),sum=0;
	for(int i=dw;;i=(i-1)&dw){
		sum=max(sum,g[gw][i]);
		if(!i) break;
	}
	return sum;
}
inline void CDQ(int l,int r){
	if(l==r) return;
	int mid=(l+r)>>1;
	CDQ(l,mid);
	sort(a+l,a+mid+1); sort(a+mid+1,a+r+1);
	int p1=l,p2=mid+1;
	for(int i=l;i<=r;i++){
		if(p2>r||(p1<=mid&&a[p1].dif+w>=a[p2].dif)) add(a[p1].mask,f[a[p1].id]),p1++;
		else f[a[p2].id]=max(f[a[p2].id],ask(a[p2].mask)+a[p2].val),p2++;
	}
	for(int i=l;i<=mid;i++) clear(a[i].mask);
	for(int i=l;i<=r;i++) tmp[a[i].id]=a[i];
	for(int i=l;i<=r;i++) a[i]=tmp[i];
	CDQ(mid+1,r);
}
signed main(){
	read(n,m,w);
	for(int i=1;i<=n;i++) read(dif[i]);
	for(int i=1,num;i<=m;i++){
		read(a[i].val,num);
		for(int j=1,x;j<=num;j++){
			read(x);
			a[i].mask|=(1<<(x-1));
			a[i].dif+=dif[x];
		}
		a[i].id=i; f[i]=a[i].val;
	}
	CDQ(1,m);
	int ans=0;
	for(int i=1;i<=m;i++) ans=max(ans,f[i]);
	writeln(ans);
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}
```
