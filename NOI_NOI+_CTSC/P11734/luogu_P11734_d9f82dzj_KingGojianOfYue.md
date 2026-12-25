四维偏序卡不动了，做点新学的哈基幂。

首先你得知道一个东西：若 $[x^S]F(x)$ 为点集 $S$ 的子图个数，$[x^S]G(x)$ 为 $S$ 的连通子图个数，则 $\exp{G}=F$。

设所有点的集合为 $U$，则答案为 $[x^U]\sum_{i=0}^{+\infty}\frac{G^i}{i!}\cdot i!=[x^U]\frac{1}{1-G}$，求逆或半在线卷积都是可以的。

这个题根本不卡常，除非你懒得分开写 FWT 并且不使用取模优化。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace SPS{.../*此处省略集合幂级数板子*/}
using sps=SPS::Sps<int>;
int n,m;
int main()
{
	cin>>n>>m;
	sps a(1<<n);
	for(int i=0,x,y;i<m;++i)cin>>x>>y,++a[(1<<(x-1))|(1<<(y-1))];
	SPS::FWT(a.A);
for(auto&it:a)it=SPS::quick_pow(2ull,it);
	a=a.Ln();
	--a[0];
	a=(sps(1<<n)-a);
	a=a.Inv();
	cout<<a[(1<<n)-1];
	return 0;
}
```
