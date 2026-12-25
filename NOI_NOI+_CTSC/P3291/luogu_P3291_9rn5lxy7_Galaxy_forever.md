### 题目大意

给定一个数 $n$，和 $n$ 个数 $x_i,y_i$，求：

$$
\min_{a,b} \max_{i=1}^n (x_i+y_i+\frac{ay_i}{b}+\frac{bx_i}{a})
$$

### 具体做法

看到最大值最小，不难想到 **二分答案**。

我们二分出一个 $mid$，若对于所有 $i(1 \le i \le n)$，都有 $x_i+y_i+\frac{ay_i}{b}+\frac{bx_i}{a} \le mid$，则 $mid$ 合法，寻找更小的 $mid$；否则 $mid$ 不合法，寻找更大的 $mid$。这不难想到。

令 $w=\frac{b}{a}$，接下来对 $x_i+y_i+\frac{ay_i}{b}+\frac{bx_i}{a} \le mid$ 进行变形：

$$
\begin{aligned}
x_i+y_i+\frac{ay_i}{b}+\frac{bx_i}{a} &\le mid\\
x_i+y_i+\frac{y_i}{w}+{x_i}w &\le mid\\
x_i+y_i+\frac{y_i}{w}+{x_i}w-mid &\le 0\\
x_iw^2+w(x_i+y_i-mid)+y_i &\le 0
\end{aligned}
$$

由题可得，$x_i>0$，函数图像开口向上，大致如下图所示（下图为 $y=x^2-5x$ 的函数图像）：

![](https://cdn.luogu.com.cn/upload/image_hosting/wmvr998j.png?x-oss-process=image/resize,m_lfit,h_300,w_500)

设 $A(x_1,0),B(x_2,0)$，则 $w$ 的取值范围为 $x_1 \le w \le x_2$。

$x_1,x_2$ 的意义即关于 $w$ 的一元二次方程 $x_iw^2+w(x_i+y_i-mid)+y_i=0$ 的实数根，可以用通解公式 $x_1=\frac{-b-\sqrt{b^2-4ac}}{2a},x_2=\frac{-b+\sqrt{b^2-4ac}}{2a}$ 得到。

:::info[关于通解公式的证明]
对于一元二次方程 $ax^2+bx+c=0$，我们逐步求解：

$$
\begin{aligned}
ax^2+bx+c&=0\\
x^2+\frac{b}{a}x+\frac{c}{a}&=0\\
x^2+2 \frac{b}{2a}+(\frac{b}{2a})^2-\frac{b^2}{4a^2}+\frac{c}{a}&=0\\
(x+\frac{b}{2a})^2&=\frac{b^2-4ac}{4a^2}\\
x+\frac{b}{2a}&=\pm \frac{\sqrt{b^2-4ac}}{2a}\\
x&=\frac{-b \pm \sqrt{b^2-4ac}}{2a}
\end{aligned}
$$

于是，我们有 $x_1=\frac{-b-\sqrt{b^2-4ac}}{2a},x_2=\frac{-b+\sqrt{b^2-4ac}}{2a}$。 
:::

在于是，对于每个 $i$，$w$ 都有一个解集 $[x_{i,1},x_{i,2}]$，将这 $n$ 个解集合并，若交集为空，则 $mid$ 不可行，具体地，若满足：

$$
\bigcap_{i=1}^n \{x|x_1 \le x \le x_2,x \in \mathbb{R}\} \neq \varnothing
$$

则 $mid$ 可行。

特别地，若解一元二次方程过程中出现 $\varDelta=b^2-4ac \le 0$，则直接判不可行。

注意：

- 本题对精度要求比较高，所以二分 $6$ 位小数以避免精度误差;
- 快读快写。

总时间复杂度 $\mathcal{O}(n \log W)$，可以通过。

:::success[AC code]
```cpp
#include "bits/stdc++.h"
using namespace std;
int n;
double atk[1000001],dfn[1000001];
bool check(double mid){
	double l=-1e9,r=1e9;
	for(int i=1;i<=n;i++){
		double a=atk[i],b=atk[i]+dfn[i]-mid,c=dfn[i];
		if(b*b-4*a*c<0) return false;
		double x1=(-b-sqrt(b*b-4*a*c))/2/a,x2=(-b+sqrt(b*b-4*a*c))/2/a;
		if(x1>l) l=x1;
		if(x2<r) r=x2;
		if(l>r) return false;
	}
	return true;
}
int main(void){
	scanf("%d",&n);
	for(int i=1,x,y;i<=n;i++)
		scanf("%d%d",&x,&y),atk[i]=x,dfn[i]=y;
	double l=0,r=1e9;
	while(l<r-1e-6){
		double mid=(l+r)/2;
		if(check(mid)) r=mid;
		else l=mid;
	}printf("%.4lf",l);
}
```
