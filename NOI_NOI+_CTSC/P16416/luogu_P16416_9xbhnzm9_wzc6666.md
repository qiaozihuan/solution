首先，很容易发现一个性质，根本没有那么多景区，最多选到 $5001$，也就是 $n+1$。

为什么是这样呢，这就涉及到一个结构了，前面有一段是满的，然后空了一个位置 $p$，则后面所有同学都满足 $c_i = p$。

刻画出了结构就要想可不可以 dp，我们得考虑一次转移一段，首先取 $k$ 个 $c_i = p$ 的，然后取 $1$ 个 $c_i \ne p$。

设 $dp_{i,j}$ 为放了前 $i$ 位，有几个空着的位置，这里说空着的不是不放，而是到最后再计算，空着的即为 $c_i = p$ 的。

取 $c_i = p$ 时，我们能知道这个数在排列中的位置，比如说 $p+1$ 的位置在排列中的位置就一定为 $p$。所以，每个点的值是固定的，$l$ 到 $r$ 区间内的值乘起来可以 $n^2$ 维护，在我的代码中体现为 $val$。

然后转移，乘上一个排列数，再乘预先准备好的 $val$ 转移就行了。

但是你考虑那个空出来的数，你到最后计算的时候不知道要填什么，可能你又填了一个 $c_i = p$ 的，这个情况不合法，但是你算进去了。

我们可以使用二项式反演的思路（不会二项式反演也行！这个属于 $k = 0$ 的情况，用容斥的思路想即可），钦定若干位必须取 $c_i = p$，但是目前我们的时间复杂度已经 $n^2$ 了，没法再开维了。

怎么办？每次转移的时候可以钦定这位不取，转移到 $dp_{k,j}$，然后系数变成负的，这样你钦定两位就变回正的了！

正常的容斥都是先 dp 再容斥，这个题边 dp 边容斥是很关键的，我认为也是这题的难点。

接下来，我们想答案如何计算。

答案可以分成两段，这个是我们首先发现的性质，第一段我们 dp 出来了，后面的可以参照维护 $val$ 的方式，直接算，时间复杂度还是 $n^2$，乘组合数就是把要放到后面的选出来，然后前面全排列。

代码如下，细节比较多，可以慢慢写。

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N = 5010,mod = 998244353;
int n;
int c[N],a[N],b[N];
int fac[N],ifac[N];
int cnt[N];//每个c[i]的出现次数，这是均摊优化到n^2的关键 
int dp[N][N];//前i个位置取完，有j个位置不确定
int val[N][N];//从l取到r的乘积
int ans = 0;
int qpow(int a,int b){
	int res = 1;
	while(b){
		if(b&1)res = res*a%mod;
		a = a*a%mod;
		b>>=1;
	}
	return res;
}
void init(){
	fac[0] = 1;
	for(int i = 1;i<=n;i++){
		fac[i] = fac[i-1]*i%mod;
	}
	ifac[n] = qpow(fac[n],mod-2);
	for(int i = n-1;i>=0;i--){
		ifac[i] = ifac[i+1]*(i+1)%mod;
	}
	for(int l = 1;l<=n;l++){
		c[l] = min(c[l],n+1);//这个非常重要!!!我因为这个RE了 
		cnt[c[l]]++;
		val[l][l] = (a[l]*l%mod+b[l])%mod;
		int tot = 1ll;
		for(int r = l+1;r<=n;r++){
			tot = tot*(a[r-1]*r%mod+b[r-1])%mod;
			val[l][r] = (a[r]*l%mod+b[r])*tot%mod;
		}
	}
}
int C(int a,int b){
	if(b>a)return 0;
	return fac[a]*ifac[b]%mod*ifac[a-b]%mod;
}
int A(int a,int b){
	if(b>a)return 0;
	return fac[a]*ifac[a-b]%mod;
}
signed main(){
	cin>>n;
	for(int i = 1;i<=n;i++)cin>>c[i];
	for(int i = 1;i<=n;i++)cin>>a[i];
	for(int i = 1;i<=n;i++)cin>>b[i];
	init();
	dp[0][0] = 1;
	for(int i = 0;i<n;i++){//此处使用刷表法转移 
		for(int j = 0;j<=i;j++){
			int p = i+1;
			for(int k = p;k<=min(n,p+cnt[p]);k++){
				dp[k][j+1] = (dp[k][j+1]+dp[i][j]*val[p][k]%mod*A(cnt[p],k-p)%mod)%mod;
			}
			for(int k = p;k<=min(n,i+cnt[p]);k++){
				dp[k][j] = ((dp[k][j]-dp[i][j]*val[p][k]%mod*A(cnt[p],k-p+1)%mod)%mod+mod)%mod;
			}
		}
	}
	for(int p = 1;p<=n+1;p++){
		if(cnt[p]<n-p+1)continue;
		int lft = A(cnt[p],n-p+1);//剩下的贡献 
		for(int j = p+1;j<=n+1;j++){
			lft = (a[j-1]*j+b[j-1])%mod*lft%mod;
		}
		for(int j = 0;j<p;j++){
			ans = (ans+dp[p-1][j]*fac[j]%mod*lft%mod)%mod;
		}
	}
	cout<<ans<<"\n";
	return 0;
}
```
