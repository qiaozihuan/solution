思路参考 @皎月半洒花 大佬的思路，用了一种更好理解但效率更低的实现方法。

设 $f_i$ 为以 $i$ 结尾的最长上升子序列的长度，再设 $pre_i$ 为 $\max_{j = 1} ^ i f_j$，则有 $pre_{i - 1} + 1 \geq pre_i \geq pre_{i - 1}$，记 $dif_i = pre_i - pre_{i - 1}$，则 $dif$ 数组中只含有 $0,1$，考虑状压。

将 $dif$ 状压成一个二进制数 $S$，$S$ 的最低位代表 $dif_1$。

设状态比较好想，因为 $S$ 比较大，所以猜想另一位大概率是排列的长度，所以设 $dp_{i,S}$ 表示排列长度为 $i$，$dif$ 数组为 $S$ 时的排列数（排列的长度就是 $\operatorname{popcount}(S)$）。

新加入的数肯定是整个排列中最大的数，所以肯定是要在上一个状态中插入 $1$ 的，考虑枚举插入的位置 $k$（相当于把 $1$ 插入在第 $k - 1$ 和第 $k$ 位之间，$k = 0$ 时相当于插在末位）。

但插入一个新数肯定会使新状态的 $k + 1 \sim i - 1$ 位发生变化，显然新状态中下一个 $1$ 的位会归零，但下下个 $1$ 不会归零，因为插入一个新数相当于让 $pre_k$ 加了 $1$，在上一个状态中 $pre_{k} = pre_{k + 1} = pre_{k + 2} = \cdots = pre_{pos - 1} = pre_{pos} - 1$，现在 $pre_k$ 加了 $1$，那么 $pre_k = pre_{pos}$，从而有 $pre_{pos - 1} = pre_{pos}$，所以 $dif_{pos} = 0$，但下下位（记为 $pos'$）依旧有 $pre_{pos'} = pre_{pos} + 1$，所以 $pre_{k} = pre_{pos'} - 1$。

这里采用的是暴力找下一位为 $1$ 的数，效率较劣。

$n$ 达到 $28$ 时，状压完全不能满足时限，这个时候就要打表了。

为了方便，这里只打了 $n \geq 25$ 的表，如果担心效率问题，可以把 $n \geq 20$ 的表打出来，其余的直接用状压 DP。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 27,S = 1 << N;
const int MOD = 998244353;
const int Ans[5] = {102117126,819818153,273498600,267588741};
int n;
int dp[2][S];//状态的最低位为dif[1] 
int lowbit(int x){
	return x & (-x);
}
int popcount(int x){
	int ret = 0;
	while(x){
		ret++;
		x -= lowbit(x);
	}
	return ret;
}
int qpow(int x,int y){
	int ret = 1;
	while(y){
		if(y & 1)
			ret = 1ll * ret * x % MOD;
		x = 1ll * x * x % MOD;
		y >>= 1;
	}
	return ret;
}
void print(int x){
	for(int i = 0;i <= 5;i++)
		cout << ((x & (1 << i)) >> i);
	cout << ' ';
} 
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n;
	if(n >= 25){
		cout << Ans[n - 25];
		return 0; 
	}
	dp[0][0] = 1;
	for(int i = 1,now = 1;i < n;i++,now ^= 1){
		fill(dp[now],dp[now] + (1 << i),0);
		for(int j = 0;j < (1 << (i - 1));j++){
			(dp[now][j << 1] += dp[now ^ 1][j]) %= MOD;
			for(int k = i - 1;k >= 0;k--){
				//cout << i - 1 << ' ' << k << ':';
				//print(j);
				int nex = (j >> k << (k + 1)) | (1 << k) | (j & ((1 << k) - 1));//在第k - 1位和第k位之间插入1 
				//print(nex); 
				for(int pos = k + 1;pos <= i - 1;pos++){//找到k下一位为1的位，将其归0
					//cout << pos << ' ';
					if(nex & (1 << pos)){
						//cout << pos << ' ';
						nex ^= (1 << pos);
						break;
					}
				}
				//print(nex);
				//cout << '\n'; 
				(dp[now][nex] += dp[now ^ 1][j]) %= MOD;
			}	
		}
	}
	long long ans = 0;
	for(int i = 0;i < (1 << (n - 1));i++)
		(ans += 1ll * dp[(n - 1) & 1][i] * (popcount(i) + 1) % MOD) %= MOD;
	for(int i = 1;i <= n;i++)
		(ans *= qpow(i,MOD - 2)) %= MOD;
	cout << ans;
	return 0;
}
```
