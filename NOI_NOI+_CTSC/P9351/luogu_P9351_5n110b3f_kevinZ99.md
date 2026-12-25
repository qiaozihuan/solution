考虑使用 01bfs 即可。但其实我更喜欢称它为大步小步 bfs 即将一个大步骤拆成若干小步骤进行 bfs 可以达到减少“边”的数量的作用。

简单的首先我们考虑若涂改了一次正方形会有什么影响，首先我们在这个 $ n \times n $ 的正方形中可以随便走动，且只可以上下左右走动 $ 2 \times ( n - 1 ) $ 次，为什么呢？

因为在正方形内可以随意地走动，且“回头”没有意义，因为反复走过相同地位置是属于刷微信步数行为，对走到终点没有帮助，除非终点在正方形内。

因此我们考虑将一次涂改，转化为 $ n - 1 $ 次随意地走动，注意这里地随意走动是可以斜着走的，也就是说在 $ n - 1 $ 次内必然走出正方形。

所以这里的一大步就是涂改正方形，一小步就是在正方形内的走动。

在考虑如何将涂改的次数减少到最小，相信对于聪明的你们应该都会了吧！

我们考虑使用一个双端队列，若需要新涂改一个正方形那么就放到队尾，若不涂改就放到对头，每一次 bfs 中的扩展取出对头进行扩展，若位置达到终点就找到了答案！

# code

```cpp
//Author:Kevin Z K Y
#include <bits/stdc++.h>
#define up(a,b,c) for(int (a)=(b);(a)<=(c);(a)++)
#define dn(a,b,c) for(int (a)=(b);(a)>=(c);(a)--)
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
	const int N=(int)(6e6+5);
	const int inf=(int)(1e9);
	bool s[N],vis[N];
	#define get(x,y) (((x)-1)*m+y)
	int n,m,k,sx,sy,ex,ey;
	struct node{
		int x,y,s,f;
	};
	const int dx[]={0,0,1,-1,1,1,-1,-1};
	const int dy[]={1,-1,0,0,-1,1,-1,1};
	void solve(){
		cin>>n>>m>>k>>sx>>sy>>ex>>ey;
		up(i,1,n)up(j,1,m){
			char c;cin>>c;
			s[get(i,j)]=((c=='#')?(1):(0));
		}deque<node>q;
		q.push_back({sx,sy,0,0});
		while(!q.empty()){
			node p=q.front();q.pop_front();
			if(p.x==ex&&p.y==ey){
				cout<<p.s<<'\n';
				return ;
			}if(vis[get(p.x,p.y)])continue;
			vis[get(p.x,p.y)]=true;
			if(p.f){
				up(i,0,7){
					int x=p.x+dx[i];
					int y=p.y+dy[i];
					if(x<=0||y<=0||x>n||y>m||vis[get(x,y)])continue;
					q.push_back({x,y,p.s,p.f-1});
				}
			}else {
				up(i,0,3){
					int x=p.x+dx[i];
					int y=p.y+dy[i];
					if(x<=0||y<=0||x>n||y>m||vis[get(x,y)])continue;
					if(s[get(x,y)])q.push_back({x,y,p.s+1,k-1});
					else q.push_front({x,y,p.s,0});
				}
			}
		}
	}
}
int main(){
//  freopen("","r",stdin);
//  freopen("","w",stdout);
	ios::sync_with_stdio(false);cin.tie(nullptr);cout.tie(nullptr);
	int _=1;while(_--)my::solve();return 0;
}

```
