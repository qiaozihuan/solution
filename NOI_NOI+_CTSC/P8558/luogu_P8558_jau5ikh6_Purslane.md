# Solution

考虑分开计算我们撞到三个方向上的墙的答案。

不妨假设我们撞到与 $x$ 轴垂直的墙上。也就是最后一刻的坐标的第一维必然为 $0$，我们假设为 $(0,p,q)$。我们能安全抵达这个位置的概率实际上为 $\dfrac{1}{3^{A+(B-p)+(C-q)}} \times C_{A+(B-p)+(C-q)}^{A} \times C_{(B-p)+(C-q)}^{B-p}$。

于是我们尝试枚举 $p+q$，计算上式的总值，再乘上 $\dfrac{(p+q)^k}{3}$ 即可。

然后肉眼可见的，当 $p+q$ 固定的时候，这个式子的前面两项是固定的。我们只需要计算 $\sum C_{(B-p)+(C-q)}^{B-p}$。

然后考虑我们设 $B-p=a$，$C-q=b$。那有啥限制呢？

- $a+b=T$，$T=B+C-(p+q)$，在我们固定 $p+q$ 的时候是一个常数。
- $0 \le a \le B$，$0 \le b \le C$。

所以我们可以据此求出 $a$ 的界：$[\max\{0,T-C\},\min\{B,T\}]$。

然后我们求 $\sum_{a=d}^u C_T^a$。$d$ 和 $u$ 表示上下界。

不过我们发现，根据组合数的定义，当 $a < 0$ 或者 $a>T$ 的时候，都有 $C_T^a=0$。因此我们可以修改上界 $u$ 和下界 $d$，变成 $d=T-C$，$u=B$。于是这个形式就优美啦：$\sum_{a=T-c}^B C_T^a$。

但是这个和式还是超几何形式的，我们可以考虑使用递归求解法。

$$\sum_{a=T-c}^B C_T^a = \sum_{a=T-c}^B C_{T-1}^a+C_{T-1}^{a-1} = 2(\sum_{a=T-1-c}^B C_{T-1}^a)-C_{T-1}^{T-c-1}-C_{T-1}^{B}$$

于是 $O(n)$ 解决了这道题。

话说部分分还可以用生成函数 + NTT 卷，果然部分分比正解好想，但是知识点更高级，~~还获得了更长的代码和更低的分。~~

```cpp
#include<bits/stdc++.h>
#define ll long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e7+10,MOD=998244353;
int A,B,C,k,_3,frac[MAXN],inv[MAXN],dp[MAXN],pw[MAXN],flg[MAXN];
ll qpow(ll base,ll p) {
	ll ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
void init(int mx) {
	vector<int> pr;
	pw[1]=1;
	ffor(i,2,mx) {
		if(flg[i]==0) pw[i]=qpow(i,k),pr.push_back(i);
		for(auto v:pr) {
			if(i*v>mx) break;
			flg[i*v]=1,pw[i*v]=1ll*pw[i]*pw[v]%MOD;
			if(i%v==0) break;
		}
	}
	frac[0]=1;
	ffor(i,1,mx) frac[i]=1ll*frac[i-1]*i%MOD;
	inv[mx]=qpow(frac[mx],MOD-2);
	roff(i,mx-1,0) inv[i]=1ll*inv[i+1]*(i+1)%MOD;
	return ; 
}
int Com(int u,int d) {if(u<0||u>d) return 0;return 1ll*frac[d]*inv[u]%MOD*inv[d-u]%MOD;}
int solve(int A,int B,int C) {
	int ans=0,_3p=qpow(_3,A);
	dp[0]=1;
	ffor(T,0,B+C) {
		_3p=1ll*_3p*_3%MOD;
		int mul=1ll*_3p*pw[B+C-T]%MOD;
		mul=1ll*mul*Com(A,A+T)%MOD;
		if(T) dp[T]=1ll*(1ll*dp[T-1]*2-1ll*Com(T-C-1,T-1)-1ll*Com(B,T-1))%MOD;
		ans=(ans+1ll*mul*dp[T]%MOD)%MOD;
	}
	return ans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>A>>B>>C>>k;
	init(20000000),_3=qpow(3,MOD-2);
	cout<<((1ll*solve(A,B,C)+1ll*solve(B,A,C)+1ll*solve(C,A,B))%MOD+MOD)%MOD;
	return 0;
}
```
