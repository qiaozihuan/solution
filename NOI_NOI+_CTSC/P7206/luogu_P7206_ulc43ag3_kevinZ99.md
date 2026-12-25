# solution

对于这种找点对的题目，容易发现我们并不能通过枚举一个计算出另外一个点，那么就很明了了。

首先我们考虑，由于回文是拥有单调性的，所以我们可以使用二分来进行求解。

由于确定了长度，很明显判断可以使用点分治进行判定。

我们考虑正常判断回文串，明显我们会使用哈希，维护正反两个哈希，判断是否相同。

那么同理对于过重心的点对，我们维护正反两个到重心的哈希值，和到重心的边数。

然后计算判定即可。

由于确定了长度我们可以计算数量而不是判定有没有，这样我们就可以进行容斥了。

## 注意事项

1、提前处理好重心。

2、若容斥后答案非零，则直接退出。

3、如果你使用 ```map<pair<int,int>,int>``` 可以将其改为 ```unordered_map<long long,int>``` 。把 ```pair<int,int>``` 转化为 ```first<<33+second``` 。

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
	const int N=(int)(5e4+5);
	const ui base=131;
	vi g[N];
	char s[N];
	int ans;
	ui dist[N],f1[N],h1[N],f2[N],h2[N],pw[N];
	int n,siz[N],C[20][N],TW[20][N];
	bool vis[N];unordered_map<ull,int>mp;
	int mn,son,w;int Find(int x,int fa){
		int now=1;for(int&v:g[x]){
			if(v==fa||vis[v])continue;
			now+=Find(v,x);
		}return now;
	}void dfsCenter(int x,int fa){
		int mxson=-1e9;siz[x]=1;for(int&v:g[x]){
			if(v==fa||vis[v])continue;
			dfsCenter(v,x);siz[x]+=siz[v];
			mxson=max(mxson,siz[v]);
		}mxson=max(mxson,w-siz[x]);if(mxson==mn)son=min(x,son);
		if(mxson<mn)mn=mxson,son=x;
	}void Init(int x,int dep){
		mn=1e9,son=-1,w=Find(x,0);
		dfsCenter(x,0);vis[son]=true;C[dep][x]=son,TW[dep][x]=w;
		for(int&v:g[son]){
			if(vis[v])continue;
			Init(v,dep+1);
		}
	}void dfs(int x,int fa,int D){
		dist[x]=dist[fa]+1;
		if(dist[x]>D)return ;
		h1[x]=h1[fa]*base+s[x];
		f1[x]=f1[fa]+s[x]*pw[dist[fa]];
		ui p;
		if(D%2==0)p=f2[x]*pw[D-dist[x]]-h1[x];
		else p=f1[x]*pw[D-dist[x]]-h2[x];
		ull TP=((ull)(p)<<33)+((ui)(dist[x]));
//		cout<<x<<' '<<p<<' '<<f1[x]<<' '<<f2[x]<<' '<<dist[x]<<'\n';
		mp[TP]++;
		for(int&v:g[x]){
			if(v==fa||vis[v])continue;
			h2[v]=h2[x]*base+s[v];
			f2[v]=f2[x]+s[v]*pw[dist[x]];
			dfs(v,x,D);
		}
	}void ddfs(int x,int fa,int D,int o){
		if(dist[x]>D)return ;
//		cout<<x<<' '<<f1[x]<<' '<<f2[x]<<' '<<h2[x]<<' '<<h1[x]<<' '\
			<<dist[x]<<' '<<ans<<' ';
		ui td;
		pair<ui,int>tp;
		if(D%2==0)td=f2[x]*pw[D-dist[x]]-h1[x],tp={td,D-dist[x]+1};
		else td=f1[x]*pw[D-dist[x]]-h2[x],tp={td,D-dist[x]+1};
		ull TP=((ull)(tp.fst)<<33)+((ui)(tp.sed));
//		cout<<td<<' '<<tp.sed<<' '<<mp[TP]<<' ';
		if(mp.find(TP)!=mp.end())ans+=o*mp[TP];
		if(tp.sed==dist[x])ans-=o;
//		cout<<ans<<'\n';
		for(int&v:g[x]){
			if(v==fa||vis[v])continue;
			ddfs(v,x,D,o);
		}
	}void dddfs(int x,int fa,int D){
		if(dist[x]>D)return ;
		ui p;
		if(D%2==0)p=f2[x]*pw[D-dist[x]]-h1[x];
		else p=f1[x]*pw[D-dist[x]]-h2[x];
//		cout<<x<<' '<<p<<' '<<dist[x]<<'\n';
		ull TP=((ull)(p)<<33)+((ui)(dist[x]));
		mp[TP]++;
		for(int&v:g[x]){
			if(v==fa||vis[v])continue;
			dddfs(v,x,D);
		}
	}void Part(int x,int D,int dep){
		if(TW[dep][x]<D)return ;
		son=C[dep][x];vis[son]=true;
//		cout<<"X:"<<x<<' '<<son<<' '<<D<<'\n';
		mp.clear();
//		cout<<"ALL\n";
		h2[son]=f2[son]=0;
		dfs(son,0,D);ddfs(son,0,D,1);
		for(int&v:g[son]){
			if(vis[v])continue;
			mp.clear();
//			cout<<"V:"<<v<<'\n';
			dddfs(v,son,D);ddfs(v,son,D,-1);
		}if(ans>0)return ;for(int&v:g[son]){
			if(vis[v])continue;
			Part(v,D,dep+1);
		}
	}
	void solve(){
		cin>>n>>s;
		dn(i,n-1,0)s[i+1]=s[i],s[i+1]-='a';
		up(i,2,n){
			int x,y;cin>>x>>y;
			g[x].push_back(y);
			g[y].push_back(x);
		}Init(1,1);pw[0]=1;up(i,1,N-1)pw[i]=pw[i-1]*base;
		int Len=0,Ans=1;
		int l=1,r=n/2,best=-1;
		while(l<=r){
			int mid=(l+r)/2;
			int DW=mid*2;
//			cout<<"______________________________\n";\
			cout<<l<<' '<<r<<' '<<mid<<' '<<DW<<'\n';
			ans=0;up(i,1,n)vis[i]=false;
			Part(1,DW,1);if(ans>0)l=mid+1,best=DW;else r=mid-1;
		}Ans=max(Ans,best);
		l=2,r=(n+1)/2;best=-1;
		while(l<=r){
			int mid=(l+r)/2;
			int DW=mid*2-1;
//			cout<<"______________________________\n";\
			cout<<l<<' '<<r<<' '<<mid<<' '<<DW<<' ';
			ans=0;up(i,1,n)vis[i]=false;
			Part(1,DW,1);if(ans>0)l=mid+1,best=DW;else r=mid-1;
//			cout<<ans<<'\n';
		}
//		cout<<"________________________________\n";
		Ans=max(Ans,best);cout<<Ans<<'\n';
	}
}
int main(){
//  freopen("s.in","r",stdin);
//  freopen("my.out","w",stdout);
	ios::sync_with_stdio(false);cin.tie(nullptr);cout.tie(nullptr);
	int _=1;while(_--)my::solve();return 0;
}

```
