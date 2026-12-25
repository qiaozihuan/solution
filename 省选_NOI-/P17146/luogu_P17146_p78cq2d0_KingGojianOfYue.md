本题可以加强到区间异或以及每次给定一个 $K$，做到小常数双老哥（zky 还是太强了），类似题目都可以参照zky 在 WC 2025 讲的做法。

考虑维护 $50$ 个序列，每个序列的第 $i$ 个元素有 $\frac{1}{2}$ 的概率为 $0$，有 $\frac{1}{2}$ 的概率为 $a_i$。做查询时，只需对每个序列都求出区间异或和，然后假装这些元素形成的线性基是原区间的线性基即可。证明参照 zky 的课件。

我们忽视 $K$ 存在 $1$ 的位（将这些位都设为 $0$）然后很容易求线性基元素的最大值，最终的最大值再按位或上 $K$ 即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int maxn=28;
constexpr int N=5e5+5;
#define int unsigned int
struct linear_basis{
	int w[maxn+2];
	inline void clear(){memset(w,0,sizeof(w));}
	inline void insert(int val){
		for(int i=maxn;~i;--i){
			if((val>>i)&1){
				if(!w[i])return w[i]=val,void();
				val^=w[i];
			}
		}
	}
	inline int query(){
		int ma=0;
		for(int i=maxn;~i;--i)if((ma^w[i])>=ma)ma^=w[i];
		return ma;
	}
}x;
constexpr int T=50;
int m,n,s[N][T],k;
mt19937 rnd(time(NULL));
inline void solve(){
	cin>>n>>m>>k;
	for(int i=1,x;i<=n;++i){cin>>x;
		for(int j=0;j<T;++j)(rnd()&1)?(s[i][j]=s[i-1][j]):(s[i][j]=s[i-1][j]^x);
	}
	while(m--){int l,r;
		cin>>l>>r,x.clear();
		for(int j=0;j<T;++j)x.insert((s[r][j]^s[l-1][j])&~k);
		cout<<(x.query()|k)<<'\n';
	}
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	int T;cin>>T;while(T--)solve();
	return 0;
}
```
