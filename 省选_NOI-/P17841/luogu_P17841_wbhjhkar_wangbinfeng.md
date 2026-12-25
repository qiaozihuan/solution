[![](https://img.shields.io/badge/题目-P17841_Integral-green)
![](https://img.shields.io/badge/难度-提高+/省选−-blue)
![](https://img.shields.io/badge/考点-数学（叉积）-red)
![](https://img.shields.io/badge/题型-传统题-yellow)](https://www.luogu.com.cn/problem/P17841)
[![](https://img.shields.io/badge/作者-wangbinfeng(387009)-purple)](https://www.luogu.com.cn/user/387009)

---

注意到题目并没有要求保证以 $P_0,P_{n+1}$ 为顶点的三角形面积，因此不用考虑环对结果的影响。

设 $P_{i-1}(x_{i-1},y_{i-1}),\ P_i(x_i,y_i),\ P_{i+1}(x_{i+1},y_{i+1})$，则

$$
\begin{aligned}
\operatorname{S}_{\triangle P_{i-1}P_iP_{i+1}}
&=\frac12\left|\overrightarrow{P_{i-1}P_i}\times\overrightarrow{P_iP_{i+1}}\right| \\
&=\frac12\left|(x_i-x_{i-1},\,y_i-y_{i-1})\times(x_{i+1}-x_i,\,y_{i+1}-y_i)\right| \\
&=\frac12\left|(x_i-x_{i-1})(y_{i+1}-y_i)-(y_i-y_{i-1})(x_{i+1}-x_i)\right|.
\end{aligned}
$$

不妨令 $x_i=i$（$0\le i\le n+1$），则 $x_i-x_{i-1}=x_{i+1}-x_i=1$，于是

$$
S_{\triangle P_{i-1}P_iP_{i+1}}
=\frac12\left|(y_{i+1}-y_i)-(y_i-y_{i-1})\right|=a_i.
$$

构造 $d_i=y_i-y_{i-1}$，则

$$
\frac12|d_{i+1}-d_i|=a_i.
$$

由 $\frac12|d_{i+1}-d_i|=a_i$ 可得 $d_{i+1}-d_i=\pm 2a_i$。

两种符号都能保证 $d_i$ 严格单调（递增或递减），从而点列 $(i,y_i)$ 严格凸。

下面任取正号 $d_{i+1}=d_i+2a_i$ 构造即可（取负号同理）。

再由

$$
y_i=y_{i-1}+d_i
$$

依次求出各点。取初值 $y_0=y_1=0$，则 $d_1=y_1-y_0=0$。

代码如下：
```cpp
#include<bits/stdc++.h> 
using namespace std;
const int maxn=2e5+9;
long long n,a[maxn],h,d;
signed main(){
	ios::sync_with_stdio(false),cin.tie(nullptr);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	cout<<0<<' '<<0<<endl;
	for(int i=1;i<=n+1;i++){
		cout<<i<<' '<<h<<endl;
		d+=a[i]<<1,h+=d;
	}
}
```
声明：代码纯人工完成，题解文字版由纯人工完成后经 DeepSeek 优化，有人工删改。
