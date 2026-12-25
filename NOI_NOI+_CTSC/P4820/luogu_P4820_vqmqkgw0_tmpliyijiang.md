## 分析：
看到题目第一想法：运用我们的初中物理知识手算。

首先考虑质心的竖直射影刚好落在前一本书上的情况。

从最外面的书着手：

最外面的书质心正好在前一本书的边缘上！

最外面两本书质心正好在第三本书的边缘上！

最外面三本书质心正好在第四本书的边缘上！

……

设第 $i$ 本书伸出 $x$，则前 $i-1$ 本书的质心在 $x+m$:
$$i\times m=(x+\frac{1}{2}m)+(i-1)(x+m)$$
$$\therefore x=\frac{m}{2i}$$
$$\therefore \text{n本书最多可以伸出} \sum_{i = 1}^{n} \frac{m}{2i}$$ 
可以发现，这是……

调和级数 $ H_n = \sum_{i = 1}^{n} \frac{1}{i} $ 的 $\frac{m}{2}$ 倍？

OK，精度爆炸。

有什么办法吗？我们~~百度一下~~发现当 $n$ 很大时 $H_n$ 有一个近似表达式：
$$H_n = \sum_{i = 1}^{n} \frac{1}{i}=\ln(n)+\gamma$$ 
其中 $\gamma$ 为[欧拉-马斯克若尼常数](https://baike.baidu.com/item/%E6%AC%A7%E6%8B%89%E5%B8%B8%E6%95%B0/5371177)。
 
近似值为 $0.57721 56649 01532 86060 65120 90082 40243 10421 59335$。


直接算即可。

## 需要注意的地方

1.$n\le10^{18}$，要开 `long long`。

2.表达式仅为近似值，$n$ 较小时需要手算。

3.题目中说 **“如果某本书以上的所有书的重心的竖直射影不在这本书上，或者正好落在在这本书的边界上，那么这堆书是不稳定的，会因为重力而垮下来。”** 因此，结果还需减去 $10^{-6}$，即 $eps$。

## Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,m;
double f;//用来存double类型的结果
int main(){
	cin>>n>>m;
	if(n>1e7){//n较大时用近似公式	
		f=(log(n) + 0.5772156649)*(double)m / 2.0- (1e-6);
	}
	else{//n较小时直接算
		for(register int i=1;i<=n;i++)f+=1.0/(double)i;
		f=f*(double)m/2-(1e-6);
	}
	long long ans=(long long)f;
	cout<<ans<<'\n';
	return 0;
}
```
