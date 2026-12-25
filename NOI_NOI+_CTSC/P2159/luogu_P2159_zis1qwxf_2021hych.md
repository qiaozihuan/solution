# 题意化简
两个长度为 $n$ 的序列 $B$，$G$。对于一种最大二分图匹配，记它的代价为：满足 $B_i<G_j$ 的匹配边 $(i,j)$ 的数量。求代价不超过 $k$ 的匹配方案。

题意化繁？
# 题解
一眼组合计数，考虑到 $k$ 很小，我们完全可以枚举代价是多少，问题转化为：求出代价恰好为 $k$ 的方案数。

首先，匹配满足集合的无序性，所以我们将两个数组从小到大排序再求解是没有本质区别的。这样做可以把贡献代价的匹配边形成一段连续的区间。

由于是二分图匹配，乍一看不好 DP。我们尝试利用二项式反演，将恰好转钦定。

按照序列 DP 的状态设计方式，记 $dp_{i,j}$ 表示右部点集为 $G$ 的前 $i$ 个元素，钦定 $j$ 个点所在的匹配边对代价有贡献，注意，我们只统计钦定的点的匹配方案。

那么 $dp_{i,j}$ 来源于：不钦定 $G_i$，方案数为 $dp_{i-1,j}$。钦定 $G_i$，方案数为 $dp_{i-1,j-1} \times (cnt-(j-1))$。其中 $cnt$ 表示对于 $G_i$ 可贡献的左部点的数量，由于使二分图匹配，要减去已经钦定的。

加上特判的情况，整理一下得到：

$$dp_{i,0}=dp_{i-1,0}$$

$$dp_{i,i}=dp_{i-1,i-1} \times \max(0,cnt-i+1)$$ 

$$dp_{i,j}=dp_{i-1,j}+dp_{i-1,j-1} \times \max(0,cnt-j+1)(0<j<i)$$

$$dp_{1,0}=1$$

$$dp_{1,1}=cnt$$

当然了，由于排过序了，转移的时候只要向右移动指针就能求出当前的 $cnt$ 了。

现在记 $g_i$ 表示对于右部点集为所有 $G$ 的元素，钦定 $i$ 个点所在的匹配边对代价有贡献的最大匹配方案数。这里我们要用乘法原理计入未钦定点的匹配方案，显然的：

$$g_i=dp_{n,i} \times (n-i)!$$

记 $f_i$ 表示代价为 $i$ 的最大匹配数量。这是就是二项式反演的形式了：

$$g_i=\sum\limits_{j=i}^n \dbinom{j}{i}f_j$$

$$f_i=\sum\limits_{j=i}^n (-1)^{j-i}\dbinom{j}{i}g_j$$

答案为：

$$\sum\limits_{i=0}^k f_i$$

但是没有取模，所以我们需要高精度。我写了一个常数巨大的，所以要 O2。

实现上：为了防止出现高精度负数的情况，我们先把反演后式子里符号为正的先统计，再去减。

时间复杂度主要花在 $dp$ 数组的计算上：$O(n^2)$。
# AC code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=210;
int n,k,B[N],G[N],cnt; 
struct BigInteger {
	static const int BASE=1e8;
	static const int WIDTH=8;
	vector<int>s;
	BigInteger(int num=0) {*this=num;}
	BigInteger operator = (int num) {
		s.clear();
		do {
			s.push_back(num%BASE),num/=BASE;
		}while(num>0);
		return *this;
	}
	BigInteger operator + (const BigInteger& b) const {
		BigInteger c;
		c.s.clear();
		for(int i=0,g=0;;i++) {
			if(g==0&&i>=s.size()&&i>=b.s.size()) break;
			int x=g;
			if(i<s.size()) x+=s[i];
			if(i<b.s.size()) x+=b.s[i];
			c.s.push_back(x%BASE);
			g=x/BASE;
		}
		while(c.s.size()!=1&&c.s[c.s.size()-1]==0) c.s.pop_back();
		return c;
	}
	BigInteger operator - (const BigInteger& b) const {
		BigInteger c;
		c.s.clear();
		for(int i=0,g=0;;i++) {
			if(g==0&&i>=s.size()&&i>=b.s.size()) break;
			int x=-g;
			if(i<s.size()) x+=s[i];
			if(i<b.s.size()) x-=b.s[i];
			g=0;
			while(x<0) g++,x+=BASE;
			c.s.push_back(x);
		}
		while(c.s.size()!=1&&c.s[c.s.size()-1]==0) c.s.pop_back();
		return c;
	}
	BigInteger operator * (const BigInteger& b) const{
		BigInteger c;
		c.s.clear();
		for(int i=0;i<b.s.size();i++) {
			BigInteger d;
			d.s.clear();
			for(int j=0;j<i;j++) d.s.push_back(0);
			for(int j=0,g=0;;j++) {
				if(g==0&&j>=s.size()) break;
				int x=g;
				if(j<s.size()) x+=s[j]*b.s[i];
				d.s.push_back(x%BASE);
				g=x/BASE;
			}
			c=c+d;
		}
		while(c.s.size()!=1&&c.s[c.s.size()-1]==0) c.s.pop_back();
		return c;
	}
	BigInteger operator * (int num) {
		BigInteger c;
		c.s.clear();
		for(int i=0,g=0;;i++) {
			if(g==0&&i>=s.size()) break;
			int x=g;
			if(i<s.size()) x+=s[i]*num;
			c.s.push_back(x%BASE);
			g=x/BASE;
		}
		while(c.s.size()!=1&&c.s[c.s.size()-1]==0) c.s.pop_back();
		return c;
	}
	friend ostream& operator << (ostream& out,const BigInteger& x) {
		out<<x.s.back();
		for(int i=x.s.size()-2;i>=0;i--) {
			char buf[20];
			sprintf(buf,"%08d",x.s[i]);
			for(int j=0;j<strlen(buf);j++) out<<buf[j];
		}
		return out;
	}
}dp[N][N],C[N][N],fact[N],g[N],zans,fans,ans,GG,HH;
void init() {
	for(int i=0;i<=n;i++) C[i][0]=1,C[i][i]=1;
	for(int i=1;i<=n;i++)
		for(int j=1;j<i;j++) C[i][j]=C[i-1][j-1]+C[i-1][j];	
	fact[0]=1;
	for(int i=1;i<=n;i++) fact[i]=fact[i-1]*i;
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>k;
	init();
	for(int i=1;i<=n;i++) cin>>B[i];
	for(int i=1;i<=n;i++) cin>>G[i];
	sort(B+1,B+n+1);
	sort(G+1,G+n+1);
	dp[1][0]=1;
	while(G[1]>B[cnt+1]&&cnt+1<=n) cnt++;
	dp[1][1]=cnt;
	cnt=(G[1]>B[1]);
	for(int i=2;i<=n;i++) {
		while(G[i]>B[cnt+1]&&cnt+1<=n) cnt++;
		dp[i][0]=dp[i-1][0];
		dp[i][i]=dp[i-1][i-1]*max(0ll,cnt-i+1);
		for(int j=1;j<i;j++) dp[i][j]=dp[i-1][j]+dp[i-1][j-1]*max(0ll,cnt-j+1);
	}
	for(int i=0;i<=n;i++) g[i]=dp[n][i]*fact[n-i];
	fans=0;
	zans=0;
	for(int i=0;i<=k;i++)
		for(int j=i;j<=n;j++) {
			if((j-i)&1) fans=fans+C[j][i]*g[j];
			else zans=zans+C[j][i]*g[j];
		}
	ans=zans-fans;
	cout<<ans;
	return 0;
}

```
