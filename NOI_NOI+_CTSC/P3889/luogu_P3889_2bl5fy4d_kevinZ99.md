一堆带根号的东西！你确定当年能跑过？

似乎爆标了。随便实现都能最优解。

提供一个 $O(V\log{V}+(n+m)\log{n})$ 的做法。

## 题意概括

每次给定区间 $[l,r]$，在区间内、区间外各选一个位置，最大化两数的最大公约数：

$$
\operatorname{ans}(l,r)
=\max_{\substack{l\le i\le r\\j<l\text{ or }j>r}}
\gcd(a_i,a_j).
$$

若区间外没有位置，答案为 $0$。

## 思路总结

考虑建立 $n$ 个点的图，位置 $i$ 对应顶点 $i$ 其中边权是 $w(i,j)=\gcd(a_{i},a_{j})$ 一次询问考虑把点分成，区间内部的点和区间外部的点。两个部分之间的最大边权就是答案。

观察到完全图，但是我们并不需要保留所有的边。

**引理：任意一棵最大生成树，都保留原图任意一个割的最大跨割边权。**

:::success[proof]
考虑原图中最大跨割的边 $(x,y)$ 权值是 $w$ 最大生成树是 $T$。

当这条边存在于 $T$ 中，显然成立。

否则，观察到 $T$ 中 $x$ 到 $y$ 的路径上每一条边的边权都至少为 $w$。否则可以删掉后替换。

由于 $x,y$ 在割的两边，这条路径一定经过至少一条跨过割的边，因此跨过割的边至少为 $w$ 同时发现树上的边是原图的边，于是无边会大于 $w$ 于是得证。
:::

接下来考虑如何构造最大生成树。

对于每一个出现过的数值 $x$ 考虑类似并查集的形式，我们为每一个数字选出一个代表 $p_{x}$ 同时为其他的 $x$ 均向 $p_{x}$ 链接一条边。

这些边必然会在最大生成树中。

接下来考虑枚举倍数。

同一个值仅仅访问一遍。

具体的，遍历 $d=V$ 到 $1$ 依次遍历。

每一次考虑枚举 $kd$ 中实际出现的数值。

选择第一个点作为关键点，奖其余数值依次尝试用并查集与关键点合并，成功就连 $d$ 的边。

这样构造的就是最大的了，其实感性理解就是跑了一个 kruskal 而已。

考虑记一条树边为 $(u,v,w)$ 保证 $u<v$ 考虑两种情况。

$$u < l \le v \le r$$

$$l \le u \le r < v$$

分别做两边扫描线。

这个没啥好说的，就是一个线段树。

## 代码呈现

:::success[AC code]
```cpp
//Author:kevinZ99
#include <bits/stdc++.h>
#define up(a,b,c) for(int (a)=(b);(a)<=(c);++(a))
#define dn(a,b,c) for(int (a)=(b);(a)>=(c);--(a))
#define fst first
#define sed second
#define pref static inline
using namespace std;using hint=__int128;using uhint=unsigned __int128;
using us=unsigned short;using ui=unsigned int;using ll=long long;using ull=unsigned long long;
using db=double;using ldb=long double;using pii=pair<int,int>;using pll=pair<ll,ll>;
using pil=pair<int,ll>;using pli=pair<ll,int>;using vi=vector<int>;using vl=vector<ll>;
using vpi=vector<pii>;using vpl=vector<pll>;using vpil=vector<pil>;using vpli=vector<pli>;
ostream& out128(ostream&,uhint,bool);ostream& operator<<(ostream&,hint);ostream& operator<<(ostream&,uhint);
namespace mystl{
	const int SI=1<<22,SO=1<<20;pref size_t fr(void*p,size_t n){
#ifdef __linux__
		return fread_unlocked(p,1,n,stdin);
#else
		return fread(p,1,n,stdin);
#endif
	}
	unsigned char mp[1<<16];struct Init{Init(){memset(mp,255,sizeof mp);for(unsigned i=0;i<10;++i)for(unsigned j=0;j<10;++j){unsigned char s[2]={static_cast<unsigned char>('0'+i),static_cast<unsigned char>('0'+j)};uint16_t x;memcpy(&x,s,2);mp[x]=static_cast<unsigned char>(i*10+j);}}}init;
	pref unsigned pv(const char*p){uint16_t x;memcpy(&x,p,2);return mp[x];}
	struct IB:streambuf{
		char b[SI];bool eofed=false;IB(){setg(b,b,b);}
		int_type underflow()override{if(gptr()<egptr())return traits_type::to_int_type(*gptr());size_t n=fr(b,SI);if(!n)return traits_type::eof();setg(b,b,b+n);return traits_type::to_int_type(*gptr());}
		inline void commit(char*p){gbump(static_cast<int>(p-gptr()));}
		inline bool refill(char*&p,char*&e){commit(p);if(traits_type::eq_int_type(underflow(),traits_type::eof())){eofed=true;return false;}p=gptr();e=egptr();return true;}
		inline bool head(char*&p,char*&e,bool&neg){eofed=false;for(;;){while(p<e&&static_cast<unsigned char>(*p)<=32)++p;if(p<e)break;if(!refill(p,e))return false;}neg=false;if(*p=='-'||*p=='+'){neg=*p=='-';++p;if(p==e&&!refill(p,e))return false;}return true;}
		template<class T,class U>inline bool slow(T&x,bool neg,char*&p,char*&e){U y=0;bool ok=false;for(;;){while(p<e){unsigned c=static_cast<unsigned char>(*p)-static_cast<unsigned>('0');if(c>9){commit(p);if(!ok)return false;x=neg?static_cast<T>(U(0)-y):static_cast<T>(y);return true;}ok=true;y=static_cast<U>(y*10+c);++p;}if(!refill(p,e)){if(!ok)return false;x=neg?static_cast<T>(U(0)-y):static_cast<T>(y);return true;}}}
		template<class T,class U,int K>inline bool num(T&x){x=0;char*p=gptr(),*e=egptr();bool neg;if(!head(p,e,neg))return false;if(e-p<2*K+1)return slow<T,U>(x,neg,p,e);U y=0;bool ok=false;for(int i=0;i<K;++i){unsigned v=pv(p);if(v>=255)break;ok=true;y=static_cast<U>(y*100+static_cast<U>(v));p+=2;}unsigned c=static_cast<unsigned char>(*p)-static_cast<unsigned>('0');if(c<=9){ok=true;y=static_cast<U>(y*10+c);++p;}commit(p);if(!ok)return false;x=neg?static_cast<T>(U(0)-y):static_cast<T>(y);return true;}
		inline bool read(short&x){return num<short,unsigned short,5>(x);}inline bool read(us&x){return num<us,us,5>(x);}inline bool read(int&x){return num<int,unsigned,5>(x);}inline bool read(unsigned&x){return num<unsigned,unsigned,5>(x);}inline bool read(long&x){return sizeof(long)<=4?num<long,unsigned long,5>(x):num<long,unsigned long,10>(x);}inline bool read(unsigned long&x){return sizeof(unsigned long)<=4?num<unsigned long,unsigned long,5>(x):num<unsigned long,unsigned long,10>(x);}inline bool read(ll&x){return num<ll,ull,10>(x);}inline bool read(ull&x){return num<ull,ull,10>(x);}inline bool read(hint&x){return num<hint,uhint,20>(x);}inline bool read(uhint&x){return num<uhint,uhint,20>(x);}
		inline bool read(char&x){x=0;eofed=false;char*p=gptr(),*e=egptr();for(;;){while(p<e&&static_cast<unsigned char>(*p)<=32)++p;if(p<e){x=*p++;commit(p);return true;}if(!refill(p,e))return false;}}
		inline bool read(string&x){eofed=false;x.clear();char*p=gptr(),*e=egptr();for(;;){while(p<e&&static_cast<unsigned char>(*p)<=32)++p;if(p<e)break;if(!refill(p,e))return false;}for(;;){char*q=p;while(q<e&&static_cast<unsigned char>(*q)>32)++q;x.append(p,static_cast<size_t>(q-p));p=q;if(p<e){commit(p);return true;}if(!refill(p,e))return true;}}
		template<class T>inline bool fp(T&x){x=0;string s;if(!read(s))return false;return cv(s.c_str(),x);}static inline bool cv(const char*s,float&x){char*e=nullptr;x=strtof(s,&e);return e!=s&&*e==0;}static inline bool cv(const char*s,double&x){char*e=nullptr;x=strtod(s,&e);return e!=s&&*e==0;}static inline bool cv(const char*s,long double&x){char*e=nullptr;x=strtold(s,&e);return e!=s&&*e==0;}
	}ib;
	struct OB:streambuf{
		char b[SO];OB(){setp(b,b+SO);}~OB(){sync();}
		int sync()override{size_t n=static_cast<size_t>(pptr()-pbase());if(n&&fwrite(b,1,n,stdout)!=n)return -1;setp(b,b+SO);return 0;}
		int_type overflow(int_type c=traits_type::eof())override{if(sync())return traits_type::eof();if(!traits_type::eq_int_type(c,traits_type::eof()))*pptr()=traits_type::to_char_type(c),pbump(1);return traits_type::not_eof(c);}
		inline void pc(char c){if(pptr()==epptr()&&traits_type::eq_int_type(overflow(),traits_type::eof()))return;*pptr()=c;pbump(1);}inline void ps(const char*s,size_t n){while(n){size_t k=static_cast<size_t>(epptr()-pptr());if(!k){if(traits_type::eq_int_type(overflow(),traits_type::eof()))return;k=static_cast<size_t>(epptr()-pptr());}k=min(k,n);memcpy(pptr(),s,k);pbump(static_cast<int>(k));s+=k;n-=k;}}
	}ob;
	struct FastIn:istream{
		FastIn():istream(&ib){}using istream::operator>>;template<class T>inline FastIn&go(T&x){if(!ib.read(x))setstate(ib.eofed?ios::eofbit|ios::failbit:ios::failbit);else if(ib.eofed)setstate(ios::eofbit);return *this;}inline FastIn&operator>>(short&x){return go(x);}inline FastIn&operator>>(us&x){return go(x);}inline FastIn&operator>>(int&x){return go(x);}inline FastIn&operator>>(unsigned&x){return go(x);}inline FastIn&operator>>(long&x){return go(x);}inline FastIn&operator>>(unsigned long&x){return go(x);}inline FastIn&operator>>(ll&x){return go(x);}inline FastIn&operator>>(ull&x){return go(x);}inline FastIn&operator>>(hint&x){return go(x);}inline FastIn&operator>>(uhint&x){return go(x);}inline FastIn&operator>>(char&x){return go(x);}inline FastIn&operator>>(string&x){return go(x);}inline FastIn&operator>>(float&x){if(!ib.fp(x))setstate(ios::failbit);return *this;}inline FastIn&operator>>(double&x){if(!ib.fp(x))setstate(ios::failbit);return *this;}inline FastIn&operator>>(long double&x){if(!ib.fp(x))setstate(ios::failbit);return *this;}inline FastIn&operator>>(bool&x){int y=0;go(y);x=y!=0;return *this;}
	}fin;
	struct FastOut:ostream{
		FastOut():ostream(&ob){}using ostream::operator<<;template<class U>inline FastOut&uo(U x){char s[64];int n=0;do{s[n++]=static_cast<char>('0'+static_cast<unsigned>(x%10));x/=10;}while(x);while(n)ob.pc(s[--n]);return *this;}template<class T>inline FastOut&so(T x){if(width()!=0){static_cast<ostream&>(*this)<<x;return *this;}typedef typename make_unsigned<T>::type U;U y;if(x<0){ob.pc('-');y=U(0)-static_cast<U>(x);}else y=static_cast<U>(x);return uo(y);}template<class T>inline FastOut&un(T x){if(width()!=0){static_cast<ostream&>(*this)<<x;return *this;}return uo(x);}
		inline FastOut&operator<<(short x){return so(x);}inline FastOut&operator<<(us x){return un(x);}inline FastOut&operator<<(int x){return so(x);}inline FastOut&operator<<(unsigned x){return un(x);}inline FastOut&operator<<(long x){return so(x);}inline FastOut&operator<<(unsigned long x){return un(x);}inline FastOut&operator<<(ll x){return so(x);}inline FastOut&operator<<(ull x){return un(x);}inline FastOut&operator<<(bool x){if(width()!=0){static_cast<ostream&>(*this)<<x;return *this;}ob.pc(x?'1':'0');return *this;}inline FastOut&operator<<(char c){if(width()!=0){static_cast<ostream&>(*this)<<c;return *this;}ob.pc(c);return *this;}inline FastOut&operator<<(const char*s){if(width()!=0){static_cast<ostream&>(*this)<<s;return *this;}ob.ps(s,strlen(s));return *this;}inline FastOut&operator<<(const string&s){if(width()!=0){static_cast<ostream&>(*this)<<s;return *this;}ob.ps(s.data(),s.size());return *this;}inline FastOut&operator<<(float x){static_cast<ostream&>(*this)<<x;return *this;}inline FastOut&operator<<(double x){static_cast<ostream&>(*this)<<x;return *this;}inline FastOut&operator<<(long double x){static_cast<ostream&>(*this)<<x;return *this;}
		inline FastOut&operator<<(hint x){if(width()!=0){static_cast<ostream&>(*this)<<x;return *this;}uhint y;if(x<0){ob.pc('-');y=uhint(0)-static_cast<uhint>(x);}else y=static_cast<uhint>(x);return uo(y);}inline FastOut&operator<<(uhint x){if(width()!=0){static_cast<ostream&>(*this)<<x;return *this;}return uo(x);}FastOut&operator<<(ios_base&(*f)(ios_base&)){f(*this);return *this;}FastOut&operator<<(ostream&(*f)(ostream&)){f(*this);return *this;}FastOut&operator<<(ios&(*f)(ios&)){f(*this);return *this;}
	}fout;
}
ostream& out128(ostream&out,uhint x,bool neg){char s[48];int n=0;do{s[n++]=static_cast<char>('0'+static_cast<unsigned>(x%10));x/=10;}while(x);streamsize w=out.width(0),k=max<streamsize>(0,w-n-neg);char f=out.fill();ios::fmtflags a=out.flags()&ios::adjustfield;if(a==ios::left){if(neg)out.put('-');while(n)out.put(s[--n]);while(k--)out.put(f);}else if(a==ios::internal&&neg){out.put('-');while(k--)out.put(f);while(n)out.put(s[--n]);}else{while(k--)out.put(f);if(neg)out.put('-');while(n)out.put(s[--n]);}return out;}
ostream& operator<<(ostream&out,hint x){bool neg=x<0;return out128(out,neg?uhint(0)-static_cast<uhint>(x):static_cast<uhint>(x),neg);}ostream& operator<<(ostream&out,uhint x){return out128(out,x,false);}
#define cin mystl::fin
#define cout mystl::fout
namespace my{
	const int N=1e5+5,inf=1000000000;template<typename T>pref T Min(T x,T y){return x<y?x:y;}template<typename T>pref T Max(T x,T y){return x>y?x:y;}template<typename T>pref T Abs(T x){return x<0?-x:x;}
	int n,m,V;
	int a[N],pos[N],fa[N],rk[N];
	int headl[N],headr[N],ecnt;
	int eu[N],ev[N],ew[N];
	int nxtl[N],nxtr[N];
	int qheadl[N],qheadr[N],ql[N],qr[N];
	int qnxtl[N],qnxtr[N],ans[N],seg[N<<2],base;
	int find(int x){
		return fa[x]==x?x:fa[x]=find(fa[x]);
	}
	pref bool merge(int x,int y){
		x=find(x),y=find(y);
		if(x==y)return false;
		if(rk[x]<rk[y])x^=y^=x^=y;
		fa[y]=x;
		if(rk[x]==rk[y])rk[x]++;
		return true;
	}
	pref void add(int x,int y,int w){
		if(x>y)x^=y^=x^=y;
		ecnt++;
		eu[ecnt]=x,ev[ecnt]=y,ew[ecnt]=w;
		nxtl[ecnt]=headl[x],headl[x]=ecnt;
		nxtr[ecnt]=headr[y],headr[y]=ecnt;
	}
	pref void build(){
		V=ecnt=0;
		up(i,1,n)V=Max(V,a[i]);
		fill(pos,pos+V+1,0);
		fill(rk,rk+V+1,0);
		fill(headl,headl+n+1,0);
		fill(headr,headr+n+1,0);
		up(v,1,V)fa[v]=v;
		up(i,1,n){
			if(pos[a[i]])add(pos[a[i]],i,a[i]);
			else pos[a[i]]=i;
		}
		dn(d,V,1){
			int fst=0;
			for(int v=d;v<=V;v+=d){
				if(!pos[v])continue;
				if(!fst)fst=v;
				else if(merge(fst,v))
					add(pos[fst],pos[v],d);
			}
		}
	}
	pref void update(int x,int w){
		x+=base-1;
		seg[x]=Max(seg[x],w);
		for(x>>=1;x;x>>=1)
			seg[x]=Max(seg[x<<1],seg[x<<1|1]);
	}
	pref int query(int l,int r){
		int ret=0;
		for(l+=base-1,r+=base-1;l<=r;l>>=1,r>>=1){
			if(l&1)ret=Max(ret,seg[l++]);
			if(!(r&1))ret=Max(ret,seg[r--]);
		}
		return ret;
	}
	pref void SOLVE(){
		cin>>n;
		up(i,1,n)cin>>a[i];
		cin>>m;
		up(i,1,m)cin>>ql[i]>>qr[i];
		build();
		fill(qheadl,qheadl+n+1,0);
		fill(qheadr,qheadr+n+1,0);
		fill(ans,ans+m+1,0);
		up(i,1,m)
			qnxtl[i]=qheadl[ql[i]],qheadl[ql[i]]=i,
			qnxtr[i]=qheadr[qr[i]],qheadr[qr[i]]=i;
		base=1;
		while(base<n)base<<=1;
		fill(seg,seg+(base<<1),0);
		up(l,1,n){
			for(int e=headl[l-1];e;e=nxtl[e])
				update(ev[e],ew[e]);
			for(int id=qheadl[l];id;id=qnxtl[id])
				ans[id]=query(l,qr[id]);
		}
		fill(seg,seg+(base<<1),0);
		dn(r,n,1){
			if(r<n)
				for(int e=headr[r+1];e;e=nxtr[e])
					update(eu[e],ew[e]);
			for(int id=qheadr[r];id;id=qnxtr[id])
				ans[id]=Max(ans[id],query(ql[id],r));
		}
		up(i,1,m)cout<<ans[i]<<'\n';
	}
}
int main(){my::SOLVE();return 0;}
```
:::
