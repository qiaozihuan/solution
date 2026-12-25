挺简单的题，你考虑类似 dij 的方式去遍历每个点，由于我们知道他所有的边长度都为 $1$，所以我们对于一个点如果它能到的点之前没有被遍历过，我们就将其加入，这样一定是不劣的，于是考虑用线段树维护哪些点是没有遍历且能够到达这个点即可，时间复杂度 $O(n\log n)$。

## Code
```cpp
#include<bits/stdc++.h>
//#pragma GCC optimize("Ofast,no-stack-protector,unroll-loops,fast-math")
//#pragma GCC optimize(2)
//#pragma GCC optimize(3)
//#pragma GCC optimize("Ofast,unroll-loops")
//#pragma GCC target("sse,sse2,sse3,ssse3,sse4.1,sse4.2,avx,avx2,popcnt,tune=native")
//#include <immintrin.h>
//#include <emmintrin.h>
#define int long long
#define ls(x) ((x)*2)
#define rs(x) ((x)*2+1)
#define fi first
#define se second
#define pii pair<int,int>
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=1e6+5,base=999983,Mod=998244353;
//char buf[(1<<21)+5],*p1,*p2;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
inline void Add(int &x,int y){(x=x+y+Mod)%=Mod;}
inline int read(){
	int f=0,x=0;
	char ch=getchar();
	while(!isdigit(ch)){f|=(ch=='-');ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return f?-x:x;
}
void print(int n){
    if(n<0){
        putchar('-');
        n*=-1;
    }
    if(n>9) print(n/10);
    putchar(n%10+'0');
}
int n,a,b;
int p[N];
int mx[N],mn[N];
inline void pushup(int x){
	mx[x]=max(mx[ls(x)],mx[rs(x)]);
	mn[x]=min(mn[ls(x)],mn[rs(x)]);
}
void build(int x,int l,int r){
	if(l==r){
		mx[x]=l+p[l];
		mn[x]=l-p[l];
		return;
	}int mid=(l+r)>>1;
	build(ls(x),l,mid);build(rs(x),mid+1,r);
	pushup(x);
}
void updata(int x,int l,int r,int p){
	if(l==r){
		mx[x]=0;mn[x]=1e9;
		return;
	}int mid=(l+r)>>1;
	if(p<=mid) updata(ls(x),l,mid,p);
	else updata(rs(x),mid+1,r,p);
	pushup(x);
}int qrymn(int x,int l,int r,int L,int R,int p){
	if(L>R) return 0;
	if(mn[x]>p) return 0;
	if(l==r) return l;
	int mid=(l+r)>>1;
	if(mid<R){
		int res=qrymn(rs(x),mid+1,r,L,R,p);
		if(res) return res;
	}
	if(L<=mid)return qrymn(ls(x),l,mid,L,R,p);
	return 0;
}int qrymx(int x,int l,int r,int L,int R,int p){
	if(L>R) return 0;
	if(mx[x]<p) return 0;
	if(l==r) return l;
	int mid=(l+r)>>1;
	if(mid<R){
		int res=qrymx(rs(x),mid+1,r,L,R,p);
		if(res) return res;
	}
	if(L<=mid)return qrymx(ls(x),l,mid,L,R,p);
	return 0;
}
int dis[N];
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	int T=read();
	while(T--){
		n=read(),a=read(),b=read();
		For(i,1,n){
			p[i]=read();	
		}build(1,1,n);
		queue<int>Q; 
		For(i,1,n) dis[i]=-1;
		Q.push(a);dis[a]=0;
		updata(1,1,n,a);
		while(!Q.empty()){
			int x=Q.front();Q.pop();
			while(1){
				int L=qrymx(1,1,n,max(1ll,x-p[x]),x-1,x); 
				int R=qrymn(1,1,n,x+1,min(n,x+p[x]),x); 
				if(L||R){
					if(L){
						dis[L]=dis[x]+1;
						updata(1,1,n,L);
						Q.push(L);
					}if(R){
						dis[R]=dis[x]+1;
						updata(1,1,n,R);
						Q.push(R);
					}
					continue;
				} 
				break;
			} 
		}printf("%lld\n",dis[b]);
	}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}

```
