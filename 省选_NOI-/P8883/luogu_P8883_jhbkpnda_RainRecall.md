题目要求的是带平方因子的数的个数，因为允许有误差，所以可以算算概率。

直接算不好算，正难则反，考虑没有平方因子的数的个数，也就是有质数平方因子的数的个数。假设当前质数为 $p$，则每一个数不含 $p^2$ 的概率为 $1-\frac{1}{p^2}$，总的答案就是 $\prod_p(1-\frac{1}{p^2})$。

这里比较难办，不过在某度的加持下，搜到了[欧拉乘积公式](https://baike.baidu.com/item/%E6%AC%A7%E6%8B%89%E4%B9%98%E7%A7%AF%E5%85%AC%E5%BC%8F/8415243)。我们发现正好符合，于是就有：

$$\prod_p(1-\frac{1}{p^2})=\frac{1}{\sum_nn^{-2}}$$


观察分母，发现它是正整数平方倒数和，证明过程我不会，但是[这里有](https://zhuanlan.zhihu.com/p/67450658)，总之结果即为 $\frac{6}{\pi^2}$。从而，刚开始要算的那个概率也就是 $1-\frac{6}{\pi^2}$，答案也就是 $n(1-\frac{6}{\pi^2})$。

### AC code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int T,n;
long double pi=3.14159265358979323846,qwq=1-6/pi/pi;
signed main(){
	cin>>T;
	while(T--){
		cin>>n;
		cout<<(int)(n*qwq)<<'\n';
	}
	return 0;
}

```
