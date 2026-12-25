# Solution

考虑使用容斥原理——计算出钦定了 $j$ 个位置满足**以 $j$ 开头、长度为 $|S|$ 的字符串和 $|S|$ 相同的方案数**。

如果相邻两个钦定位置 $i$ 和 $j$（$i<j$）满足 $j < i + |S|$，则要求 $S$ 有一个长度为 $|S|+i-j$ 的 Border；否则，$[i+|S|,j)$ 中间的东西就可以随便填。

接下来有很多做法：一种简单的做法是考虑相邻关键点之间的距离差，很容易写成一个多项式 $F$，要求 $1 - F + F^2 - F^3 + \cdots$，它实际上就是 $\dfrac{1}{1+F}$，可以直接多项式求逆。

还有一种做法是，设 $dp_i$ 为，最后一个关键点在 $i$，即确定了 $[1,i+|S|)$ 中的所有字符的计算结果（提前加入了容斥系数）

容易发现，$dp_j$ 向 $dp_i$ 的贡献（$j<i$）之和 $i-j$ 有关——可以直接维护半在线卷积！

如果不想用多项式，还有一些方法：显然我们只需要解决 $i-j < |S|$ 的情况。**根据 $\rm Border$ 理论，一个字符串所有 $\rm Border$ 的长度可以被划分为 $O(\log |S|)$ 个等差数列**。这样就得到了一个 $O(|S| \log |S|)$ 空间的做法：维护若干模意义下的前缀和（非常类似多重背包的优化，不赘述）。

实现了最后一种。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,MOD=998244353;
int n,m,t,tot,a[MAXN],dp[MAXN],pre[MAXN][25],kmp[MAXN];
struct SEG {int l,r,d;}sg[25];
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>t;
	ffor(i,1,t) cin>>a[i];
	kmp[0]=-1,kmp[1]=0;
	ffor(i,2,t) {
		kmp[i]=kmp[i-1];
		while(kmp[i]!=-1&&a[i]!=a[kmp[i]+1]) kmp[i]=kmp[kmp[i]];
		kmp[i]++;
	}
	vector<int> v;
	int u=kmp[t];
	while(u) v.push_back(t-u),u=kmp[u];
	sort(v.begin(),v.end());
	int l=-1,r=-1,d=-1;
	for(auto id:v) {
		if(l==-1) l=r=id;
		else if(d==-1) r=id,d=r-l;
		else if(id==r+d) r+=d;
		else sg[++tot]={l,r,max(0ll,d)},l=r=id,d=-1;
	}
	sg[++tot]={l,r,max(1ll,d)};
	ffor(i,1,n-t+1) {
		dp[i]=qpow(m,i-1);
		if(i>=t) dp[i]=(dp[i]-pre[i-t][0]*qpow(m,i))%MOD;
		ffor(j,1,tot) {
			int l=sg[j].l,r=sg[j].r+sg[j].d;
			if(i>=l) dp[i]=(dp[i]-pre[i-l][j])%MOD;
			if(i>=r) dp[i]=(dp[i]+pre[i-r][j])%MOD;
		}
		ffor(j,1,tot) {
			pre[i][j]=dp[i];
			if(i>=sg[j].d) pre[i][j]=(pre[i][j]+pre[i-sg[j].d][j])%MOD;	
		}
		pre[i][0]=(pre[i-1][0]+dp[i]*qpow(m,MOD-1-i-t))%MOD;
	}
	int ans=0;
	ffor(i,1,n-t+1) ans=(ans+dp[i]*qpow(m,n-(i+t-1)))%MOD;
	ans=ans*qpow(m,MOD-1-n)%MOD;
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```
