> 给定由 ```AB?``` 组成的字符串，可以把 ```?``` 替换为任意 ```AB```，记一个最终字符串的 $f(T)$ 为其可以选出的最多 ```ABA``` 子序列数量，对所有可能字符串求 $f(T)$ 之和。
>
> $1 \le n \le 1000$。

考虑已知字符串怎么贪心求 $f(T)$，我们可以二分答案 $k$，然后选前 $k$ 个 $A$ 为 ```ABA``` 中第一个 $A$，选最后 $k$ 个 $A$ 为 ```ABA``` 中后一个 $A$。

因为是计数问题，我们肯定不好直接求 $f(T)$，考虑拆一下贡献，$f(T)$ 拆成 $\sum [f(T) \ge i]$，即将限制变为至少。

又因为是计数问题，我们肯定不好二分答案，考虑二分答案在做一个什么事。其实就是在枚举前几个 $A$ 和后几个 $A$ 的分界线，而且因为现在我们没有最大化 $f(T)$ 的限制，可以任意分割。

将分界线前后看做两个阶段，每次在选择 $A$ 的时候可以切换阶段，就做到了类似刚才枚举分界线的作用，即令 $f_{i,j,k,0/1}$ 表示前 $i$ 个位置，选了 $j$ 个 ```A```，选了 $k$ 个 ```AB```，当前是 $0/1$ 阶段，因为切换阶段后就不能再选前面的 $A$ 了，所以我们最后统计的答案就要求所有选的 $A$ 全部匹配，即 $f_{n,0,0,1}$。

然后讨论转移即可：

1. $s_i \neq B$：

    $$f_{i,j+1,k,0} \gets f_{i-1,j,k,0}$$

    $$f_{i,j+1,k,1} \gets f_{i-1,j,k,0}$$

    $$f_{i,j,\max(k-1,0),1} \gets f_{i-1,j,k,1}$$

2. $s_i \neq A$：

    $$f_{i,max(j-1,0),k + [j > 0],0/1} \gets f_{i-1,j,k,0/1}$$

显然复杂度 $O(n^3)$，因为中间两维的上界带个很小的常数，所以可以通过。

:::info[代码]

```cpp
#include <bits/stdc++.h>
#define INF 0x3f3f3f3f3f3f3f3f
#define inf 0x3f3f3f3f
#define pr putchar(10)
#define fi first
#define se second
#define pp putchar(' ')
#define pii pair<ll,ll>
#define tri tuple<ll,ll,ll>
#define gt(k,x) (get<k>(x))
#define pdi pair<double,ll>
#define mem(aa,bb) memset(aa,bb,sizeof(aa))
#define fo(a,i,b) for(ll i = (a) ; i <= (b) ; ++ i )
#define Fo(a,i,b) for(ll i = (a) ; i >= (b) ; -- i )
#define pb push_back
#define reg register
#define eb emplace_back
#define bct __builtin_popcount
#define mk make_pair
#define IT iterator
#define all(x) x.begin(),x.end()
#define lbd lower_bound
#define ubd upper_bound
#define lowbit(x) ((x)&(-(x)))
#define gb(x,i) (((x)>>i)&1)
#define IOS ios::sync_with_stdio(false),cin.tie(0),cout.tie(0)
#define deb(a...) [&](auto...b){char s[]=" , ,"#a;strtok(s,",");((cerr<<strtok(0,",")<<"="<<b<<"; "),...)<<endl;}(__LINE__,a)
//#pragma GCC optimize(2)
using namespace std;
bool ST;

typedef long long i64;
typedef unsigned int u32;
typedef unsigned long long u64;
typedef unsigned long long ull;
typedef __int128 i128;
typedef __uint128_t u128;
typedef double db;

 typedef int ll;
//typedef long long ll;
// typedef __int128 ll;

// #define getchar getchar_unlocked
// #define putchar putchar_unlocked

const ll mod=998244353;
template <class T> inline bool ckmn(T &a,T b){return a>b?a=b,1:0;}
template <class T> inline bool ckmx(T &a,T b){return a<b?a=b,1:0;}
template <class T> inline void _A(T &x,T y){x=(x+y>=mod?x+y-mod:x+y);}
template <class T> inline void _M(T &x,T y){x=1ll*x*y%mod;}
template <class T> inline T A_(T x,T y){return (x+y>=mod?x+y-mod:x+y);}
template <class T> inline T M_(T x,T y){return 1ll*x*y%mod;}
template <class T> inline void read(T &s)
{
   s=0;reg int f=1;reg char c=getchar();while(!isdigit(c)){if(c=='-')f=-1;c=getchar();}
   while(isdigit(c))s=(s<<3)+(s<<1)+(c^48),c=getchar();s*=f;return;
}
template <class T> inline void wr(T x)
{
   if(x<0)putchar('-'),x=-x;int buf[21],top=0;while(x)buf[++top]=x%10,x/=10;
   if(!top)buf[++top]=0;while(top)putchar(buf[top--]^'0');return;
}
template <class T, class ...A> inline void read(T &x,A &...a){read(x);read(a...);}
template <class T, class ...A> inline bool ckmn(T &x,T y,A ...a){return ckmn(x,y)|ckmn(x,a...);}
template <class T, class ...A> inline bool ckmx(T &x,T y,A ...a){return ckmx(x,y)|ckmx(x,a...);}
template <class T, class ...A> inline void _A(T &x,T y,A ...a){_A(x,y),_A(x,a...);}
template <class T, class ...A> inline void _M(T &x,T y,A ...a){_M(x,y),_M(x,a...);}
template <class T, class ...A> inline T A_(T x,T y,A ...a){return A_(A_(x,y),a...);}
template <class T, class ...A> inline T M_(T x,T y,A ...a){return M_(M_(x,y),a...);}

const ll _N=1e6+5;ll Pre[_N],Inv[_N];
inline ll qpow(ll a,ll b){return !b?1ll:M_(1ll*qpow(M_(a,a),b>>1ll),((b&1ll)?a:1ll));}
inline ll C(ll n,ll m){return (n<m||n<0||m<0)?0ll:M_(Pre[n],Inv[m],Inv[n-m]);}
inline void InitC(ll n){Pre[0]=1;fo(1,i,n) Pre[i]=M_(Pre[i-1],i);Inv[n]=qpow(Pre[n],mod-2);Fo(n-1,i,1) Inv[i]=M_(Inv[i+1],(i+1));Inv[0]=1;}

const ll N=1e3+5,M=1e5+5;

ll n,f[2][N][N][2];string s;
// f(i,j,k,0/1) 前 i 个位置，选了 j 个 A，k 个 AB，当前是 0/1 阶段 
bool ED;
signed main(){
	IOS,cin>>s;ll n=s.size();s=" "+s;
	f[0][0][0][0]=1;
	fo(1,i,n)
	{
		fo(0,j,i) fo(0,k,(i-j)/2)
			s[i]!='B'?
				_A(f[i&1][j+1][k][0],f[~i&1][j][k][0]),
				_A(f[i&1][j+1][k][1],f[~i&1][j][k][0]),
				_A(f[i&1][j][max(k-1,0)][1],f[~i&1][j][k][1]),1:1,
			s[i]!='A'?
				_A(f[i&1][max(j-1,0)][k+(j>0)][0],f[~i&1][j][k][0]),
				_A(f[i&1][max(j-1,0)][k+(j>0)][1],f[~i&1][j][k][1]),1:1;
		mem(f[~i&1],0);
	}cout << f[n&1][0][0][1] << '\n';

    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}

```

:::
