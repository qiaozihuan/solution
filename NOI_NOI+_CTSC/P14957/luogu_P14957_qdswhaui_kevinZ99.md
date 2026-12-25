## 二维数点

有 $(a_{i},b_{i})$ 两个值，每一次询问 $(x,y)$ 找到 $a_{i} \le x,b_{i} \le y$ 的个数。

首先我们考虑按照 $a$ 数组排序，则我们现在变成了一个一维数点，所以我们考虑使用树状数组维护即可。

## 三维数点

有 $(a_{i},b_{i},c_{i})$ 两个值，每一次询问 $(A,B,C)$ 找到 $a_{i} \le A,b_{i} \le B,c_{i} \le C$ 的个数。

对于这些高维数点的问题，我们常常是先按照第一个关键值排序，于时我们按照 $a$ 排序，则我们现在只需要解决一个动态的二维数点的问题，接下来我们有几种做法。

1、树套树，我们考虑树状数组套线段树即可。

2、我们考虑分治，对于区间 $[l,r]$ 则我们对 $mid$ 分治，于是我们发现 $x_{[l,mid]} \le x_{[mid+1,r]}$ 这个是必然的，因为我们在外面进行了排序。

则我们考虑对于 $[l,mid]$ 和 $[mid+1,r]$ 分别对于 $b$ 值进行排序，而我们考虑枚举 $[mid+1,r]$ 中的一个询问，然后用双指针动态加入 $[l,mid]$ 的点，最后一维的 $c$ 使用树状数组。

这被我们称之为 cdq 分治。

## 四维数点

我们考虑 cdq 套 cdq 分治。

我们仍然对所有的点和询问离线。

然后我们对于 $a$ 排序，接下来我们需要解决一个动态三维数点。

我们仍然对 $b$ 进行 cdq 分治，接下来就是要一个二维数点。仍然有两种做法。

1、树套树。

2、在一次进行 cdq 分治，因为我们 cdq 分治就是在解决一个二维数点的问题，所以我们再一次进行分治。

复杂度是 $O(n \log ^3 {n})$

在这一题中，是大于号，可以对询问进行差分。

## k 维数点

我们发现 $k$ 维数点问题就是套 $k-2$ 层 cdq 分治。

我们推一推复杂度吧！

对于第 $i$ 次 cdq 是有 $\log {n}$ 层的，对于每一层我们还有 $k-i$ 次 cdq 分治。而对于每一层，对于每一个区间执行 $k-i$ 次 cdq 分治的总复杂度就是 $\mathcal{O}(n \log ^{k-i} {n})$ 的。

一直执行到第 $k-2$ 次 cdq 我们就是动态解决一个一维数点也就是 $\mathcal{O}(n \log {n})$ 的。

当然了还有一种更加简单的理解方式。

就是 $k$ 维线段树的一次修改的复杂度是 $\mathcal{O}(\log ^ {k-1} {n})$ 的。

代码还没写完喵！

推荐大家把第二维里的排序改成归并合并。

:::info[代码]
```cpp
//Author:Kevin Z K Y
#include <bits/stdc++.h>
#define up(a,b,c) for(int (a)=(b);(a)<=(c);(a)++)
#define dn(a,b,c) for(int (a)=(b);(a)>=(c);(a)--)
#define fst first
#define sed second
#define Max(x,y) (((x)>(y))?(x):(y))
#define Min(x,y) (((x)<(y))?(x):(y))
#define Abs(x) (((x)<0)?(-(x)):(x))
#define gc() p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<12,stdin),p1==p2)?EOF:*p1++
using namespace std; using hint = __int128;using pii = pair< int , int > ;
using us = unsigned short ;using ldb  = long double ;using ll = long long;
using ull= unsigned long long;using ui=unsigned int;using pll=pair<ll,ll>;
using pil= pair<int,ll> ;using vpil   = vector<pil>;using vl = vector<ll>;
using pli= pair<ll,int>;using vpli    = vector<pli>;using vi =vector<int>;
using vpi= vector< pii > ;using vpl   = vector<pll> ; using db =  double ;
namespace mystl{
	char buf[1<<20], *p1=buf, *p2=buf, sr[1<<23], z[23], nc;int C=-1 ,Z=0;
	template <typename T> inline void read ( T & x ) { bool flag = false ;
		while( nc = gc() ,(nc<48||nc>57) && nc!=-1)flag|=(nc==45);x=nc-48;
		while(nc=gc(),47<nc&&nc<58)x=(x<<3)+(x<<1)+(nc^48); if(flag)x=-x;}
	template <  typename T , typename ... Args_Arrays_Typename_KevinZ99  >
	void read(T&x,Args_Arrays_Typename_KevinZ99&...a){read(x);read(a...);}
	inline void ot(  )  {  fwrite( sr , 1 , C + 1, stdout ) ;  C = - 1 ; }
	inline void flush( ) { if ( C > 1<<22 ) ot() ; } template <typename T>
	inline void write(T x,char t){ int y = 0 ; if ( x < 0 ) y = 1, x = -x;
		while( z [ ++ Z ] = x % 10 + 48 , x /= 10) ; if( y ) z[ ++Z ]='-';
		while( sr[ ++ C ] = z[ Z ] , -- Z ) ; sr [ ++C ] = t ; flush() ; }
	inline ll qpow(ll a , ll b , ll p) { if (a==0ll) return 0ll; ll c=1ll;
		   	  while(b) { if(b & 1) c=a*c%p; a=a*a%p; b>>=1; } return c ; }
	void exgcd ( ll a , ll b , ll & cx , ll & cy){if(a % b==0)cx = 0,cy=1;
		   		else { exgcd( b , a % b , cy , cx) ; cy -= a / b * cx ; }}
	inline ll inv(ll a,ll p){ll x=0, y=0;exgcd(a,p,x,y);return (x%p+p)%p;}
	inline ll lcm ( ll x , ll y ){return x / std :: __gcd( x , y ) * y ; }
}using namespace mystl;
namespace my{
	constexpr int N=(int)(4e5+5),P=998244353;
	constexpr int inf=(int)(1e9);
	struct node{
		int a,b,c,d,id;
	}a[(N<<1)],b[(N<<1)];
	int n,Q,ans[N],d[(N<<1)],c[(N<<1)];
	inline void add(int x,int y){for(;x;x-=x&(-x))c[x]+=y;}
	inline int ask(int x){int y=0;for(;x<=n+Q;x+=x&(-x))y+=c[x];return y;}
	void cdq3d(int l,int r){
		if(l>=r)return ;
		int mid=(l+r)>>1;
		cdq3d(l,mid);cdq3d(mid+1,r);
		int i=l;
		up(j,mid+1,r){
			while(i<=mid&&b[i].c>=b[j].c){
				if(b[i].id<0)add(b[i].d,1);
				i++;
			}
			if(b[j].id>0)ans[b[j].id]+=ask(b[j].d);
		}
		up(j,l,i-1)if(b[j].id<0)add(b[j].d,-1);
		inplace_merge(b+l,b+1+mid,b+1+r,[&](node x,node y){
			if(x.c==y.c){
				if(x.d==y.d)return x.id<y.id;
				else return x.d>y.d;
			}
			else return x.c>y.c;
		});
	}
	void cdq4d(int l,int r){
		if(l>=r)return ;
		int mid=(l+r)>>1;
		cdq4d(l,mid);cdq4d(mid+1,r);
		int idx=0;
		up(i,l,mid)if(a[i].id<0)b[++idx]=a[i];
		up(i,mid+1,r)if(a[i].id>0)b[++idx]=a[i];
		stable_sort(b+1,b+1+idx,[&](node x,node y){
			if(x.b==y.b){
				if(x.c==y.c){
					if(x.d==y.d)return x.id<y.id;
					else return x.d>y.d;
				}
				else return x.c>y.c;
			}
			return x.b<y.b;
		});
		cdq3d(1,idx);
	}
	inline void SOLVE(){
		read(n),read(Q);
		up(i,1,n)read(a[i].a,a[i].b,a[i].c,a[i].d),a[i].id=-i;
		up(i,1,Q)read(a[n+i].a,a[n+i].b,a[n+i].c,a[n+i].d),a[n+i].id=i;
		up(i,1,n+Q)d[i]=a[i].d;
		sort(d+1,d+1+n+Q);
		int m=unique(d+1,d+1+n+Q)-d-1;
		up(i,1,n+Q)a[i].d=lower_bound(d+1,d+1+m,a[i].d)-d;
		stable_sort(a+1,a+1+n+Q,[&](node x,node y){
			if(x.a==y.a){
				if(x.b==y.b){
					if(x.c==y.c){
						if(x.d==y.d)return x.id<y.id;
						else return x.d>y.d;
					}
					else return x.c>y.c;
				}
				else return x.b<y.b;
			}
			return x.a<y.a;
		});
		cdq4d(1,n+Q);
		up(i,1,Q)write(ans[i],'\n');
		ot();
	}
}
int main(){
//  freopen("","r",stdin);
//  freopen("","w",stdout);
	my::SOLVE();return 0;
}
/*

*/

```
:::
