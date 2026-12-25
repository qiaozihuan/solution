[本文已同步至博客，欢迎食用](https://www.cnblogs.com/yc-lain/articles/23586540)

很有意思的题。

考虑转化到格点上：在随机取完之后排序显然等价于从小到大随机分，因此我们把 B 和 A 从小到大取过的奶龙只数定义为 $(x,y)$，于是可以认为总分配种数为 $(0,0)→(n,n)$ 共 $\binom{2n}{n}$ 种路径。  

再考虑如何实现胜利 $k$ 局：对于一个点 $(x,y)$，定义 $D=x-y$，说明在最小的这一批奶龙之中 B 比 A 多拿了 $D$ 个，A 可以用稍微大点的奶龙击败她，因此 A 最少赢 $D$ 轮。  
相反，在这一批奶龙之中如果 A 捏了更多小的，小到她必输无疑。那么 A 最多赢 $n-(-D)=n+D$ 轮。  
不难发现，A 可以通过更改出牌顺序让自己胜利轮数改变 $1$，也就是说她在 $(x,y)$ 点上的胜利轮数 $k\in[D,n+D]$。

由于我们要求正好赢 $k$ 轮，因此有 $D\le k,n+d\ge k$。回到网格中就是 $x-y\ne k+1(l_1),y-x\ne n-k+1(l_2)$。

于是题意转化为了：**求 $(0,0)→(n,n)$ 且 不触碰 $l_1$ 与 $l_2$ 的种类数**。  

正难则反，考虑反射原理：把起点沿着 $l_1$ 对称，会得到点 $(k+1,-k-1)$，从对称点走到终点的总路径与原命题等价。计算得到步数为 $\binom{2n}{n-k-1}$。 同理，把终点沿着 $l_2$ 对称，会得到点 $(k-1,2n-k+1)$，计算得到步数为 $\binom{2n}{k-1}$。  
接着考虑容斥，同时触碰两条线的路径被减了两次，但是由于 $l_1$ 和 $l_2$ 的距离是 $(k+1)+(n-k+1)=n+2$，但是我们最多走 $n$ 的距离，因此不存在同时碰到两条线的路径。

于是，最终合法路径数就是 $\binom{2n}{n}-\binom{2n}{n-k-1}-\binom{2n}{k-1}$。别忘了除掉总路径 $\binom{2n}{n}$ 得到概率。

::::success[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
int n,t,mul[4000005];//别忘了初始化到2n
int qpow(int a,int b){
	int ans=1;
	while(b){
		if(b%2)ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int C(int a,int b){
	return mul[a]*qpow(mul[b],mod-2)%mod*qpow(mul[a-b],mod-2)%mod;
}
signed main(){
	mul[0]=mul[1]=1;
	cin>>n;
	for(int i=2;i<=4000001;i++)mul[i]=mul[i-1]*i%mod;
	int m=qpow(C(2*n,n),mod-2),c=C(2*n,n);
	for(int k=0;k<=n;k++){
		cout<<((c+mod-C(2*n,k-1)+mod-C(2*n,n+k+1)+mod)%mod*1ll*m)%mod<<"\n";
	}
}
```


::::
