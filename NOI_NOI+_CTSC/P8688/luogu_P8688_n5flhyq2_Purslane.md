# Solution

不用 Lucas 换一种视角理解。

考虑 $v_p(n!) = \sum_{i=1} \lfloor \dfrac{n}{p^i} \rfloor$。还是根据 Lengdre 定理，有 $v_p(n!)=\dfrac{n-S_p(n)}{p-1}$。其中 $S_p(n)$ 是 $p$ 进制下 $n$ 的数位和。

因此 $v_p(C_n^m)=\dfrac{(n-S_p(n))-(m-S_p(m))-((n-m)-S_p(n-m))}{p-1}$。于是题要求 $S_p(j)+S_p(i-j) > S_p(i)$。很显然，这相当于 $p$ 进制加法 $(i-j)+j$ 产生了进位。相当于 $p$ 进制下 $i$ 有一位比 $j$ 小。

所以我们发现，只要 $i$ 有一位比 $j$ 对应的位小就可以。因此我们考虑找到 $i$ 的每一位都大于等于 $j$ 对应的位的情况。拿总情况减去这些情况即可。

那么就数位 DP 啦。考虑我们我们对于 $i$ 和 $j$ 填数的唯一限制就是能不能比上限 $i$ 和 $j$ 大。

于是就可以开两个维度记录 $i$ 和 $j$ 前面是否有小于 $n$ 和 $m$ 对应位的情况。$1$ 就代表这一位可以瞎填数。$0$ 代表这一位必须严格小于限制的对应位。我们依次分类讨论所有情况。

1. 两维的限制分别是 $11$。那么随心所欲，可以填 $\frac{p(p+1)}{2}$ 种，转移到 $11$。
2. 两维的限制是 $10$。这说明 $i$ 随心所欲，$j$ 必须小于等于 $m$ 的对应位。转移非常简单，假设 $m$ 的对应位为 $t$。转移到 $10$ 的有 $p-t$ 种，转移到 $11$ 的有 $\frac{t(t+1)}{2}+t(p-t)$ 种。
3. 两维的限制是 $01$。这说明 $i$ 有限制，比如小于等于 $t$，$j$ 随随心所欲。转移到 $01$ 的有 $t+1$ 种。转移到 $11$ 的有 $\frac{t(t+1)}{2}$。
4. 两维的限制是 $00$。这个很复杂。设 $i$ 的限制为 $x$，$j$ 的限制为 $y$。我们考虑这个状态转移到 $00/01/10/11$ 四种情况。

	- 4.1 转移到 $00$。这说明，$i$ 选了 $x$，$j$ 选了 $y$。有 $[x \ge y]$ 种。
   - 4.2 转移到 $10$。说明，$i$ 选了小于 $x$，$j$ 选了 $y$。有 $\max\{x-y,0\}$ 种。
   - 4.3 转移到 $01$。说明，$i$ 选了 $x$，$j$ 选了小于 $y$。有 $\min\{x+1,y\}$ 种。
   - 4.4 转移到 $11$。说明，$i$ 选了小于 $x$，$j$ 选了小于 $y$。那么考虑计算 $\sum_{i=0}^{x-1} \min\{i+1,y\}$。如果 $x \le y$，那么这个东西就是 $\frac{x(x+1)}{2}$。否则这个东西是 $\frac{y(y+1)}{2}+y(x-y)$。
   
然后代码非常好写。顺便通过了弱化版 [P6669](https://www.luogu.com.cn/problem/P6669)。

我爱分讨。

校内模拟赛给 $k$ 加了一个幂次。大家可以尝试思考一下。

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXM=60+5,MOD=1e9+7;
int T,k,n,m,dp[MAXM][2][2];
vector<int> div(int n) {
	vector<int> res;
	while(n) res.push_back(n%k),n/=k;
	return res;	
}
int N[MAXM],M[MAXM],tot;
int sum(int p) {
	int a=p,b=p+1;
	if(a%2==0) a/=2; else b/=2;
	a%=MOD,b%=MOD;
	return a*b%MOD;	
}
int solve(void) {
	memset(dp,0,sizeof(dp));
	vector<int> vc1=div(n),vc2=div(m);
	tot=max(vc1.size(),vc2.size());
	memset(dp,0,sizeof(dp)),memset(N,0,sizeof(N)),memset(M,0,sizeof(M));
	ffor(i,0,vc1.size()-1) N[tot-i]=vc1[i];
	ffor(i,0,vc2.size()-1) M[tot-i]=vc2[i];
	dp[0][0][0]=1;
	ffor(i,0,tot-1) {
		dp[i+1][1][1]=(dp[i+1][1][1]+dp[i][1][1]*sum(k))%MOD;
		
		dp[i+1][1][1]=(dp[i+1][1][1]+(sum(M[i+1])+M[i+1]*(k-M[i+1]))%MOD*dp[i][1][0])%MOD;
		dp[i+1][1][0]=(dp[i+1][1][0]+(k-M[i+1])*dp[i][1][0])%MOD;
		
		dp[i+1][0][1]=(dp[i+1][0][1]+(N[i+1]+1)*dp[i][0][1])%MOD;
		dp[i+1][1][1]=(dp[i+1][1][1]+sum(N[i+1])*dp[i][0][1])%MOD;
		
		int x=N[i+1],y=M[i+1];
		dp[i+1][0][0]=(dp[i+1][0][0]+dp[i][0][0]*(x>=y))%MOD;
		dp[i+1][1][0]=(dp[i+1][1][0]+dp[i][0][0]*max(0ll,x-y))%MOD;
		dp[i+1][0][1]=(dp[i+1][0][1]+dp[i][0][0]*min(x+1,y))%MOD;
		if(x<=y) dp[i+1][1][1]=(dp[i+1][1][1]+sum(x)*dp[i][0][0])%MOD;
		else dp[i+1][1][1]=(dp[i+1][1][1]+(sum(y)+y*(x-y))%MOD*dp[i][0][0])%MOD;
	}
	int al=(dp[tot][0][0]+dp[tot][0][1]+dp[tot][1][0]+dp[tot][1][1])%MOD;
	int cnt=sum(m+1)+(n-m)%MOD*((m+1)%MOD)%MOD-al;
	return (cnt%MOD+MOD)%MOD;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T>>k;
	while(T--) cin>>n>>m,m=min(m,n),cout<<solve()<<'\n';	
	return 0;
}
```
