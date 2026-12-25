思路非常传统的一道题，对于我这种思维非常差的选手很友好。

---

感觉 $B=\text{sorted(A)}$ 非常苛刻，手玩一下，就能发现以下**等价**条件：

- 对于所有下标 $i$ 满足 $a_i=x$，$[1,i]$ 里的数都不超过 $x+1$。

为什么？从小到大考虑，最小值为 $mn$，若 $a_i=mn$ 的下标某个不满足条件，对这个 $i$ 找到最大的 $j\in[1,i-1]$ 且 $a_j>mn+1$，$j$ 就必然使 $[j+1,i]$ 里的最小值数量减少。

画出来大概是这个状物：

![](https://cdn.luogu.com.cn/upload/image_hosting/poldnw07.webp)

现在考虑计数，如果仅有 $a_n$ 的限制（大部分空白），容易想到以前缀最大值为界划分出 $k$ 个区间，区间内的数都是代表这个区间的前缀最大值或它减一，这部分总方案就是 $2^{n-1-k}$。而在值域上选前缀最大是 $\binom{v}{k}$（$v$ 为这段值域的长度），选其位置就是 $\binom{n-2}{k}$。三者乘一起就是答案。

$Q$ 个限制点？对每个限制点中间的空隙做一次就行。具体的，设 $dp_{i,0/1}$ 表示走到第 $i$ 个限制点，前面选出的最大值是 $v_i$ 还是 $v_i+1$，转移是朴素的，注意一下能选的值域长度即可。

时间复杂度 $O(n)$，$Q \le 100$ 是干扰条件。

:::success[代码]
这里得大力感谢出题人，边界条件极少！若是改几处数据范围和题面，就能变成史题。
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e6+7,mod=1e9+7,S=107;
int n,m,q,c[S],v[S];
ll dp[S][2],mi[N],inv[N],C[N],mul[N],mul_[N];//=mx+0/1
ll C_(int n,int m){
	return mul[n]*mul_[m]%mod*mul_[n-m]%mod;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	mi[0]=1,mul_[0]=mul[0]=1;
	for(int i=1;i<N;i++){
		mi[i]=(mi[i-1]+mi[i-1])%mod;
		inv[i]=(i==1?1:inv[mod%i]*(mod-mod/i)%mod);
		mul[i]=mul[i-1]*i%mod,mul_[i]=mul_[i-1]*inv[i]%mod;
	}
	cin>>n>>q,dp[1][0]=1;
	for(int i=1;i<=q;i++) cin>>c[i]>>v[i];
	C[0]=1;
	for(int j=1;j<q;j++){
		int len=c[j+1]-c[j]-1,k=v[j+1]-v[j]+1;
		//0->1
		for(int i=1;i<=len;i++) C[i]=C[i-1]*(k-i+1)%mod*inv[i]%mod;
		for(int i=0;i<=len;i++){
			dp[j+1][1]=(dp[j+1][1]+
			dp[j][0]*C[i]%mod*mi[len-i]%mod*C_(len,i)%mod)%mod;
		}
		//0->0,1->1
		if(v[j+1]==v[j]-1) continue;
		k=v[j+1]-v[j];
		for(int i=1;i<=len;i++) C[i]=C[i-1]*(k-i+1)%mod*inv[i]%mod;
		for(int i=0;i<=len;i++){
			ll w=dp[j][0]*C[i]%mod*mi[len-i]%mod*C_(len,i)%mod;
			dp[j+1][0]=(dp[j+1][0]+w)%mod;
			dp[j+1][1]=(dp[j+1][1]+mod-w+dp[j][1]*C[i]%mod*mi[len-i]%mod*
			C_(len,i)%mod)%mod;
		}
		//1->0
		if(v[j+1]==v[j]) continue;
		k=v[j+1]-v[j]-1;
		for(int i=1;i<=len;i++) C[i]=C[i-1]*(k-i+1)%mod*inv[i]%mod;
		for(int i=0;i<=len;i++){
			ll w=dp[j][1]*C[i]%mod*mi[len-i]%mod*C_(len,i)%mod;
			dp[j+1][1]=(dp[j+1][1]+mod-w)%mod;
			dp[j+1][0]=(dp[j+1][0]+w)%mod;
		}
	}
	cout<<(dp[q][0]+dp[q][1])%mod;
	return 0;
}
```
