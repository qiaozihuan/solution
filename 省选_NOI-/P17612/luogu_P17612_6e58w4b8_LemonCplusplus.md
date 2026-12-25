## 题意

这个题的题意挺清晰的，难点在于咋实现。是说给定正奇数 $n$ 和正整数 $k$，要求找到一个与 $n$ 互质的正奇数 $u\in[1,n)$，使得 Binary GCD 算法中所有 $b=v_2(y-x)$ 之和 $K(u,n)=k$；不存在则输出 $-1$。

这题一开始懵掉了，打了个暴力，主要还是没有好的思路，这题思路挺重要的。

## 思路

发现 Binary GCD 是一种转换，所以：

对于正奇数 $x,y$，每次操作等价于：

$$
(x,y)\to \left(\min(x,y),\ \frac{|x-y|}{2^{v_2(|x-y|)}}\right)
$$

因为 $x,y$ 都是奇数，所以 $|x-y|$ 是偶数，$v_2(|x-y|)\ge 1$，即每一步至少贡献 $1$ 到 $K$。

如果 $\gcd(x,y)=1$，那么算法结束时一定是 $(1,1)$。

注意到反推更容易一点，所以从终点 $(1,1)$ 倒推。

一次正向操作：

$$
(a,b)\to (a,c),\quad c=\frac{b-a}{2^t},\ t=v_2(b-a)
$$

那么反向操作就是：

$$
(a,c)\to (a,\ a+c\cdot 2^t),\quad t\ge 1
$$

每次反向操作会把当前的 $k$ 增加 $t$。

所以问题变成：

从 $(1,1)$ 出发，经过若干次反向操作，最终得到 $(u,n)$，且所有 $t$ 之和恰好等于 $k$。

注意到对任意 $n>1$，一定可以取到 $u=1$。

因为从 $(1,1)$ 出发，先做一次 $t=1$ 的反向操作：

$$
(1,1)\to (1,3)
$$

然后不断把较大的数翻倍再加 $1$，就可以得到：

$$
1,3,7,15,31,\dots,2^m-1
$$

也就是说，所有 $2^m-1$ 这样的数都可以由 $u=1$ 到达。

对于一般的奇数 $n$，我们只需要在反向过程中选择合适的 $t$，使得较大的数恰好变成 $n$。由于每一步至少贡献 $1$，所以 $K(1,n)$ 存在一个最小值。

当 $k$ 小于这个最小值时，无解。

反之，当 $k$ 足够大时（小于上界），可以通过在某些步骤中增大 $t$ 来消耗多余的 $k$，因此一定有解。

这个思路比较好实现。

对 $n=1$：

不存在 $u\in[1,n)$，直接输出 $-1$。

对 $n>1$：

- 若 $k$ 过小，输出 $-1$；
- 否则可以构造 $u=1$ 或较小的奇数 $u$。

所以模拟反向过程：从 $(1,1)$ 开始，每次选择合法的 $t$，使得较大数不超过 $n$，并累计 $k$。如果最终恰好等于 $k$ 且较大数等于 $n$，则输出对应的 $u$。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int main(){
	ios::sync_with_stdio(false);cin.tie(nullptr);
	int T;cin>>T;
	while(T--){
		ll n,k;cin>>n>>k;
		if(n==1){
			cout<<-1<<'\n';
			continue;
		}
		ll m=n-1;
		int L=63-__builtin_clzll(m);
		ll mn=L,mx=L;
		for(int a=1;a<=62;a++){
			ll pw=1LL<<a;
			if(pw>=n)break;
			ll u=n-pw,kv;
			if(u==1)kv=a;
			else kv=(ll)a+(63-__builtin_clzll(u-1));
			if(kv>mx)mx=kv;
		}
		if(k<mn||k>mx)cout<<-1<<'\n';
		else if(k==mn)cout<<1<<'\n';
		else{
			for(int a=1;a<=62;a++){
				ll pw=1LL<<a;
				if(pw>=n)break;
				ll u=n-pw,kv;
				if(u==1)kv=a;
				else kv=(ll)a+(63-__builtin_clzll(u-1));
				if(kv==k){
					cout<<u<<'\n';
					break;
				}
			}
		}
	}return 0;
}
```

[link](https://www.luogu.com.cn/record/301299633)

## 复杂度

明显是 $O(\log n)$ 的。
