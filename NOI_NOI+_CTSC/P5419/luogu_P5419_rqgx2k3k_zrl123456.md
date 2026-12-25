:::::info[闲话]
本题解中我们将忽略题目中给出的提示。
:::::
:::::success[Hint 1]
考虑答案下界，考虑对整体应用鸽巢，然后让它们边权从小到大考虑能走就走。
:::::
:::::success[Hint 2]
注意到本题限定 $n$ 是偶数，那么我们考虑分成 $n-1$ 组 $\frac n2$ 条边，然后要求每组的边的端点的点集两两不交，我们考虑在端点加和取模的结果的基础上进行微调。
:::::
#### 对应 Hint 1：
我们考虑答案下界，考虑对整体应用鸽巢，那么我们在 $n$ 个点上各释放一个人，然后我们按照边权大小从小到大排序（即使实际未知也不影响证明），然后我们每次让每个人能走就走（即枚举到一条边时我们交换两个端点上的人），那么这些人加起来一共走了 $2m$ 步，应用一下鸽巢可以得到答案下界是 $\lceil\frac{2m}n\rceil$。

在本题中，答案下界就是 $n-1$。

那么我们考虑如何取到答案下界。
#### 对应 Hint 2：
注意到本题限定 $n$ 是偶数，那么我们考虑分成 $n-1$ 组，每组 $\frac n2$ 条边，这样只要每一组内的边的端点集合两两不交即可。

我们考虑一种朴素的处理方式，即边 $(i,j)$ 分到 $(i+j)\bmod (n-1)$ 这一组，虽然已经初具雏形但是还是有一些地方有瑕疵，我们调整一下。

我们注意到 $1$ 号点和 $n$ 号点取模后结果相同，我们为了防止这一点我们把 $n$ 号点单独挑出来。

这时我们注意到边 $(i,i)$ 仍然是不合法的，我们将这些 $(i,i)$ 转化成 $(i,n)$（$(i,n)$ 仍然放在 $(i,i)$ 的那个组里），这时我们发现我们直接调整好了。

这样我们就做完了这道题。  
时空复杂度均为 $\Theta(n^2)$。
:::::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define inl inline
#define lll __int128
#define fst ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define rep(i,x,y) for(int i=x;i<=(y);++i) 
#define per(i,x,y) for(int i=x;i>=(y);--i)
#define rpr(i,x,y,z) for(int i=x;i<=(y);i+=z)
#define epe(i,x,y,z) for(int i=x;i>=(y);i-=z)
#define repe(i,x,y) for(i=x;i<=(y);++i) 
#define endl '\n'
#define INF 1e12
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
const int N=505;
int ans[N][N],n;
vector<pii >g[N];
inl int addm(int x){
	if(x>=n-1) return x-n+1;
	return x;
}
si main(){
	fst;
	int cnt=0;
	cin>>n;
	rep(i,1,n-1)
		rep(j,i+1,n-1) g[addm(i+j)].eb(i,j);
	rep(i,1,n-1) g[addm(addm(i<<1))].eb(i,n);
	rep(i,0,n-2)
		at(p,g[i]) ans[p.fi][p.se]=++cnt;
	rep(i,1,n){
		rep(j,i+1,n) cout<<ans[i][j]<<' ';
		cout<<endl;
	}
	return 0;
}
```
:::::
