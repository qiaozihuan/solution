# solution

一个挺好的整体二分板题。

看到题目，我们可以很快的反应出是二分，但是对于 $Q=50000$ 来说还是会超时的。所以我们就需要提高判断的速度或进行批量处理。

这就要用到我们的整体二分啦！

首先我们正常二分的判断，就是所谓的 check 函数，我们可以使用二维树状数组进行处理，但是考虑到我们每一次都需要重新从 $1$ 开始处理，速度非常的缓慢。

所以我们考虑一次性二分所有的询问。

我们可以写一个类似分治或者叫他 dfs 版的二分的东西？

```void Part(int l,int r,vector<Query>query)```

这个函数表示的就是。

对于 query 中的答案都在 $\left[ l,r \right]$ 中。

那么对于这个分治，我们每一次只需要处理 $[l,mid]$ 的操作就行了！这会大大加快我们的速度。

我们只需要每一次将所有询问对 $mid$ 进行分类就行了！就类似于正常的二分。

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
	const int N=505;
	const int TMAX=50005;
	struct node{
		int x,y,X,Y,id;ll b;
		node(){
			x=0,y=0,X=0,Y=0,b=0;
		}
	};struct Update{
		int x,y;ll z;
	};
	int n,m,T,Q;
	vector<node>q;
	vector<Update>P[TMAX];
	int len[TMAX];
	ll c[N][N];
	int ans[TMAX];
	ll t[N];
	int lb(int x){
		return x&(-x);
	}void add(int x,int y,ll v){
		for(int i=x;i<=n;i+=lb(i))for(int j=y;j<=m;j+=lb(j))c[i][j]+=v;
	}ll ask(int x,int y){
		ll z=0;for(int i=x;i;i-=lb(i))for(int j=y;j;j-=lb(j))z+=c[i][j];
		return z;
	}void Part(int l,int r,vector<node>Query){
		if(Query.size()==0)return ;
		if(l==r){
			for(node v:Query)ans[v.id]=l;
			return ;
		}int mid=(l+r)/2+1;
		up(i,max(l,1),mid)for(Update v:P[i])add(v.x,v.y,-v.z);
		vector<node>Left,Right;
		for(node v:Query){
			int x=v.x,y=v.y,X=v.X,Y=v.Y;
			ll Sum=ask(X,Y)-ask(x-1,Y)-ask(X,y-1)+ask(x-1,y-1);
			if(Sum<v.b)Left.push_back(v);
			else Right.push_back(v);
		}for(Update v:P[mid])add(v.x,v.y,v.z);
		Part(mid,r,Right);
		up(i,max(l,1),mid-1)for(Update v:P[i])add(v.x,v.y,v.z);
		Part(l,mid-1,Left);
	}
	void solve(){
		cin>>n>>m;up(i,1,n)up(j,1,m){
			ll p;cin>>p;
			add(i,j,p);
		}cin>>Q;up(i,1,Q){
			node QT;cin>>QT.x>>QT.y>>QT.X>>QT.Y>>QT.b;
			QT.id=i;
			q.push_back(QT);
		}
		cin>>T;up(i,1,T){
			cin>>len[i];up(j,1,len[i]){
				Update TQ;cin>>TQ.x>>TQ.y>>TQ.z;
				P[i].push_back(TQ);
			}
		}Part(0,T,q);
		up(i,1,Q){
			if(ans[i]>=T)cout<<"-1 ";
			else cout<<ans[i]<<' ';
		}
	}
}
int main(){
//  freopen("a.in","r",stdin);
//  freopen("my.out","w",sstdout);
	ios::sync_with_stdio(false);cin.tie(nullptr);cout.tie(nullptr);
	int _=1;while(_--)my::solve();return 0;
}
```
