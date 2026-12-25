此题比赛时完全没想到解法，比赛结束后问了一下ai才搞出来  
## [ **好题啊好题！**](https://www.luogu.com.cn/problem/P17841)

我们不妨设紧邻的三个点 $P_{i-1},P_i,P_{i-1}$ ,坐标分别为 $（x_{i-1},y_{i-1}),(x_i,y_i),(x_{i+1},y_{i+1})$ 。  
由三角形面积公式得三角形面积 $a_i=\frac{1}{2}((x_i-x_{i-1})(y_{i+1}-y_i)-(x_{i+1}-x_i)(y_{i}-y_{i-1}))$  
### **注意到： ${\color{white}欸嘿！}$** 
不妨设 $x_i=i$ ，若如此做，则有：  
$a_i=\frac{1}{2}(y_{i+1}+y_{i-1}-2y_i)$  
所以 $y_{i+1}=2a_i+2y_i-y_{i-1}$  
于是，不妨令 $y_0=0,y_1=0$ ，然后递推即可。

---
关于凹凸性的问题:  
显然 $y_{i+1}-y_i=y_i-y_{i-1}+2a_i$ ,因为 $a_i>0$ ，所以 $y_{i+1}-y_i$ 递增，不难得出同时 $y_i$ 也递增。  
我们实际有 $$y_i=y_{i-1}+2 \sum_{j = 1}^{i-1}a_j$$  
所以 $y_i$ 的增长速度是远大于 $x_i$ 的,这就保证了多边形相邻边的斜率严格递增，它们构成的折线必然下凸，从而使得图形必然为凸多边形（可以自行画图感受一下）。
##### **证毕**
```cpp
//别忘了开long long,
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e5+10;
long long n,a[maxn],x[maxn],y[maxn];
int main()
{
	scanf("%lld",&n);
	x[0]=0,y[0]=0,x[1]=1,y[1]=0;
	for(int i=1;i<=n;i++)
	{
		scanf("%lld",&a[i]);
		x[i+1]=i+1,y[i+1]=2*y[i]-y[i-1]+2*a[i];
	}
	for(int i=0;i<=n+1;i++)
	{
		printf("%lld %lld\n",x[i],y[i]);
	}
	return 0;
}
```
## **数学，很神奇吧！**
