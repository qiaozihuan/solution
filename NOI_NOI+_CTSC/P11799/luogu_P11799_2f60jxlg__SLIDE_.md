好可爱的题。

首先这题看起来非常恐怖，先考虑 $n=1$ 怎么做，即如何求
$$
\sum_{k=0}^m a_1\oplus k
$$
拆位计算贡献。对于每个 $2^i$，它的贡献是 $[0,m]$ 中与 $a_1$ 在第 $i$ 位不同的数的个数。这可以数位 DP 统计。

再回到原问题，上面其实是 $a_i=a_j$ 部分的子问题。枚举值 $x$，设它出现次数为 $y$，那么 $x$ 就是上面的 $a_1$，最后乘 $y^2$ 就是这个值的贡献。

对于 $a_i\ne a_j$ 的部分，只在 $a_i\oplus k<a_j\oplus k$ 时计算答案，那么答案最后要乘 $2$。注意到 $\operatorname{lcplen}(a_i,a_j)=\operatorname{lcplen}(a_i\oplus k,a_j\oplus k)$，设 $a_i,a_j$ 的最高不同位为 $c$，则 $i$ 与 $k$ 在第 $c$ 位必然相同，否则不满足 $a_i\oplus k<a_j\oplus k$。枚举 $c$，字典树求出对应 $j$ 的数量。每个 $j$ 都对应一个 $n=1$ 的问题，上面的 $a_1$ 换成 $a_i$，不过多一个位的限制：$i,k$ 在第 $c$ 位相同。

代码其实挺好写的，两遍过样例，一交就 AC。
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define mid ((l+r)>>1)
#define bmid ((l+r+1)>>1)
#define pb push_back
#define eb emplace_back
#define mp make_pair
#define fswap(a,b) ((a)^=(b)^=(a)^=(b))
using namespace std;
using ll= long long;
#ifndef ONLINE_JUDGE
template <typename tp>
void _debug(const tp& t) {cerr<<t<<'\n';}
template <typename tp,typename... args>
void _debug(const tp& t, const args&... rest) {cerr<<t<<' ';_debug(rest...);}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
#define int ll
constexpr int N=200005,H=N*30,inf=1000000000,mod=998244353;
int tot=1,ch[H][2],siz[H];
inline void ins(int x) {
	int u=1;
	for(int i=29;~i;i--) {
		if(!ch[u][(x>>i)&1]) ch[u][(x>>i)&1]=++tot;
		u=ch[u][(x>>i)&1];
		siz[u]++;
	}
}
inline int qry(int x,int y) {
	int u=1;
	for(int i=29;i>y;i--)
		u=ch[u][(x>>i)&1];
	return siz[ch[u][(x>>y)&1^1]];
}
int n,m,ans,a[N],f[30][2][30][2];
int p1,v1,p2,v2,mem[30][2];
inline int dp(int now,bool lim) {
	if(now<0) return 1;
	int& ret=mem[now][lim];
	if(~ret) return ret;
	ret=0;
	for(int i=0;i<=1;i++) {
		if(now==p1&&i!=v1) continue;
		if(now==p2&&i!=v2) continue;
		if(lim&&i&&!(m>>now&1)) continue;
		ret+=dp(now-1,lim&&(i==(m>>now&1)));
	}
	return ret%mod;
}
inline void make() {
	for(p1=0;p1<30;p1++)
		for(p2=0;p2<30;p2++)
			for(v1=0;v1<2;v1++)
				for(v2=0;v2<2;v2++) {
					memset(mem,-1,sizeof mem);
					f[p1][v1][p2][v2]=dp(29,1);
				}
}
map<int,int> bst;
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>a[i],ins(a[i]),bst[a[i]]++;
	make();
	for(int i=1;i<=n;i++)
		for(int c=0;c<30;c++) {
			const int cnt=qry(a[i],c);
			int cnt2=0;
			for(int j=0;j<30;j++)
				cnt2=(cnt2+(1<<j)*f[j][(a[i]>>j)&1^1][c][(a[i]>>c)&1])%mod;
			ans=(ans+cnt*cnt2)%mod;
		}
	ans=(ans<<1)%mod;
	for(auto i: bst) {
		int cnt=0;
		for(int j=0;j<30;j++)
			cnt=(cnt+(1<<j)*f[j][(i.fi>>j)&1^1][j][(i.fi>>j)&1^1])%mod;
		ans=(ans+cnt*i.se%mod*i.se)%mod;
	}
	cout<<ans;
	return 0;
}
```
