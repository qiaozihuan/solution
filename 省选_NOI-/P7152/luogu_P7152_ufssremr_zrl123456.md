:::::success[Hint 1]
观察划分方式需要满足什么条件。设计出一个 $\Theta(n^2)$ 的朴素 dp。
:::::
:::::success[Hint 2]
考虑将跨层转移修改为邻层转移。
:::::
#### 对应 Hint 1：
我们注意到对于最终串（假设没有 `?`），每种划分方式对应一种初始串，我们考虑对划分方式进行计数。

我们考虑观察划分方式需要满足什么条件，我们需要：
- 每对相邻相同位置必须不放在一段里。
- 每相邻两段中，（题目给定的字符串的）前一段的开头和后一段的结尾必须相同。

我们考虑设计出一个 $\Theta(n^2)$ 的朴素 dp，设 $f_{i,0/1/2/3}$ 表示 $i$ 为某一段的结尾，同时（题目给定的字符串的）开头的这一位是 $0/1/2/3$，不过看上去不太有前途。
#### 对应 Hint 2：
我们考虑另一种邻层转移的方式，也就是说我们相邻层内要能直接转移，所以我们要存储足够的信息，设 $f_{i,0/1/2/3,0/1/2/3,0/1/2/3}$ 表示考虑到第 $i$ 个下标，最后一段（在给定字符串中）的开头和结尾分别是第一个 $0/1/2/3$ 和第二个 $0/1/2/3$，上一段的开头是第三个 $0/1/2/3$，我们可以进行如下转移：
$$f_{i,a,b,c}\leftarrow f_{i-1,a,d,c}[b\ne d]$$
$$f_{i,b,b,d}\leftarrow f_{i-1,a,d,c}[c=d]$$
这样我们就做完了这道题。  
时间复杂度为 $\Theta(n|\Sigma|^4)$，空间复杂度为 $\Theta(n|\Sigma|^3)$。

:::::success[code]
```cpp
#include<bits/stdc++.h>
#define inl inline
#define int long long 
#define lll __int128
#define fst ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define rep(i,x,y) for(int i=x;i<=(y);++i) 
#define per(i,x,y) for(int i=x;i>=(y);--i)
#define rpr(i,x,y,z) for(int i=x;i<=(y);i+=z)
#define epe(i,x,y,z) for(int i=x;i>=(y);i-=z)
#define repe(i,x,y) for(i=x;i<=(y);++i) 
#define endl '\n'
#define INF 1e18
#define pb push_back
#define pob pop_back
#define pf push_front
#define pof pop_front 
#define fi first
#define se second
#define lcm(x,y) x/__gcd(x,y)*y
#define ull unsigned long long
#define prr make_pair
#define pii pair<int,int> 
#define gt(s) getline(cin,s)
#define at(x,y) for(const auto &x:y)
#define ff fflush(stdout)
#define mt(x,y) memset(x,y,sizeof(x))
#define idg isdigit
#define fp(s) string ssss=s;freopen((ssss+".in").c_str(),"r",stdin);freopen((ssss+\
".out").c_str(),"w",stdout);
#define sstr stringstream 
#define all(x) x.begin(),x.end()
#define mcy(a,b) memcpy(a,b,sizeof(b))
#define ui unsigned
#define si signed
#define eb emplace_back
#define pff(x) ((x)*(x))
#define eush emplace
#define double long double
#define pdi pair<double,int>
#ifdef __unix__
#define gc getchar_unlocked
#else
#define gc _getchar_nolock
#endif
#ifdef __unix__
#define pc putchar_unlocked
#else
#define pc _putchar_nolock
#endif
using namespace std;
const int N=1e5+5,MOD=1e9+7;
int a[N],f[N][4][4][4];
inl int addm(int a){
	if(a>=MOD) return a-MOD;
	return a;
}
si main(){
	fst;
	string s;
	cin>>s;
	int n=s.size(),ans=0;
	s=' '+s;
	rep(i,1,n)
		if(s[i]=='A') a[i]=0;
		else if(s[i]=='C') a[i]=1;
		else if(s[i]=='G') a[i]=2;
		else if(s[i]=='T') a[i]=3;
		else a[i]=4;
	rep(i,0,3)
		if(i==a[1]||a[1]==4)
			rep(j,0,3) f[1][i][i][j]=1;
	rep(i,2,n)
		rep(j,0,3)
			if(j==a[i]||a[i]==4)
				rep(l,0,3)
					rep(o,0,3)
						rep(p,0,3){
							if(p!=j) f[i][l][j][o]=addm(f[i][l][j][o]+f[i-1][l][p][o]);
							if(p==o) f[i][j][j][l]=addm(f[i][j][j][l]+f[i-1][l][p][o]);
						}
	rep(i,0,3)
		rep(j,0,3) ans=addm(ans+f[n][j][i][i]);
	cout<<ans<<endl;
	return 0;
} 
```
:::::
