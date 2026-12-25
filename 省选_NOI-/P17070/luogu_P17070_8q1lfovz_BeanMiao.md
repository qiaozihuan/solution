## 数学题

赛时这道题卡了两个小时，不愧是 ICPC 的数学题。

### 题目描述

若一个三角形的三条边长分别为三个连续整数 $t-1$、$t$、$t+1$，且其面积为整数，则称该三角形为一个**海伦三角形**。现在，对于给定的 $n$，你需要找出满足 $t \ge n$ 的最小 $t$ 所对应的海伦三角形并输出 $t$。

### 思路

按照题意，我们首先根据**海伦公式**计算出题目要求的三角形的面积。设三角形的半周长为 $p$，面积为 $S$：

$$p=\frac{(t-1)+t+(t+1)}{2}=\frac{3t}{2}$$

$$\begin{aligned}

S^2 &= p[p-(t-1)](p-t)[p-(t+1)]\\

&= \frac{3t}{2} \cdot \left(\frac{3t}{2}-t+1\right) \cdot \left(\frac{3t}{2}-t \right) \cdot \left(\frac{3t}{2}-t-1 \right)\\

&= \frac{3t^2(t^2-4)}{16}

\end{aligned}$$

由于 $S$ 为整数，所以 $S^2$ 必须为整数，同时还要是完全平方数。

**所以此时题目被转化成这两个条件：**

- $3t^2(t^2-4)$ 是完全平方数。
- $t$ 满足 $16 \mid 3t^2(t^2-4)$。

**先来分析一下 $t$ 的奇偶性：**

若 $t$ 为奇数，设 $t=2k+1$（$k$ 为正整数）：

$$t^2=4k^2+4k+1=4k(k+1)+1 \equiv 1 \pmod{8}$$

因此 $t^2-4 \equiv 1-4=-3 \equiv 5 \pmod{8}$。

代入得 $3t^2(t^2-4) \equiv 3 \times 1 \times 5=15 \equiv 7 \pmod{8}$。

又因为完全平方数除以8的余数只能是 $0$，$1$，$4$（证明很简单，这里不详细展开，请读者自行思考），因此 $t$ 为奇数时不可能满足条件，所以 $t$ 必为偶数。

所以我们可以设 $t=2x$（$x$ 为正整数），则：

$$\begin{aligned}

S^2 &= \frac{3 \times 4x^2 \times (4x^2 - 4)}{16}\\

&= 3x^2(x^2 - 1)\\

&= 3x^2(x+1)(x-1)

\end{aligned}$$

因为 $x^2$ 和 $x^2-1$ 一定互质，$x^2$又是一个完全平方数，所以 $3(x^2-1)$ 必须为完全平方数。

**接下来分两种情况讨论：**

若 $3 \mid x^2$，则 $3 \mid x$，那么此时 $x^2$ 一定包含因子 $3^2$，但是此时 $x^2 \equiv 0 \pmod 3$，那么 $x^2-1 \equiv -1 \equiv 2 \pmod 3$，说明 $x^2-1$ 不包含因子 $3$。为了让整个式子为完全平方数，$x^2-1$ 本身必须也要是完全平方数，但是这两个数的差为 $1$，除了 $x=1$ 的特殊情况外都无解，所以此时不符合题意。

若 $3 \mid (x^2-1)$，那么 $x^2-1$ 必须包含因子 $3$。因为 $x^2-1$ 和 $x^2$ 互质，且 $x^2$ 已经是完全平方数，所以 $\frac{x^2-1}{3}$ 必须也是一个完全平方数。

因此我们设 $\frac{x^2-1}{3}=y^2$，即 $x^2-3y^2=1$（$y$ 为正整数）。

**所以此时问题又被转化成了求丢番图方程 $x^2-3y^2=1$ 的正整数解。**

设 $(x_n,y_n)$ 是该方程的第 $n$ 组正整数解，通过配方可得：

$$\begin{aligned}

x_n^2-3y_n^2&=4x_n^2+9y_n^2+12x_n y_n-3x_n^2-12y_n^2-12x_n y_n\\

&=(2x_n+3y_n)^2-3(x_n+2y_n)^2\\

&=1

\end{aligned}$$

因此，$(2x_n+3y_n,x_n+2y_n)$ 也为该方程的正整数解，所以若$(x_n,y_n)$是第$n$组解，则第$n+1$组解为：

$$\begin{cases}

x_{n+1}=2x_n+3y_n\\

y_{n+1}=x_n+2y_n

\end{cases}$$

**最后再还原回关于原来的 $t$ 的递推式：**

由刚才的式子可知：

$$3y_n=x_{n+1}-2x_n \implies y_n=\frac{x_{n+1}-2x_n}{3}$$

所以：

$$y_{n+1}=\frac{x_{n+2}-2x_{n+1}}{3}$$

再代入回去：

$$\begin{aligned}

y_{n+1}&=x_n+2 \times \frac{x_{n+1}-2x_n}{3}\\

&=\frac{3x_n+2x_{n+1}-4x_n}{3}\\

&=\frac{2x_{n+1}-x_n}{3}

\end{aligned}$$

联立得：

$$x_{n+2}-2x_{n+1}=2x_{n+1}-x_n \implies x_{n+2}=4x_{n+1}-x_n$$

由于 $t=2x$，所以将 $x_n=\frac{t_n}{2}$ 代入：

$$\frac{t_{n+2}}{2}=4 \times \frac{t_{n+1}}{2}-\frac{t_n}{2} \implies t_{n+2}=4t_{n+1}-t_n$$

易得初始项为$t_1=4,t_2=14$。

那么这题只需要通过递推式找到使 $t \ge n$ 的最小 $t$ 就行了，把 $t$ 预处理出来，简单二分即可。

需要注意的是数据范围，要用 ```__int128``` 才够，所以要加上快读快写。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int __int128//注意数据范围

const int N=100;//开到100项保证满足数据范围
int t,n,cnt=2,f[N];

int read(){//快读
	int f=1,x=0;
	char s=getchar();
	while(s<'0'||s>'9'){
		if(s=='-'){
			f=-1;
		}
		s=getchar();
	}
	while(s>='0'&&s<='9'){
		x=x*10+s-'0';
		s=getchar();
	}
	return x*f;
}

void write(int x){//快写
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+'0');
}

signed main() {
	f[0]=4;//起始项
	f[1]=14;
	while(cnt<N){
		f[cnt]=4LL*f[cnt-1]-f[cnt-2];//递推式
		if(f[cnt]>(int)1e31){//保险起见判了一下数据范围，结果在这里的类型转换吃了一发罚时QAQ
			break;
		}
		cnt++;
	}
	t=read();
	while(t--){
		n=read();
		int l=0,r=cnt-1,ans=r;//二分查找满足条件的t
		while(l<=r){
			int mid=l+((r-l)>>1);
			if(f[mid]>=n){
				ans=mid;
				r=mid-1;
			}
			else{
				l=mid+1;
			}
		}
		write(f[ans]);
		putchar('\n');//输出记得换行awa
	}
	return 0;
}
```
预处理时间复杂度 $O(1)$，单次查询复杂度为常数级别，所以总时间复杂度为 $O(T)$。

（写的有点多了，管理员大大辛苦啦）
