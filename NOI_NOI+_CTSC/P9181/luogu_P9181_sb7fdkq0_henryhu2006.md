需要明确，题目中的高度指一条直角边的长度。

如果 $\dfrac{1}{\sqrt2}\sum r_i\le S$，那么选择高度为 $\dfrac{1}{\sqrt2}r_i$ 显然优，它是等腰直角三角形。

否则我们需要消减某些直角三角形的高度。

显然会选择较短的一条边作为高，设为 $x_i$。如果 $\sum x_i\ge S$，那么需要减少某个 $x_i$ 并使得损失最小。对于第 $i$ 个三角形面积的**两倍**，显然为：

$$
f_i(x)=x\sqrt{r_i^2-x^2}
$$

即可认为其在当前 $x_i$ 的导函数最小。

但是显然在 $\dfrac{1}{\sqrt 2} r_i$ 处导函数为 $0$，因为此处为极小值点。于是上面贪心的本质是导函数单调上升（随着 $x$ 递减）。

> 于是，对于任意一个 $S$，所有 $f_i'(x_i)$ 都是同一个值。

先求 $f_i(x)$ 的导函数：

$$
f_i'(x)=x'\sqrt{r_i^2-x^2}+x\sqrt{r_i^2-x^2}'
$$

$$
=\dfrac{r_i^2-2x^2}{\sqrt{r_i^2-x^2}}
$$

并且导函数在 $=0$ 之前都是单调递减的（随着 $x$ 递增）。而且当 $x\to 0$ 时，$f_i(x)\to r_i$。

于是我们二分导函数大小为 $k$，解得每个 $x_i$，然后判断 $\sum x_i$ 是否合法。

这个方程解起来比较复杂，直接给出结果（注意是 $x_i^2$）：

$$
x_i^2=\dfrac{-k^2+4r_i^2-k\sqrt{k^2+8r_i^2}}{8}
$$

可能会出现小于 $0$ 的情况，此时直接认为这个三角形被完全抛弃，将贡献特判为 $0$。

于是就做完了，时间复杂度 $\mathcal O(n \log v)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const double eps=1e-10;
int n,r[100005]; ll s;
double check(double c){
	double sum=0;
	for(int i=1;i<=n;++i){
		double x=(-c*c+4ll*r[i]*r[i]-c*sqrt(c*c+8ll*r[i]*r[i]))/8;
		if(x<0) continue; x=sqrt(x);
		sum+=x;
	}
	return sum;
}
double cal(double c){
	double sum=0;
	for(int i=1;i<=n;++i){
		double x=(-c*c+4ll*r[i]*r[i]-c*sqrt(c*c+8ll*r[i]*r[i]))/8;
		if(x<0) continue; x=sqrt(x);
		sum+=x*sqrt(1ll*r[i]*r[i]-x*x);
	}
	return sum;
}
int main(){
	cin>>n>>s;
	for(int i=1;i<=n;++i) scanf("%d",::r+i);
	double l=0,r=1e5;
	while(r-l>eps){
		double mid=(l+r)/2;
		if(check(mid)<=s) r=mid;
		else l=mid;
	}
	printf("%.9lf",cal(l)/2);
	return 0;
}
```

由于洛谷没有用 SPJ，所以上面代码过不了。需要用 `long double` 并将 $\epsilon$ 设为 $10^{-13}$ 才能过。
