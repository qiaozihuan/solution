将向左循环位移 $x$ 看成向右循环位移 $n-|S|$。

考虑循环位移之后和原串相等的情况，只有位移长度正好是其周期的倍数是才可能相等，由于最小周期是其它所有周期的因子，于是考虑找到最小周期。

至于翻转，翻转之后循环位移方向可以看成往反方向位移，而这个有可能翻转之后也和原串相同，于是考虑找到原串翻转之后的最小位移使得翻转之后与原串相等，如果有这种，我们发现每个周期都有且仅有一个这种位移。于是可以将原串只看作保留最小周期那么做，然后采用类似前缀和的东西来计算答案，就是 $l-1$ 和 $r$ 时的串相同那么 $[l,r]$ 就合法。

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
int n;
char s[N];
char t[N];
int nxt[N];
unordered_map<int,int>mp[2]; 
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	scanf("%s",s+1);n=strlen(s+1);
	int j=0;
	For(i,2,n){
		while(j&&s[j+1]!=s[i])j=nxt[j];
		if(s[j+1]==s[i]) j++;
		nxt[i]=j;
	}int m=n,p=nxt[n];
	while(p){
		if(n%(n-p)==0){
			m=n-p;
			break;
		}p=nxt[p];
	}For(i,1,n) t[i]=s[n-i+1];
	int rev=-1;j=0;
	For(i,1,n+m){
		while(j&&s[j+1]!=t[(i-1)%n+1])j=nxt[j];
		if(s[j+1]==t[(i-1)%n+1]) j++;
		if(j==n){
			rev=i-n;
			break;
		}
	}int Q=read();int z=0,o=1%m;
	int ans=0;mp[z][o]++;
	while(Q--){
		char ch;cin>>ch;
		if(ch=='I')z^=1;
		else{
			int x=read();
			if(ch=='L') x=(m-x%m+m)%m;
			if(z) x=(m-x%m+m)%m;
			(o+=x)%=m;
		}
		ans+=mp[z][o];
		if(rev!=-1){
			if(z) ans+=mp[z^1][(o-rev%m+m)%m];
			else ans+=mp[z^1][(o+rev)%m];
		}
		mp[z][o]++;
//		cout<<z<<" "<<o<<endl;
	}printf("%lld\n",ans);
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}

```
