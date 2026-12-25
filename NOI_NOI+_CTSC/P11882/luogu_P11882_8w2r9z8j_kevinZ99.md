# Subtask 2
非常简单我们直接开 20 个二维数组，然后修改的时候进行差分，最后判断一下哪一个大一些即可。

# Solution
可以延续上述的做法，首先我们要求的是**绝对众数**因此我们可以将颜色做拆位，一位一位的进行处理，由于必须要大于一半才能算绝对众数，所以仅仅考虑一位是没有影响的，因此我们直接沿用上述的做法即可，但是由于我们采用的是摩尔投票的方式所以最后需要使用二维树状数组进行验证。

# Code

```cpp
//Author:Kevin Z K Y
#include <bits/stdc++.h>
#define up(a,b,c) for(ll (a)=(b);(a)<=(c);(a)++)
#define dn(a,b,c) for(ll (a)=(b);(a)>=(c);(a)--)
#define fst first
#define sed second
using namespace std;
using us = unsigned short ;using ldb = long double ;
using ull = unsigned long long ;using ui = unsigned int ;
using ll = long long ;using hint = __int128 ;
using pii = pair<int,int> ;using pll = pair<ll,ll> ;
using pil = pair<int,ll> ;using vpil = vector<pil> ;
using vi = vector<int> ;using vl = vector<ll> ;
using vpi = vector<pii> ;using vpl = vector<pll> ;
using db = double ;namespace mystl{
	#define gc() getchar()
	#define Max(x,y) (((x)>(y))?(x):(y))
	#define Min(x,y) (((x)<(y))?(x):(y))
	#define Abs(x) (((x)<0)?(-(x)):(x))
	#define putline() cout<<"------------------------------\n"
	ll qpow(ll a , ll b , ll p) { if (a==0ll) return 0ll; ll c=1ll;
		while(b) { if(b & 1) c=a*c%p; a=a*a%p; b>>=1; } return c; }
	void exgcd(ll a,ll b,ll &cx,ll &cy){if(a % b ==0)cx = 0,cy = 1;
		else { exgcd( b , a % b , cy , cx) ; cy -= a / b * cx ; } }
	ll lcm ( ll x , ll y ){return x / std :: __gcd( x , y ) * y ; }
	template<typename T>void read(T&x) {x=0; bool f=false; char ch;
		ch = gc(); while(ch<'0'||ch>'9') f |= ( ch=='-') , ch=gc();
		while(ch>='0'&&ch<='9') x=x*10+ch-'0' , ch=gc(); x=f?-x:x;}
	template<typename T>void write(T x){char s[40];short d=0;T y=x;
		if(x<0) putchar('-'),y=-y;if(x==0){ putchar('0'); return; }
		while(y){s[++d]=y%10+'0';y/=10;}while(d>0)putchar(s[d--]);}
	template<typename T>void wris(T x,char c){write(x);putchar(c);}
}using namespace mystl;
const db eps=1e-6,PI=acos(-1);
namespace my{
	const int N=(int)(1005),QM=(int)(5e5+5);
	const int inf=(int)(1e9);
	int n,Q;
	struct Question{
		int x1,y1,x2,y2,c;
		ll k;
	}qu[QM];
	vector<Question>qc[QM];
	vector<pii>pos[QM];
	ll s[N][N][2];
	int ans[N][N];
	void init(){
		up(i,0,n+1)up(j,0,n+1)s[i][j][0]=s[i][j][1]=0;
	}
	void add(int x1,int y1,int x2,int y2,int c,ll k){
		s[x2+1][y2+1][c]+=k;s[x1][y1][c]+=k;
		s[x2+1][y1][c]-=k;s[x1][y2+1][c]-=k;
	}
	int Box[QM];
	vi have;
	ll c[N][N];
	int lb(int x){
		return x&(-x);
	}void add2d(int x,int y,ll v){
		for(int i=x;i<=n;i+=lb(i))for(int j=y;j<=n;j+=lb(j))c[i][j]+=v;
	}ll ask2d(int x,int y){
		ll z=0;for(int i=x;i;i-=lb(i))for(int j=y;j;j-=lb(j))z+=c[i][j];
		return z;
	}void addk(int x1,int y1,int x2,int y2,ll k){
		add2d(x2+1,y2+1,k);add2d(x1,y1,k);
		add2d(x2+1,y1,-k);add2d(x1,y2+1,-k);
	}
	void solve(){
		cin>>n>>Q;up(i,1,n)up(j,1,n)ans[i][j]=-1;
		up(i,1,Q)cin>>qu[i].x1>>qu[i].y1>>qu[i].x2>>qu[i].y2>>qu[i].c>>qu[i].k;
		up(i,1,Q)qc[qu[i].c].push_back(qu[i]);
		up(bit,0,19){init();
			up(i,1,Q)
				add(qu[i].x1,qu[i].y1,qu[i].x2,qu[i].y2,(qu[i].c>>bit)&1,qu[i].k);
			up(i,1,n)up(j,1,n)
				s[i][j][0]+=s[i][j-1][0]+s[i-1][j][0]-s[i-1][j-1][0],
				s[i][j][1]+=s[i][j-1][1]+s[i-1][j][1]-s[i-1][j-1][1];
			up(i,1,n)up(j,1,n)
				if(s[i][j][1]>s[i][j][0])ans[i][j]+=(1<<bit)+(ans[i][j]==-1);
		}
		up(i,1,n)up(j,1,n)
			if(ans[i][j]>=1&&ans[i][j]<=Q){
				pos[ans[i][j]].push_back({i,j});
				if(!Box[ans[i][j]])Box[ans[i][j]]++,have.push_back(ans[i][j]);
			}else ans[i][j]=-1; 
		init();
		up(i,1,Q)add(qu[i].x1,qu[i].y1,qu[i].x2,qu[i].y2,0,qu[i].k); // tot
		up(i,1,n)up(j,1,n)s[i][j][0]+=s[i-1][j][0]+s[i][j-1][0]-s[i-1][j-1][0];
		for(int&v:have){
			for(Question&p:qc[v])addk(p.x1,p.y1,p.x2,p.y2,p.k);
			for(pii&p:pos[v]){
				ll d=ask2d(p.fst,p.sed);
				if((d<<1)<=s[p.fst][p.sed][0])ans[p.fst][p.sed]=-1;	
			}for(Question&p:qc[v])addk(p.x1,p.y1,p.x2,p.y2,-p.k);
		}
		up(i,1,n)up(j,1,n)cout<<ans[i][j]<<" \n"[j==n];
	}
}
signed main(){
//  freopen("","r",stdin);
//  freopen("","w",stdout);
	ios::sync_with_stdio(false);cin.tie(nullptr);cout.tie(nullptr);
	int _=1;while(_--)my::solve();return 0;
}
/*
将颜色按照二进制位进行拆分，即 c -> 2(b1 b2 b3...b[logn]) 
超过一半即可。
修改：差分 ， 查询前缀和即可。
验证： 树状数组
*/
```
