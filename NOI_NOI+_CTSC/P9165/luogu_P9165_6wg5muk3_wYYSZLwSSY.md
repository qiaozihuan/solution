给主题库唯一能交的通信题写个题解。
## 题解
先考虑一些绝对过不去的做法。考虑直接把原数组传出去，设一个数正确的概率为 $p$（这里显然是 $50\%$）那么一次通信正确的概率为：
$$p^{10^2} \approx 8 \times 10^{-32}$$
低的很。

我们看这个式子，想要增大这个值的最显然的方法是将 $p$ 减小。因此考虑我们把每个数多传几个，因为值域很大，我们可以认为一个数变化后一定会变成没有出现的数，那么多传的数中只要有两个相同的数，就认为是原数。这样只要有两个数是没有变化的，这个数字就可以正确传递。设一个数复制 $a$ 遍，那么 $p=1-(C^1_a+C^0_a)\times 0.5^a$。当 $a=30$ 时，一个测试点正确的概率就比较高了。

这个算法期望得分 $25$ 分。

再次考虑这个算法为什么正确率低，其实一个很大的原因是有一个较大的指数。换句话说，我们必须要求每一个数字都不能出错（或者说每一个数字都要有一个出现次数大于等于 $2$ 的众数）。那么我们能不能用一些东西来表示原数，使得原数在实际上变多，然后只要有 $100$ 个是正确的就行呢？

考虑将原数列看成一个多项式，我们保留比较多的点值，然后用正确的点值插值回来。设 $f_x= \sum^{99}_{i=0} a_{i} x^i$，我们计算出 $x$ 等于 $1$ 到 $n$ 的 $n$ 个点值，把它传出去，解密时找到 $100$ 个正确的值用拉格朗日插值插回来。

那么如何判定哪 $100$ 个是正确的呢？考虑融合第一种方法，把算出来的值复制 $a$ 次，然后有出现次数大于等于 $2$ 的众数的值是正确的。这样一来也提高了正确率，一个测试点的正确率大概是个：

$$(\sum^{n}_{i=100} C^i_{n}(1-p)^{n-i}p^i)$$

其中 $p=1-(C^1_a+C^0_a)\times 0.5^a$。

当 $a=4$ 时，$n=\frac{750}{4}=187$；当 $a=5$ 时，$n=150$。这两个选择一个测试点的正确率都在 $99\%$ 之上。可以通过。建议用 $a=5$ 因为正确率更高而且常数小。

一点小细节是，这个拉插是要求出来式子本身的，而一般方法求式子本身复杂度是 $O(n^3)$ 的，不能通过。可以考虑求出来 $\prod_{i=1}^{100}(x-x_i)$ 然后每次算的时候模拟一个简单的除法，这样时间复杂度就是 $O(n^2)$，~~虽然也有可能卡常，用 grader 调试的时候注意一下要复制三遍 `Encode`。~~

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
constexpr int N=150,K=5,MOd=998244353,len=100;
vector <signed> Encode ( vector <signed> vec ){
	auto xl=vec;
	vec.clear();
	for(int i=1;i<=N;++i){
		int tp=1,sum=0;
		for(int j=0;j<len;++j){
			sum=(tp*xl[j]+sum)%MOd;
			tp=tp*i%MOd;
		}
		for(int i=1;i<=K;++i)vec.push_back(sum);
	}
	return vec;
}
int ksm(int x,int y=MOd-2){
	int sum=1;
	while(y){
		if(y&1)sum=sum*x%MOd;
		x=x*x%MOd;
		y>>=1;
	}
	return sum;
}
int inv[205];
int a[205],b[205],x[205],y[205];
int num,c[205],sum[205];
vector <signed> Decode ( vector <signed> vec ){
	auto xl=vec;
	vec.clear();
	int num=0;
	for(int i=0;i<N*K;i+=K){
		sort(xl.begin()+i,xl.begin()+i+K);
		for(int j=2;j<=K;++j){
			if(xl[i+j-1]==xl[i+j-2]){
				x[++num]=i/K+1;
				y[num]=xl[i+j-1];
				break;
			}
		}
	}
	for(int i=0;i<=200;++i)inv[i]=ksm(i);
	memset(a,0,sizeof(a));
	a[0]=1;
	for(int i=1;i<=len;++i){
		memset(b,0,sizeof(b));
		for(int j=1;j<=len;++j)b[j]=a[j-1];
		for(int j=0;j<=len;++j)a[j]=(a[j]*(-x[i])+b[j])%MOd;
	}
	memset(sum,0,sizeof(sum));
	for(int i=1;i<=len;++i){
		memset(b,0,sizeof(b));
		memcpy(c,a,sizeof(c));
		for(int j=len;j;--j){
			b[j-1]=c[j];
			c[j-1]=(c[j-1]-c[j]*(-x[i]))%MOd;
			c[j]=0;
		}
		for(int j=1;j<=len;++j)
			if(i!=j)y[i]=y[i]*(x[i]-x[j]>0?inv[x[i]-x[j]]:-inv[x[j]-x[i]])%MOd;
		for(int j=len-1;j>=0;--j)
			sum[j]=(sum[j]+b[j]*y[i])%MOd;
	}
	for(int j=0;j<=len-1;++j)
		vec.push_back((sum[j]+MOd)%MOd);
	return vec;
}
#undef int
```
