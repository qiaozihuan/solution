怎么都能三 log 过 $10^5$。羡慕了。

# 正文

首先显然你需要询问 $n$ 次。其次显然需要使得不存在两个相邻的数使得它们在每次询问中都同时被询问或同时不被询问。显然长的区间往往比短的区间好。于是我们猜出结论：询问一定为一些前缀和一些后缀。

不妨先假设所有询问都为前缀。显然需要一次询问询问整个序列。那么假设有 $[1,r]$ 的代价小于 $[r+1,n]$，那么我们只需询问 $[r+1,n]$ 即可。显然有 $[r+1,n]$ 的代价大于等于 $[r,n]$，$[1,r-1]$ 大于等于 $[1,r]$，所以 $[1,r-1]$ 大于等于 $[r,n]$。以此类推，对于所有的 $t$ 小于 $r$，只需询问其对应后缀即可。显然可以直接二分找到 $r$。直接线段树维护区间 $\gcd$ 是 $O(n\log V\log^2 n)$ 的，运气不好的可能过不去。后文会提到预处理前缀后缀 $\gcd$ 的方法，以此可以将时间复杂度降至 $O(n\log^2 n)$。

我们注意到这个时候我们需要预处理前缀 $\gcd$ 的前缀和（后缀 $\gcd$ 的后缀和同理0）。我们注意到前缀 $\gcd$ 最多只有 $O(log V)$ 种取值，因此使用线段树二分找出这些取值和其对应的区间即可。时间复杂度 $O(n\log n(\log n+\log V))$。

::::info[代码]
```cpp

#include<bits/stdc++.h>
#define B7 __int128
#define pb push_back
#define PLL pair<int,int>
#define U6 unsigned long long
#define f first
#define s second
#define Qin ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
using namespace std;void solve();void init();
void file(string s){freopen((s+".in").c_str(),"r",stdin);freopen((s+".out").c_str(),"w",stdout);}
int main(){Qin;init();int t,M=0;M?(cin>>t,0):t=1;while(t--)solve();return 0;}
// #define int long long
const int inf=1e18,N_=100050,mod=998244353,P=1e9+7,N=1e6+50,N2=5050;
void init(){}
struct SegmentTree{
	typedef int Tp;typedef int Gt;Tp Tp0=0;
	struct node{int l,r;Tp s;void down(int x){s=x;}}s[N];
	Gt up(Gt a,Gt b){return __gcd(a,b);}
	void pushup(int p){s[p].s=__gcd(s[p<<1].s,s[(p<<1)|1].s);}
	void build(int p,int l,int r){
		s[p].l=l,s[p].r=r;if(l==r)return;int m=(l+r)>>1;
		build(p<<1,l,m),build((p<<1)|1,m+1,r);
	}
	void update(int p,int l,int r,int k,int v){
		if(l>k||r<k)return;if(l==r){s[p].down(v);return;}
		int m=(l+r)>>1;update(p<<1,l,m,k,v),
		update((p<<1)|1,m+1,r,k,v);pushup(p);
	}
	int query(int p,int l,int r,int L,int R){
		if(l>R||r<L)return Tp0;if(L<=l&&r<=R){return s[p].s;}
		int m=(l+r)>>1;
		return up(query(p<<1,l,m,L,R),query((p<<1)|1,m+1,r,L,R));
	}
	int binary1(int p,int l,int r,int t){
		if(l==r&&s[p].s%t)return l;
		if(l>r)return -1;
		if(s[p].s%t==0)return -1;
		int m=(l+r)/2;
		int tmp=binary1(p<<1,l,m,t);
		if(tmp==-1)return binary1((p<<1)|1,m+1,r,t);
		return tmp;
	}
	int binary2(int p,int l,int r,int t){
		if(l>r)return -1;
		if(s[p].s%t==0)return -1;
		if(l==r&&s[p].s%t)return l;
		int m=(l+r)/2;
		int tmp=binary2((p<<1)|1,m+1,r,t);
		if(tmp==-1)return binary2(p<<1,l,m,t);
		return tmp; 
	}
}T;
struct SegmentTree2{
	typedef int Tp;typedef int Tg;Tp Tp0=0;Tg Tg0=0;
	struct node{
		int l,r;Tp s;Tg tag;void down(Tg x){s=(r-l+1)*x,tag=x;}
	}s[N];
	Tp up(Tp a,Tp b){return a+b;}
	void pushup(int p){s[p].s=s[p<<1].s+s[(p<<1)|1].s;}
	void pushdown(int p){if(s[p].tag)s[p<<1].down(s[p].tag),
	s[(p<<1)|1].down(s[p].tag),s[p].tag=Tg0;}
	void build(int p,int l,int r){
		s[p].l=l,s[p].r=r;if(l==r)return;int m=(l+r)>>1;
		build(p<<1,l,m),build((p<<1)|1,m+1,r);
	}
	void update(int p,int l,int r,int L,int R,int v){
		if(l>R||r<L)return;if(L<=l&&r<=R){s[p].down(v);return;}
		pushdown(p);int m=(l+r)>>1;update(p<<1,l,m,L,R,v),
		update((p<<1)|1,m+1,r,L,R,v);pushup(p);
	}
	Tp query(int p,int l,int r,int L,int R){
		if(l>R||r<L)return Tp0;if(L<=l&&r<=R){return s[p].s;}
		pushdown(p);int m=(l+r)>>1;
		return up(query(p<<1,l,m,L,R),query((p<<1)|1,m+1,r,L,R));
	}
}T1,T2;
int a[N],b[N],n,m;
void subsolve(){
	int l=1,r=n-1,m;
	while(l<=r){
		m=(l+r)/2;
		if(T1.query(1,1,n,m,m)<T2.query(1,1,n,m+1,m+1))r=m-1;
		else l=m+1;
	}
	cout<<T1.query(1,1,n,l,n-1)+T2.query(1,1,n,1,l)<<endl;
}
void build(){
	int s=1;
	while(s!=n+1){
		int tmp=__gcd(T1.query(1,1,n,s-1,s-1),a[s]);
		int t=T.binary1(1,1,n,tmp);
		if(t==-1)t=n+1;
		T1.update(1,1,n,s,t-1,tmp);
		s=t;
	}
	s=n;
	while(s!=0){
		int tmp=__gcd(T2.query(1,1,n,s+1,s+1),a[s]);
		int t=T.binary2(1,1,n,tmp);
		if(t==-1)t=0;
		T2.update(1,1,n,t+1,s,tmp);
		s=t;
	}
}
void solve(){
	cin>>n>>m;
	T1.build(1,1,n);
	T2.build(1,1,n);
	T.build(1,1,n);
	for(int i=1;i<=n;i++){
		cin>>a[i];
		T.update(1,1,n,i,a[i]);
	}
	build();
	subsolve();
	for(int i=1;i<=m;i++){
		int p,q;
		cin>>p>>q;
		a[p]=q;
		T.update(1,1,n,p,q);
		build();
		subsolve();
	}
}
```
::::
