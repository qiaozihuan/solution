为啥都用的树分块啊，这么麻烦干啥啊？

提供一个极其好写的重链剖分后链分块的回滚做法。

没刻意卡常直接跑到次优解了。

## 题意概括

给定一棵以 $1$ 为根的树，定义

$$
N(x,y)=\{v\mid v \in \operatorname{ancestor}(x) ,\ dep_v-dep_x<y\}.
$$

有 $m$ 个询问 $(x_i,y_i)$，要求从空集出发，通过“扩展到一个包含当前集合的邻域”和“撤销上一次扩展”两种操作，依次访问所有 $N(x_i,y_i)$。

一次扩展 $A\to B$ 的代价为

$$
|B|-|A|.
$$

撤销不产生代价。

要求总操作数不超过 $5m$，总代价不超过 $2.5\times10^9$。

## 思路总结

一般的思考方式看到了树上邻集容易想到树分块。

不过我们不是一般人。

先记 $x$ 的深度为 $dep_{x}$ 子树大小是 $siz_{x}$ 即可。

对于一个询问 $(x,y)$ 来说，其邻域为。

$$N(x,y)=\{ v \in \operatorname{subtree}(x) \mid dep_{v} < dep_{x} + y\}$$

考虑重链剖分。对于每一条重链，从上往下分块。

令其深度最小的块为 $u$ 深度最大的块为 $z$ 同时保证 $siz_{u}-siz_{z}\le B$。

其中 $B=\lceil \frac{n}{\sqrt{m}}\rceil$ 即可。

对于一块内的询问 $(x,y)$ 来说，由于 $z$ 为 $u$ 的后代。于是令 $r=\max(0,dep_{x}+y-dep_{z})$ 则有 $N(z,r)\subseteq N(x,y)$。

同时还有一个性质就是。

$$\mid N(x,y) - N(z,r) \mid \le siz_{x}-siz_{z} \le B$$

于是我们将同一个块内的询问按照 $dep_{x}+y$ 排序。

此时对应的 $r$ 就单调不降了。

于是我们可以写出答案的形式了。

维护当前的邻域 $N(z,r)$ 每一次先操作 `1 z r` 把公共的部分扩大，然后依次执行。

```
1 x y
3 id
2
```

其中一操作只会多插入 $B$ 个点。

处理完一个块再撤销掉所有的维护的公共部分就行了。

我们来分析一下代价。

首先临时扩展出去的代价容易发现是 $\mathcal{O}(mB)$ 的。

对于每一个块，其公共部分总代价不超过深度最大的块的字数大小。由于是重链剖分，所以有 $siz_{v}\le \frac{1}{2}siz_{u}$ 了。

同一个重链上相邻的子树大小至少下降了 $B$ 于是可以得到公共块的部分代价为 $\mathcal{O}(\frac{n^{2}}{B}+n \log{n})$ 的。

平衡后就是 $\mathcal{O}(n\sqrt{m}+n\log{n})$ 的。

容易发现操作次数是 $3m+2m$ 的显然不超过 $5m$ 于是可以通过。

不懂得话看看代码就能看懂了吧。

## 代码呈现

:::success[code]
```cpp
//Author:kevinZ99
#include <bits/stdc++.h>
#define up(a,b,c) for(int (a)=(b);(a)<=(c);(a)=-~(a))
#define dn(a,b,c) for(int (a)=(b);(a)>=(c);(a)=~-(a))
#define fst first
#define sed second
#define pref static inline
#define gc() p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<12,stdin),p1==p2)?EOF:*p1++
using namespace std; using hint = __int128;using pii = pair< int , int > ;
using us = unsigned short ;using ldb  = long double ;using ll = long long;
using ull= unsigned long long;using ui=unsigned int;using pll=pair<ll,ll>;
using pil= pair<int,ll> ;using vpil   = vector<pil>;using vl = vector<ll>;
using pli= pair<ll,int>;using vpli    = vector<pli>;using vi =vector<int>;
using vpi= vector< pii > ;using vpl   = vector<pll> ; using db =  double ;
namespace mystl{
	char buf[1<<20], *p1=buf, *p2=buf, sr[1<<23], z[23], nc;int C=-1 ,Z=0;
	template <typename T>pref void read ( T & x )    { bool flag = false ;
		while( nc = gc() ,(nc<48||nc>57) && nc!=-1)flag|=(nc==45);x=nc-48;
		while(nc=gc(),47<nc&&nc<58)x=(x<<3)+(x<<1)+(nc^48); if(flag)x=-x;}
	template <  typename T , typename ... Args_Arrays_Typename_KevinZ99  >
	void read(T&x,Args_Arrays_Typename_KevinZ99&...a){read(x);read(a...);}
	pref void ot(  )    {  fwrite( sr , 1 , C + 1, stdout ) ;  C = - 1 ; }
	pref void flush( )   { if ( C > 1<<22 ) ot() ; } template <typename T>
	pref void write(T x,char t)   { int y = 0 ; if ( x < 0 ) y = 1, x = -x;
		while( z [ ++ Z ] = x % 10 + 48 , x /= 10) ; if( y ) z[ ++Z ]='-';
		while( sr[ ++ C ] = z[ Z ] , -- Z ) ; sr [ ++C ] = t ; flush() ; }
	pref void write(char x)   {sr[C=-~C]=x;}pref void write(string s){for(
	char t:s)write(t);}pref ll qpow(ll a , ll b,ll p)   {if(a==0)return 0;
	ll c=1ll; while(b) { if(b & 1) c=a*c%p; a=a*a%p; b>>=1; } return c ; }
	pref ll lcm ( ll x , ll y )   {return x / std :: __gcd( x , y ) * y ;}
};
using namespace mystl;
namespace my{
	constexpr int P=static_cast<int>(998244353);
	pref void madd(int & x , int y)    { x = ( x + y >= P )?(x+y-P):(x+y);}
	pref int fmadd(int x , int y)    { return ( x + y >=P )?(x+y-P):(x+y);}
	pref void msub(int & x , int y)    { x = ( x < y ) ? (x-y+P) : (x-y); }
	pref int fmsub(int x , int y)    { return ( x < y ) ? (x-y+P) : (x-y);}
	pref void mmul ( int & x , int y )   { x = (int)( 1ll * x * y % P ) ; }
	pref int fmmul ( int x,int y )    { return (int)( 1ll * x * y % P ) ; }
	template<typename T>pref T Min(T x,T y)   {return (x<y)?(x):(y);}
	template<typename T>pref T Max(T x,T y)   {return (x>y)?(x):(y);}
	template<typename T>pref T Abs(T x)      {return (x<0)?(-x):(x);}
	constexpr int N=static_cast<int>(1e6+5),inf=static_cast<int>(1e9);
	struct Q{
		int x,y,d,id;
	};
	pref void SOLVE(){
		int n,m;
		read(n,m);
		vi fa(n+1),dep(n+1),siz(n+1,1);
		vi son(n+1),bel(n+1),anc(n+1);
		up(i,2,n)read(fa[i]),dep[i]=dep[fa[i]]+1;
		dn(i,n,2){
			int f=fa[i];
			siz[f]+=siz[i];
			if(!son[f]||siz[i]>siz[son[f]])son[f]=i;
		}
		int B=Max(1,(int)(n/sqrt(m))+1),cnt=0;
		up(i,1,n)
			if(i==1||son[fa[i]]!=i){
				for(int p=i;p;){
					int t=p,z=p;
					while(son[z]&&siz[t]-siz[son[z]]<=B)z=son[z];
					anc[++cnt]=z;
					for(int u=t;;u=son[u]){
						bel[u]=cnt;
						if(u==z)break;
					}
					p=son[z];
				}
			}
		vector<Q>q(m);
		up(i,0,m-1){
			read(q[i].x,q[i].y);
			q[i].d=dep[q[i].x]+q[i].y;
			q[i].id=i+1;
		}
		sort(q.begin(),q.end(),[&](Q a,Q b){
			int A=bel[a.x],B=bel[b.x];
			return A!=B?A<B:a.d<b.d;
		});
		int E=0;for(int i=0;i<m;){
			int b=bel[q[i].x],z=anc[b],lst=0,j=i;
			for(;j<m&&bel[q[j].x]==b;j++){
				int r=Max(0,q[j].d-dep[z]);
				if(r>lst)E++,lst=r;
			}i=j;
		}
		write(3*m+2*E,'\n');
		for(int i=0;i<m;){
			int b=bel[q[i].x],z=anc[b],lst=0,k=0,j=i;
			for(;j<m&&bel[q[j].x]==b;j++){
				int r=Max(0,q[j].d-dep[z]);
				if(r>lst){
					write("1 ");write(z,' ');
					write(r,'\n');lst=r;k++;
				}
				write(1,' ');write(q[j].x,' ');
				write(q[j].y,'\n');
				write(3,' ');write(q[j].id,'\n');
				write(2,'\n');
			}while(k--)write(2,'\n');i=j;
		}ot();
	}
}
int main(){
//  freopen("","r",stdin);
//  freopen("","w",stdout);

	ios::sync_with_stdio(false);cin.tie(nullptr);cout.tie(nullptr);

	int _=1;
//	read(_);
	while(_--)
		my::SOLVE();
	return 0;
}
```
:::
