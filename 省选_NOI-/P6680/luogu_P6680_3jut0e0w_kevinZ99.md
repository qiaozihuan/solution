# Solution

可以发现其实就是每一次删除 $a$ 然后将与 $a$ 连接的点互相连边，哎，然后我们发现这不就是  P8907 吗？！

哎！我咋写过题解 https://www.luogu.com.cn/article/rgi9mlk1 哈哈哈，所以我来水题解了。

思路相同的解决，我们考虑每一次将边加入到最早使用到这写边的点里面，也就是 $a$ 能走到的最小的比 $a$ 大的点，所以我们使用启发式合并将所有的 $a$ 可以走到的点全部加到这个点的集合里即可，我们用一个 set 进行维护。

# code

```cpp
//Author:Kevin Z K Y
#include <bits/stdc++.h>
#define up(a,b,c) for(int (a)=(b);(a)<=(c);(a)++)
#define dn(a,b,c) for(int (a)=(b);(a)>=(c);(a)--)
#define fst first
#define sed second
using namespace std;
using ull = unsigned long long ;using ui = unsigned int ;
using ll = long long ;using hint = __int128 ;
using pii = pair<int,int> ;using pll = pair<ll,ll> ;
using vi = vector<int> ;using vl = vector<ll> ;
using vpi = vector<pii> ;using vpl = vector<pll> ;
using db = double ;namespace mystl{
	#define gc() getchar()
	ll qpow(ll a,ll b,const ll&p){if (a==0ll) return 0ll; ll c=1ll;
		while(b) { if(b & 1) c=a*c%p; a=a*a%p; b>>=1; } return c; }
	template<typename T>void read(T&x) {x=0; bool f=false; char ch;
		ch = gc(); while(ch<'0'||ch>'9') f |= ( ch=='-') , ch=gc();
		while(ch>='0'&&ch<='9') x=x*10+ch-'0' , ch=gc(); x=f?-x:x;}
	template<typename T>void write(T x){char s[40];short d=0;T y=x;
		if(x<0) putchar('-'),y=-y;if(x==0){ putchar('0'); return; }
		while(y){s[++d]=y%10+'0';y/=10;}while(d>0)putchar(s[d--]);}
	template<typename T>void wris(T x,char c){write(x);putchar(c);}
}using namespace mystl;
namespace my{
	const int N=(int)(2e5+5);
	set<int>a[N];
	void solve(){
		int n,m;cin>>n>>m;
		up(i,1,m){
			int x,y;cin>>x>>y;if(x==y)continue;
			a[min(x,y)].insert(max(x,y));
		}ll ans=0;up(i,1,n){
			if(a[i].size()==0)continue;
			int to=*(a[i].begin());
			ll frt=a[to].size(),p=a[i].size();
			if(frt>p){
				for(int v:a[i])
					if(v!=to)
						a[to].insert(v);
			}
			else {
				for(int v:a[to])
					a[i].insert(v);
				a[to].swap(a[i]);
			}
			auto it=a[to].find(to);
			if(it!=a[to].end())	
				a[to].erase(it);
			a[i].clear();
			ans+=(1ll*a[to].size()-frt);
		}cout<<ans+m<<'\n';
	}
}
int main(){
//  freopen("","r",stdin);
//  freopen("","w",stdout);
	ios::sync_with_stdio(false);cin.tie(nullptr);cout.tie(nullptr);
	int _=1;while(_--)my::solve();return 0;
}

```
