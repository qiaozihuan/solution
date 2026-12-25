:::::success[Hint 1]
考虑固定 $T$ 的时候怎么快速做。
:::::
:::::success[Hint 2]
考虑将 $f(T)$ 的贡献拆成至少的形式，然后设出 dp 解决这个问题。
:::::
#### 对应 Hint 1：
我们考虑固定 $T$ 的时候怎么快速做，我们考虑二分答案，设最终答案为 $k$，那么显然这 $k$ 组 `ABA` 前面的 `A` 选择原串中前面的 $k$ 个 `A`，后面的 `A` 选择原串中后面的 $k$ 个 `B`，然后我们直接大力扫一遍所有的 `B` 贪心判断即可。
#### 对应 Hint 2：
反正最后我们应该是要 dp 的，二分答案不好上 dp 我们考虑将 $f(T)$ 拆成至少的形式，即将 $f(T)$ 拆成 $\sum_{k\ge 1}[f(T)\ge k]$。

然后我们考虑到这样的话我们找最前面的 $k$ 个 `A` 需要正着扫，找最后面的 $k$ 个 `A` 需要倒着扫，这种肯定不好上 dp，我们考虑统一正着扫，一种想法是每个 `A` 分别考虑放在前面和放在后面两种情况，但是这样绝必会算重，我们考虑其它思路。

我们又有一种想法，我们考虑每个 `A` 优先考虑能否放在后面再考虑能否放在前面，但是这样正确性都不对了，比如 `ABABBAA`。

那看来我们只能对于每个 `A` 优先考虑能否放在前面再考虑能否放在后面了，那么我们必须要记录一个 01 tag 来表示我们下一个元素将会考虑是放在前面还是放在后面。

那么我们设出 dp 状态，设 $f_{i,j,k,0/1}$ 表示考虑到第 $i$ 个位置，有 $j$ 组匹配到了 `A` 还差一个 `BA`，有 $k$ 组匹配到了 `AB` 还差一个 `A`，然后后面一个的 `A` 会考虑是放在前面还是后面，考虑转移，进行分讨：
- 当我们要填入 `A` 时：
  - 如果我们要放在前面，且后面会继续放在前面时，进行转移：
    $$f_{i,j+1,k,0}\leftarrow f_{i-1,j,k,0}$$
  - 如果我们要放在前面，且后面不再放在前面时，进行转移：
    $$f_{i,j+1,k,1}\leftarrow f_{i-1,j,k,0}$$
  - 如果我们要尝试放在后面时（当然了放不了就不放了），进行转移：
    $$f_{i,j,\max(k-1,0),1}\leftarrow f_{i-1,j,k,1}$$
- 当我们要填入 `B` 时，进行转移：
  $$f_{i,\max(j-1,0),k+[j>0],0/1}\leftarrow f_{i-1,j,k,0/1}$$

滚动数组一下可以滚掉一维，至于时间看上去有点爆但是实际上由于 3s 而且常数很小，仔细分析状态上限后是可以过的（可能不仔细分析上界都能过）。

这样我们就做完了这道题。  
时间复杂度为 $\Theta(n^3)$，空间复杂度为 $\Theta(n^2)$。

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
const int N=1005,MOD=998244353;
int f[2][N][N][2];
inl int addm(int a){
	if(a>=MOD) return a-MOD;
	return a;
}
si main(){
	fst;
	string s;
	cin>>s;
	int n=s.size();
	s=' '+s;
	f[0][0][0][0]=1;
	rep(i,1,n){
		rep(j,0,i)
			rep(k,0,i-j>>1)
				rep(l,0,1) f[i&1][j][k][l]=0;
		rep(j,0,i-1)
			rep(k,0,i-1-j>>1){
				if(s[i]!='B'){
					f[i&1][j+1][k][0]=addm(f[i&1][j+1][k][0]+f[i-1&1][j][k][0]);
					f[i&1][j+1][k][1]=addm(f[i&1][j+1][k][1]+f[i-1&1][j][k][0]);
					f[i&1][j][max(k-1,0ll)][1]=addm(f[i&1][j][max(k-1,0ll)][1]+f[i-1&1][j][k][1]);
				}
				if(s[i]!='A')
					rep(l,0,1) f[i&1][max(j-1,0ll)][k+!!j][l]=addm(f[i&1][max(j-1,0ll)][k+!!j][l]+f[i-1&1][j][k][l]); 
			}
	}
	cout<<f[n&1][0][0][1]<<endl;
	return 'T'^'0'^'m'^'l'^'e';
}
```
:::::
