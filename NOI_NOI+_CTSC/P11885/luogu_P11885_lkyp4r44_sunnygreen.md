$O(n \sqrt n)$ 做法，卡过了。

考虑倒着维护 $i$ 到 $j = i,i + 1, \dots ,n$ 的最短距离。

由于所有 $i < k < v_i$ 都满足 $v_k \le v_i$，因此当 $j \ge v_i$ 时，一定走 $v_i$，否则一定走 $i + 1$。

这个过程可以看作删去 $v_i$ 到其父亲的边，将 $i + 1$ 和 $v_i$ 的父亲设为 $i$ 并连一条边。要求的就是此时 $dep_j \le k \left (dep_i = 0 \right )$ 的 $j$ 的个数。

注意到这时 $v_i$ 的子树内一定有 $v_i,v_i + 1, \dots ,n$，否则一定存在 $k$ 满足 $i < k < v_i < v_k$，矛盾。

那么 $dep$ 的变化又可以转化为：$ \left [v_i,n \right ]$ 区间减 $dep_{v_i}$，$ \left [i + 1,n \right ]$ 区间加 $1$。

考虑分块，块长为 $B$。每块 $ \left [L,R \right ]$ 维护当前的 $dep$，按 $dep$ 排序后的 $id$ 以及 $pos$ 表示 $id_{ \left [L,pos \right ]}$ 的 $dep$ 均 $ \le k$。

散块重构时，把被修改的和未被修改的归并，可以做到 $O(nB)$。

整块修改时，注意到如果相同的 $dep$ 只出现一次，则 $+ 1$ 只会使 $pos - 1$，总势能至多增加 $O( \frac{n}{B} )$。同理，散块重构时总势能至多增加 $O(B)$。因此额外维护 $l_i,r_i$ 表示左右最后一个与 $i$ 相同的数，暴力跳 $pos$ 可以做到 $O(nB + \frac{n^2}{B})$。

询问容易做到 $O(nB + \frac{n^2}{B})$。因此取 $B = O( \sqrt n)$，可以做到 $O(n \sqrt n)$。

散块的重构常数比较大，因此最终取了 $B = 366$，最慢点 $1.13s$。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace Fread{const int SIZE=1<<16;char buf[SIZE],*S,*T;inline char getchar(){if(S==T){T=(S=buf)+fread(buf,1,SIZE,stdin);if(S==T)return'\n';}return *S++;}}namespace Fwrite{const int SIZE=1<<16;char buf[SIZE],*S=buf,*T=buf+SIZE;inline void flush(){fwrite(buf,1,S-buf,stdout);S=buf;}inline void putchar(char c){*S++=c;if(S==T)flush();}struct NTR{~NTR(){flush();}}ztr;}
#define getchar Fread::getchar
#define putchar Fwrite::putchar
int print_precision=10;bool print_T_endl=1;char print_between=' ';
template<typename T>struct is_char{static constexpr bool value=(std::is_same<T,char>::value||std::is_same<T,signed char>::value||std::is_same<T,unsigned char>::value);};template<typename T>struct is_integral_ex{static constexpr bool value=(std::is_integral<T>::value||std::is_same<T,__int128>::value)&&!is_char<T>::value;};template<typename T>struct is_floating_point_ex{static constexpr bool value=std::is_floating_point<T>::value||std::is_same<T,__float128>::value;};namespace Fastio{struct Reader;struct Writer;template<size_t id>struct read_tuple{template<typename...T>static void read(Reader&stream,std::tuple<T...>&x){read_tuple<id-1>::read(stream,x);stream>>get<id-1>(x);}};template<>struct read_tuple<0>{template<typename...T>static void read([[maybe_unused]]Reader&stream,[[maybe_unused]]std::tuple<T...>&x){}};template<size_t id>struct print_tuple{template<typename...T>static void print(Writer&stream,const std::tuple<T...>&x){print_tuple<id-1>::print(stream,x);putchar(print_between);stream<<get<id-1>(x);}};template<>struct print_tuple<1>{template<typename...T>static void print(Writer&stream,const std::tuple<T...>&x){stream<<get<0>(x);}};template<>struct print_tuple<0>{template<typename...T>static void print([[maybe_unused]]Writer&stream,[[maybe_unused]]const std::tuple<T...>&x){}};
struct Reader{template<typename T>typename std::enable_if_t<std::is_class<T>::value,Reader&>operator>>(T&x){for(auto &y:x)*this>>y;return *this;}template<typename...T>Reader&operator>>(std::tuple<T...>&x){read_tuple<sizeof...(T)>::read(*this,x);return *this;}template<typename T>typename std::enable_if_t<is_integral_ex<T>::value,Reader&>operator>>(T&x){char c=getchar();short f=1;while(c<'0'||c>'9'){if(c=='-')f*=-1;c=getchar();}x=0;while(c>='0'&&c<='9'){x=(x<<1)+(x<<3)+(c^48);c=getchar();}x*=f;return *this;}template<typename T>typename std::enable_if_t<is_floating_point_ex<T>::value,Reader&>operator>>(T&x){char c=getchar();short f=1,s=0;x=0;T t=0;while((c<'0'||c>'9')&&c!='.'){if(c=='-')f*=-1;c=getchar();}while(c>='0'&&c<='9'&&c!='.')x=x*10+(c^48),c=getchar();if(c=='.')c=getchar();else return x*=f,*this;while(c>='0'&&c<='9')t=t*10+(c^48),s++,c=getchar();while(s--)t/=10.0;x=(x+t)*f;return*this;}template<typename T>typename std::enable_if_t<is_char<T>::value,Reader&>operator>>(T&c){c=getchar();while(c=='\n'||c==' '||c=='\r')c=getchar();return *this;}Reader&operator>>(char*str){int len=0;char c=getchar();while(c=='\n'||c==' '||c=='\r')c=getchar();while(c!='\n'&&c!=' '&&c!='\r')str[len++]=c,c=getchar();str[len]='\0';return*this;}template<typename T1,typename T2>Reader&operator>>(std::pair<T1,T2>&x){*this>>x.first>>x.second;return *this;}Reader&operator>>(std::string&str){str.clear();char c=getchar();while(c=='\n'||c==' '||c=='\r')c=getchar();while(c!='\n'&&c!=' '&&c!='\r')str.push_back(c),c=getchar();return*this;}Reader(){}}cin;const char endl='\n';
struct Writer{typedef __int128 mxdouble;template<typename T>typename std::enable_if_t<std::is_class<T>::value,Writer&>operator<<(const T&x){for(auto q:x){*this<<q;if(!is_class<decltype(q)>::value)*this<<print_between;}if(!is_class<typename T::value_type>::value&&print_T_endl)*this<<'\n';return *this;}template<typename...T>Writer&operator<<(const std::tuple<T...>&x){print_tuple<sizeof...(T)>::print(*this,x);if(print_T_endl)*this<<'\n';return *this;}template<typename T>typename std::enable_if_t<is_integral_ex<T>::value,Writer&>operator<<(T x){if(x==0)return putchar('0'),*this;if(x<0)putchar('-'),x=-x;static int sta[45];int top=0;while(x)sta[++top]=x%10,x/=10;while(top)putchar(sta[top]+'0'),--top;return*this;}template<typename T>typename std::enable_if_t<is_floating_point_ex<T>::value,Writer&>operator<<(T x){if(x<0)putchar('-'),x=-x;x+=pow(10,-print_precision)/2;mxdouble _=x;x-=(T)_;static int sta[45];int top=0;while(_)sta[++top]=_%10,_/=10;if(!top)putchar('0');while(top)putchar(sta[top]+'0'),--top;putchar('.');for(int i=0;i<print_precision;i++)x*=10;_=x;while(_)sta[++top]=_%10,_/=10;for(int i=0;i<print_precision-top;i++)putchar('0');while(top)putchar(sta[top]+'0'),--top;return*this;}template<typename T>typename std::enable_if_t<is_char<T>::value,Writer&>operator<<(const T&c){putchar(c);return*this;}Writer&operator<<(char*str){int cur=0;while(str[cur])putchar(str[cur++]);return *this;}Writer&operator<<(const char*str){int cur=0;while(str[cur])putchar(str[cur++]);return*this;}template<typename T1,typename T2>Writer&operator<<(const std::pair<T1,T2>&x){*this<<x.first<<print_between<<x.second;if(print_T_endl)*this<<'\n';return *this;}Writer&operator<<(const std::string&str){int st=0,ed=str.size();while(st<ed)putchar(str[st++]);return*this;}Writer(){}}cout;}
#define cin Fastio::cin
#define cout Fastio::cout
#define endl Fastio::endl
#define il inline
#define fi first
#define se second
#define mk make_pair
#define eb emplace_back
#define rep(i,l,r) for(int i=(l); i<=(r); ++i)
#define rep_(i,l,r) for(int i=(l); i>=(r); --i)
typedef long long lr;
typedef unsigned long long ull;
typedef double db;
typedef pair<int,int> pii;
typedef vector<int> vi;
constexpr int mod1=998244353,mod2=1e9+7;
constexpr db pi=3.141592653589793,eps=1e-9;
constexpr int inf32=0x3f3f3f3f,Inf32=0xc0c0c0c0;
constexpr lr inf64=0x3f3f3f3f3f3f3f3f,Inf64=0xc0c0c0c0c0c0c0c0;
template<typename T>il T Max(T x,T y) { return (x>y)? x:y; }
template<typename T>il T Min(T x,T y) { return (x<y)? x:y; }
template<typename T>il T gcd(T x,T y) { return (!y)? x:gcd(y,x%y); }
template<typename T>il T Abs(T x) { return (x>0)? x:(-x); }
template<typename T>il T Rnd(T l,T r,mt19937_64 &eng)
{
	uniform_int_distribution<T> uid(l,r);
	return uid(eng);
}
mt19937_64 eng(chrono::high_resolution_clock::now().time_since_epoch().count());
using Int=const int&;
using U=unsigned;
constexpr int N=300100,B=366,C=N/B+5;
int n,k,c[N],a[N],b[N],A[N],l[N],r[N],pos[C],ans[N];
int bn,rev[N],br[C],tag[C],p1[B+5],p2[B+5];
il int Ask(int x) { return a[x]+tag[rev[x]]; }
il void Add(int L)
{
	int id=rev[L],cl=br[id-1]+1,cr=br[id],c1=0,c2=0;
	rep(i,L,cr)
		++a[i];
	rep(i,cl,cr)
		(b[i]<L)? p1[++c1]=b[i]:p2[++c2]=b[i];
	int x=1,y=1,z=cl;
	while(x<=c1&&y<=c2)
		(a[p1[x]]<=a[p2[y]])? b[z++]=p1[x++]:b[z++]=p2[y++];
	while(x<=c1)
		b[z++]=p1[x++];
	while(y<=c2)
		b[z++]=p2[y++];
	rep(i,cl,cr)
		A[i]=a[b[i]];
	l[cl]=cl;
	rep(i,cl+1,cr)
		l[i]=(A[i]==A[i-1])? l[i-1]:i;
	r[cr]=cr;
	rep_(i,cr-1,cl)
		r[i]=(A[i]==A[i+1])? r[i+1]:i;
	while(pos[id]>=cl&&A[pos[id]]>k-tag[id])
		pos[id]=l[pos[id]]-1;
	rep(i,id+1,bn)
	{
		++tag[i];
		if(pos[i]>br[i-1]&&A[pos[i]]>k-tag[i])
			pos[i]=l[pos[i]]-1;
	}
}
il void Del(int L,int w)
{
	int id=rev[L],cl=br[id-1]+1,cr=br[id],c1=0,c2=0;
	rep(i,L,cr)
		a[i]-=w;
	rep(i,cl,cr)
		(b[i]<L)? p1[++c1]=b[i]:p2[++c2]=b[i];
	int x=1,y=1,z=cl;
	while(x<=c1&&y<=c2)
		(a[p1[x]]<=a[p2[y]])? b[z++]=p1[x++]:b[z++]=p2[y++];
	while(x<=c1)
		b[z++]=p1[x++];
	while(y<=c2)
		b[z++]=p2[y++];
	rep(i,cl,cr)
		A[i]=a[b[i]];
	l[cl]=cl;
	rep(i,cl+1,cr)
		l[i]=(A[i]==A[i-1])? l[i-1]:i;
	r[cr]=cr;
	rep_(i,cr-1,cl)
		r[i]=(A[i]==A[i+1])? r[i+1]:i;
	while(pos[id]<br[id]&&A[pos[id]+1]<=k-tag[id])
		pos[id]=r[pos[id]+1];
	rep(i,id+1,bn)
	{
		tag[i]-=w;
		while(pos[i]<br[i]&&A[pos[i]+1]<=k-tag[i])
			pos[i]=r[pos[i]+1];
	}
}
il int Query(int L)
{
	int id=rev[L],s=0;
	rep(i,L,br[id])
		if(Ask(i)<=k)
			++s;
	rep(i,id+1,bn)
		s+=pos[i]-br[i-1];
	return s;
}
il void Solve()
{
	cin>>n>>k,ans[n]=1;
	rep(i,1,n-1)
		cin>>c[i];
	bn=(n+B-1)/B;
	rep(i,1,bn)
	{
		br[i]=Min(i*B,n),pos[i]=br[i];
		rep(j,br[i-1]+1,br[i])
			rev[j]=i,b[j]=j,l[j]=br[i-1]+1,r[j]=br[i];
	}
	rep_(i,n-1,1)
	{
		if(c[i]!=i+1)
			Del(c[i],Ask(c[i]));
		Add(i+1),ans[i]=Query(i);
	}
	rep(i,1,n)
		cout<<ans[i]<<' ';
	cout<<'\n';
	cerr<<clock()<<'\n';
}
int main()
{
#ifdef LOCAL
	string fpre="test",isuf="in",osuf="out";
	assert(freopen((fpre+"."+isuf).c_str(),"r",stdin));
	assert(freopen((fpre+"."+osuf).c_str(),"w",stdout));
#endif
	int T=1;
	while(T--)
		Solve();
	return 0;
}
```
