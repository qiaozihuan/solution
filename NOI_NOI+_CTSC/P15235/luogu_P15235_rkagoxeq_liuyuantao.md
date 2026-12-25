[link](https://www.luogu.com.cn/problem/P15235)

一开始看其他题解的时候没看懂，后面自己整理思路做出来了就有了这篇题解 ~~(个人认为比较详细)~~。  
先特判 $l=r$。之后记选择的序列（牌）排序后为 $A$，亦记 $B_i=i\oplus (i+1)$。  
关注序列中相邻的两个数 $(i,j)$。可得 $i \oplus j=\oplus_{i}^{j-1}B_i$。所以原问题转化为任选 $B_i(i \in [l,r-1])$ 中的数异或可得到的不同结果。记 $k=\log_2(\operatorname{lowbit}(i+1))$。  
打表可知 $B_i=2^{k+1}-1$。考虑证明。
::::info[证明1]
由 $\operatorname{lowbit}$ 的性质知二进制第 $k+1$ 位（从右向左）以后的数位异或后必为 $0$。  
对 $i$：第 $k+1$ 位为 $0$。第 $k+1$ 位以前为 $1$。  
对 $i+1$：第 $k+1$ 位为 $1$。第 $k+1$ 位以前为 $0$。  
故 $B_i=2^{k+1}-1$。  
例子：$(101)_2 \oplus (110)_2 =(011)_2$。
::::
因为 $t \oplus t=0$，所以将 $B$ 排序并去重，剩余元素个数记为 $m$。观察样例发现答案为 $2^m-1$。考虑证明。
::::info[证明2]  
考察 $B$ 中相邻的两个数 $2^i-1,2^j-1(i<j)$。我们从大到小确定 $B$ 中每个元素的选取状态。发现比 $j$ 大的元素的状态确定后，$j$ 的选取与否可以独立影响第 $i+1$ 位到第 $j$ 位的结果。最后一位也是独立的。所以每次确定状态都会使可能数翻倍。确定 $m$ 次后恰有 $2^m$ 种可能。去掉爆 $0$ 即为答案 $2^m-1$。  
例子：确定 $(1111)_2$ 和 $(0011)_2$ 时，$(1111)_2$ 可以独立影响第 $3 \sim 4$ 位。
::::
我们只需求 $m$ 的值即可。因为 $r \le 10^{18}<2^{60}$，所以 $k$ 最多有 $60$ 种（由 $\operatorname{lowbit}$ 决定），故 $m \le 60$。可以枚举 $k$ 判断 $B_i=2^{k+1}-1$ 是否存在。这等价于判断是否存在 $x \in [l+1,r]$ 使得 $\operatorname{lowbit}(x)=2^k$，即 $x \bmod 2^{k+1}=2^k$。  
这个问题可以转化为判断 $[l+1,r]$ 内 $2^k$ 和 $2^{k+1}$ 的倍数数量是否相同。利用端点判断是简单的。  
时间复杂度 $O(q \log r)$。

[AC code](https://www.luogu.com.cn/record/262208422)

```cpp
#include<bits/stdc++.h>

using namespace std;

#define LL long long

LL q,l,r,ans;

LL check(LL x){
	LL y=ceil(1.0*l/x),z=r/x;
	return z-y+1;
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>q;
	while(q--){
		cin>>l>>r;
		if(l==r)cout<<0<<'\n';
		else{
			l++;
			ans=0;
			for(LL i=1;i<=r;i<<=1){
				if(check(i)!=check(i<<1)){
					ans++;
				}
			}
			ans=(1ll<<ans)-1;
			cout<<ans<<'\n';
		}
	}
	
	
	return 0;
}
```
