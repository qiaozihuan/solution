# $\tt 0x00$ 序

蒟蒻的第 $\bf\color{red}26$ 篇题解。

# $\tt 0x01$ 明

已知有 $n$ 本书，每本书的长度 $M$，计算 $L$，表示水平延伸最远的整数距离。

# $\tt 0x02$ 解

要想让这些书延伸的尽量远，则需要让下面一本书的重心刚好在上面一本书的边缘。

题面上说：

>如果某本书以上的所有书的重心的竖直射影不在这本书上，或者正好落在在这本书的边界上，那么这堆书是不稳定的，会因为重力而垮下来。

所以我们还需要减去一个非常小的数（欧拉常数） $\gamma≈0.5772156649$。

具体如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/jj99kh63.png)

总长度为 $\frac{H(n)}{2}$，其中调和级数 $H(n)$ 的渐进表达式为 $\sum_{i=1}^n \frac{1}{k}=\ln(n)+\gamma$。

注意：
- 看数据范围，记得开 `long long`。
- 最终需减去一个不影响精度的极小值。
# $\tt 0x03$ 文

```cpp
#include <bits/stdc++.h>
using namespace std;
long long n,m,ans;
double f=0,eps=1e-6;
int main(){
	cin>>n>>m;
	if (n >= 1e7)
		f=(log(n)+0.5772156649)/2;
	else for(int i=2;i<=n*2;i+=2)f+=1.0/i;
	ans=m*f-eps;
	cout<<ans;
}
```
