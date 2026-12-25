提供一个 $\mathcal{O}(n \log{n} + nk)$ 的爆标做法。

这个题可以出 $n=2\times 10^{6}$ 好吧。

## 题意概括

给定 $n$ 个点 $(x,y,k)$ 其中 $x,y$ 是其位于二维平面的位置，$k$ 为点权，连接两点的代价是两点距离。

初始图是空的，求一个方案使得加入的边权最小的同时使得图满足。

对于每一个连通块，均能选出一个子点集使得其点权 $k$ 的和为 $K$ 的倍数。

## 思路总结

观察到类似于平面上的最小生成树，可以想到 Delaunay 三角剖分。

:::info[关于 Delaunay 三角剖分]

[oi-wiki](https://oi-wiki.org/geometry/triangulation/)

[P6362 题解](https://www.luogu.com.cn/article/w1ok244u)

:::

### 性质观察

平面上的最小生成树上的边必然是 Delaunay 三角剖分的边集的一个子集。

:::success[proof]
感性理解可以用下面的方式。严谨证明还是需要参考别的文章。

考虑一个图的最小生成树就是，给每一个环上删掉一个最大的边，同理套用在 Delaunay 三角剖分上，显然符合 Delaunay 三角剖分每一条边均是极小的这个性质。
:::

于是我们先 Delaunay 三角剖分，然后将剖分出来的边按照边权排序，然后使用并查集维护连通块和连通块的子集点权和和 $\bmod k$ 的关系即可，复杂度是 $\mathcal{O}(n \log{n}+nk)$ 的。

## 代码呈现

[加强版](https://www.luogu.com.cn/problem/U714355)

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
	constexpr int N=static_cast<int>(0),inf=static_cast<int>(1e9);
	struct dsu{
		int n,k;
		vi fa,siz;
		vector<ui>f;
		ui full;
		dsu(int N,int K):n(N),k(K),fa(N),siz(N,1),f(N,0){
			iota(fa.begin(),fa.end(),0);
			full=(1u<<k)-1;
		}
		int find(int x){
			while(fa[x]!=x)fa[x]=fa[fa[x]],x=fa[x];
			return x;
		}
		ui rot(ui x,int s)const{
			if(s==0)return x;
			return ((x<<s)|(x>>(k-s)))&full;
		}
		bool merge(int a,int b){
			a=find(a),b=find(b);
			if(a==b)return f[a]&1u;
			if(siz[a]<siz[b])swap(a,b);
			ui A=f[a],B=f[b],C=A|B;
			if(__builtin_popcount(A)<__builtin_popcount(B))swap(A,B);
			ui t=B;
			while(t){
				int s=__builtin_ctz(t);
				C|=rot(A,s);t&=(t-1);
			}
			fa[b]=a;siz[a]+=siz[b];f[a]=C;
			return C&1u;
		}
	};
	struct point{
		ll x,y;int city;
	};vector<point>p;
	pref hint cross(int a,int b,int c){
		hint x1=(hint)p[b].x-p[a].x;
		hint y1=(hint)p[b].y-p[a].y;
		hint x2=(hint)p[c].x-p[a].x;
		hint y2=(hint)p[c].y-p[a].y;
		return x1*y2-y1*x2;
	}
	struct question{
		int org,rot,nxt;
		question(){
			org=rot=nxt=-1;
		}
		question(int a,int b,int c){
			org=a,rot=b,nxt=c;
		}
	};
	vector<question>q;
	vi group;
	pref int rev(int e){
		return q[q[e].rot].rot;
	}
	pref int dest(int e){
		return q[rev(e)].org;
	}
	pref int lnext(int e){
		int r=q[e].rot;
		r=rev(r);r=q[r].nxt;
		return q[r].rot;
	}
	pref int oprev(int e){
		return q[q[q[e].rot].nxt].rot;
	}
	int make_edge(int a,int b){
		int s;
		if(group.size())s=group.back(),group.pop_back();
		else s=q.size(),q.resize(s+4);
		int e1=s,e2=s+1,e3=s+2,e4=s+3;
		q[e1]={a,e3,e1};q[e2]={b,e4,e2};
		q[e3]={-1,e2,e4};q[e4]={-1,e1,e3};
		return e1;
	}
	pref void splice(int a,int b){
		int x=q[q[a].nxt].rot,y=q[q[b].nxt].rot;
		swap(q[x].nxt,q[y].nxt);swap(q[a].nxt,q[b].nxt);
	}
	void del_edge(int e){
		int er=rev(e);
		splice(e,oprev(e));splice(er,oprev(er));
		group.push_back(e/4*4);
	}
	int connect_edge(int a,int b){
		int e=make_edge(dest(a),q[b].org);
		splice(e,lnext(a));splice(rev(e),b);
		return e;
	}
	pref bool left_of(int x,int e){
		return cross(x,q[e].org,dest(e))>0;
	}
	pref bool right_of(int x,int e){
		return cross(x,q[e].org,dest(e))<0;
	}
	pref hint len2(int u){
		return (hint)p[u].x*p[u].x+(hint)p[u].y*p[u].y;
	}
	pref hint det3(hint a1,hint a2,hint a3,hint b1,hint b2,hint b3,hint c1,hint c2,hint c3){
		return a1*(b2*c3-c2*b3)-a2*(b1*c3-c1*b3)+a3*(b1*c2-c1*b2);
	}
	pref bool in_circle(int a,int b,int c,int d){
		hint x=-det3(p[b].x,p[b].y,len2(b),p[c].x,p[c].y,len2(c),p[d].x,p[d].y,len2(d));
		x+=det3(p[a].x,p[a].y,len2(a),p[c].x,p[c].y,len2(c),p[d].x,p[d].y,len2(d));
		x-=det3(p[a].x,p[a].y,len2(a),p[b].x,p[b].y,len2(b),p[d].x,p[d].y,len2(d));
		x+=det3(p[a].x,p[a].y,len2(a),p[b].x,p[b].y,len2(b),p[c].x,p[c].y,len2(c));
		return x>0;
	}
	pii build_delaunay(int l,int r){
		if(r-l==1){
			int e=make_edge(l,r);
			return {e,rev(e)};
		}
		if(r-l==2){
			int a=make_edge(l,l+1),b=make_edge(l+1,r);
			splice(rev(a),b);
			hint cr=cross(l,l+1,r);
			if(!cr)return {a,rev(b)};
			int c=connect_edge(b,a);
			if(cr>0)return {a,rev(b)};
			return {rev(c),c};
		}
		int mid=(l+r)>>1;
		pii L=build_delaunay(l,mid),R=build_delaunay(mid+1,r);
		int ldo=L.fst,ldi=L.sed,rdi=R.fst,rdo=R.sed;
		while(1){
			if(left_of(q[rdi].org,ldi)){ldi=lnext(ldi);continue;}
			if(right_of(q[ldi].org,rdi)){rdi=q[rev(rdi)].nxt;continue;}
			break;
		}
		int basel=connect_edge(rev(rdi),ldi);
		if(q[ldi].org==q[ldo].org)ldo=rev(basel);
		if(q[rdi].org==q[rdo].org)rdo=basel;
		while(1){
			int lcand=q[rev(basel)].nxt;
			if(right_of(dest(lcand),basel)){
				while(in_circle(dest(basel),q[basel].org,dest(lcand),dest(q[lcand].nxt))){
					int t=q[lcand].nxt;del_edge(lcand);lcand=t;
				}
			}
			int rcand=oprev(basel);
			if(right_of(dest(rcand),basel)){
				while(in_circle(dest(basel),q[basel].org,dest(rcand),dest(oprev(rcand)))){
					int t=oprev(rcand);del_edge(rcand);rcand=t;
				}
			}
			bool lv=right_of(dest(lcand),basel),rv=right_of(dest(rcand),basel);
			if(!lv&&!rv)break;
			if(!lv||(rv&&in_circle(dest(lcand),q[lcand].org,q[rcand].org,dest(rcand))))basel=connect_edge(rcand,rev(basel));
			else basel=connect_edge(rev(basel),rev(lcand));
		}
		return {ldo,rdo};
	}
	struct edge{
		int u,v;ull d;
		bool operator<(const edge&o)const{return d<o.d;}
	};
	pref ull dis2(int a,int b){
		ll dx=p[a].x-p[b].x,dy=p[a].y-p[b].y;
		return (ull)((hint)dx*dx+(hint)dy*dy);
	}
	vector<edge> get_delaunay_edges(){
		int n=p.size();vector<edge>e;
		if(n<=1)return e;
		sort(p.begin(),p.end(),[](const point&a,const point&b){
			if(a.x!=b.x)return a.x<b.x;
			return a.y<b.y;
		});
		bool line=true;
		up(i,2,n-1)if(cross(0,1,i)){line=false;break;}
		if(line){
			e.reserve(n-1);
			up(i,1,n-1)e.push_back({p[i-1].city,p[i].city,dis2(i-1,i)});
			return e;
		}
		q.clear();group.clear();q.reserve(12*n+64);
		pii z=build_delaunay(0,n-1);
		int ldo=z.fst;
		vector<char>vis(q.size()),used((q.size()+3)>>2);
		vi st;st.reserve(6*n);st.push_back(ldo);e.reserve(3*n);
		while(st.size()){
			int x=st.back();st.pop_back();
			if(vis[x])continue;
			vis[x]=1;
			int er=rev(x),ne=q[x].nxt;
			if(!vis[er])st.push_back(er);
			if(!vis[ne])st.push_back(ne);
			int g=x>>2;
			if(!used[g]){
				used[g]=1;
				int a=q[x].org,b=dest(x);
				if(a>=0&&b>=0)e.push_back({p[a].city,p[b].city,dis2(a,b)});
			}
		}
		return e;
	}
	pref void SOLVE(){
		int n,k;cin>>n>>k;
		vl x(n),y(n),a(n);
		dsu d(n,k);
		up(i,0,n-1){
			cin>>x[i]>>y[i]>>a[i];
			d.f[i]=1u<<(a[i]%k);
			if(d.f[i]&1u){
				cout<<fixed<<setprecision(3)<<0.0<<'\n';
				return;
			}
		}
		vi id(n);iota(id.begin(),id.end(),0);
		sort(id.begin(),id.end(),[&](int a,int b){
			if(x[a]!=x[b])return x[a]<x[b];
			if(y[a]!=y[b])return y[a]<y[b];
			return a<b;
		});
		p.clear();p.reserve(n);
		for(int l=0;l<n;){
			int r=l+1;
			while(r<n&&x[id[r]]==x[id[l]]&&y[id[r]]==y[id[l]])++r;
			int rt=id[l];
			for(int j=l+1;j<r;++j){
				if(d.merge(rt,id[j])){
					cout<<fixed<<setprecision(3)<<0.0<<'\n';
					return;
				}
				rt=d.find(rt);
			}
			p.push_back({x[id[l]],y[id[l]],d.find(rt)});
			l=r;
		}
		vector<edge>e=get_delaunay_edges();
		sort(e.begin(),e.end());
		for(const edge&t:e){
			if(d.merge(t.u,t.v)){
				ldb ans=sqrt((ldb)t.d);
				cout<<fixed<<setprecision(3)<<ans<<'\n';
				return;
			}
		}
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
