:::::success[Hint 1]
考虑观察这个操作的操作次数的性质。
:::::
:::::success[Hint 2]
解决掉不操作的情况后考虑优化暴力，考虑平衡复杂度。
:::::
#### 对应 Hint 1：
我们考虑观察这个操作的操作次数的性质。我们考虑经典操作将所有数视为 $0$ 和 $1$，然后我们通过手玩容易发现我们最多操作两次，那么我们容易发现原问题也最多操作两次。

同时我们发现，由于操作一次和操作两次得到的最终矩阵没有本质区别，所以我们只需要考虑不操作和操作两次。
#### 对应 Hint 2：
我们考虑先解决掉不操作的情况，容易发现这当且仅当不存在 $i,j$ 使得 $a_{i,j-1}>a_{i,j}$，这个我们是容易在修改的时候就更新完成的。

那么我们只需要解决操作两次的情况，我们先考虑暴力，带 log 太魔怔了我们考虑单次 $\Theta(nm)$。

我们可以从小到大枚举答案，然后对于每一行我们统计有几个数不大于现在的答案，对不低于 $y$ 个的行数进行计数，行数达到 $x$ 就停下，容易发现这是 $\Theta(nm)$ 的。

考虑平衡复杂度，设阈值 $B$，考虑维护出所有满足 $B\mid x$ 的 $x$ 的上面两个值（某行的个数，不低于某个值的行数），然后这样的话我们在修改时修改 $\Theta(\sqrt{nm})$ 个点，查询的时候先跳块再跳点即可。

这样我们就做完了这道题。  
时间复杂度为 $\Theta((nm+q)\sqrt{nm})$，空间复杂度为 $\Theta(nm\sqrt{nm})$。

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
const int N=2e5+5,M=505;
vector<int>a[N];
int block[N],num[N][M],sum[N][M],b[N],bl[M],br[M];
si main(){
	fst;
	int n,m,q,sqt,cnt=0,now=0;
	cin>>n>>m>>q;
	rep(i,0,n+1) a[i].resize(m+5);
	rep(i,1,n)
		rep(j,1,m) cin>>a[i][j];
	rep(i,1,n)
		rep(j,1,m) b[a[i][j]]=i;
	sqt=sqrtl(n*m);
	rep(i,1,n*m) block[i]=(i-1)/sqt+1;
	rep(i,1,block[n*m]) bl[i]=(i-1)*sqt+1;
	rep(i,1,block[n*m]) br[i]=min(n*m,i*sqt);
	rep(i,1,n*m){
		if(block[i]!=block[i-1]){
			++cnt;
			rep(j,1,n) num[j][cnt]=num[j][cnt-1];
			rep(j,1,m) sum[j][cnt]=sum[j][cnt-1];
		}
		++sum[++num[b[i]][cnt]][cnt];
	}
	rep(i,1,n)
		rep(j,2,m)
			if(a[i][j-1]>a[i][j]) ++now;
	rep(i,1,q){
		int op;
		cin>>op;
		if(op==1){
			int x1,y1,x2,y2;
			cin>>x1>>y1>>x2>>y2;
			if(x1==x2&&y1==y2) continue;
			if(y1>=2&&a[x1][y1-1]>a[x1][y1]) --now;
			if(y1<m&&a[x1][y1]>a[x1][y1+1]) --now;
			if(y2>=2&&(x1!=x2||y1+1!=y2)&&a[x2][y2-1]>a[x2][y2]) --now;
			if(y2<m&&(x1!=x2||y1-1!=y2)&&a[x2][y2]>a[x2][y2+1]) --now;
			rep(i,block[a[x1][y1]],block[n*m]) --sum[num[b[a[x1][y1]]][i]--][i];
			rep(i,block[a[x2][y2]],block[n*m]) --sum[num[b[a[x2][y2]]][i]--][i];
			swap(b[a[x1][y1]],b[a[x2][y2]]);
			swap(a[x1][y1],a[x2][y2]);
			if(y1>=2&&a[x1][y1-1]>a[x1][y1]) ++now;
			if(y1<m&&a[x1][y1]>a[x1][y1+1]) ++now;
			if(y2>=2&&(x1!=x2||y1+1!=y2)&&a[x2][y2-1]>a[x2][y2]) ++now;
			if(y2<m&&(x1!=x2||y1-1!=y2)&&a[x2][y2]>a[x2][y2+1]) ++now;
			rep(i,block[a[x1][y1]],block[n*m]) ++sum[++num[b[a[x1][y1]]][i]][i];
			rep(i,block[a[x2][y2]],block[n*m]) ++sum[++num[b[a[x2][y2]]][i]][i];
		}else{
			int x,y,idx=0;
			cin>>x>>y;
			if(!now){
				cout<<a[x][y]<<endl;
				continue;
			} 
			while(idx<block[n*m]&&sum[y][idx+1]<x) ++idx;
			int now=br[idx],s=sum[y][idx];
//			cout<<now<<' '<<s<<' '<<idx<<' '<<y<<endl;
			while(now<br[idx+1]&&s<x)
				if(++num[b[++now]][idx]==y) ++s;
			cout<<now<<endl;
			while(now>br[idx]) --num[b[now--]][idx];
		}
	}
	return 0;
} 
```
:::::
