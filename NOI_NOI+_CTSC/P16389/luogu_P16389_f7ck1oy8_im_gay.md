:::error[朴素解法（需卡常，期望得分 81 分）]

考虑这个 $x$ 的转移形式可以写成矩阵：

$$\begin{bmatrix}0&1&0&0&0 \\ 0&0&1&0&0 \\ 0&0&0&1&0 \\ 0&0&0&0&1 \\ 1&2&3&4&5\end{bmatrix}\begin{bmatrix}x_k \\ x_{k+1} \\ x_{k+2} \\ x_{k+3} \\ x_{k+4}\end{bmatrix}=\begin{bmatrix}x_{k+1} \\ x_{k+2} \\ x_{k+3} \\ x_{k+4} \\ x_{k+5}\end{bmatrix}$$

设转移矩阵是 $T$，以 $x_k$ 为列向量第一元素的矩阵是 $M_k$，有

$$T^VM_k=M_{k+V}$$

不难发现，从 $x_{a_i} \to x_{a_i+V}$ 本质上就是矩阵 $M_{a_i} \to M_{a_{i}+V}$，只要左乘上 $T^V$ 即可。如果是负数，我们只需要求出转移矩阵的逆并乘上 $\left(T^{-1}\right)^{|V|}$ 即可。

于是我们用线段树维护区间乘法，区间求和即可。时间复杂度 $\mathcal O\left(k^3 (n+q) \left(\log n+\log M\right)\right)$，其中 $k=5$。

附带贴出 $T^{-1}$ 的值：

$$\begin{bmatrix}-2&-3&-4&-5&1 \\ 1&0&0&0&0 \\ 0&1&0&0&0 \\ 0&0&1&0&0 \\ 0&0&0&1&0\end{bmatrix}$$

:::

我们考虑如何去掉矩阵，不难发现这是一个常系数齐次线性递推，因此我们可以找到特征根：

$$x^5-5x^4-4x^3-3x^2-2x-1=0$$

我们并不会解，所以写个程序找到模意义下的特征根。设输出的五个数为 $q_1,q_2,q_3,q_4,q_5$，我们用待定系数法确定他们前面的系数即可。

这道题模数给的很巧，五个根在模意义下都是实根。

:::success[找特征根、确定系数の程序]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

constexpr int M=1e8+543;
int q[6],a[7][7];

bool check(int x){
	static int p[6];p[0]=1;
	for(int i=1;i<=5;i++)p[i]=p[i-1]*x%M;
	int v=0;
	for(int i=0;i<5;i++)(v+=(i+1)*p[i]%M)%=M;
	return p[5]==v;
}

int qp(int a,int b){
	int ret=1;
	for(;b;b>>=1,(a*=a)%=M)
		if(b&1)(ret*=a)%=M;
	return ret;
}

signed main(){
	int cnt=0;
	for(int i=0;i<M;i++)
		if(check(i))q[++cnt]=i;
	assert(cnt==5);
	for(int i=1;i<=5;i++)
		for(int j=1;j<=5;j++)
			a[i][j]=qp(q[j],i-1);
	for(int i=1;i<=5;i++)a[i][6]=i-1;
	for(int i=1;i<=5;i++){
		int k=i;
		for(int j=i+1;j<=5;j++)if(a[j][i]>a[k][i])k=j;
		swap(a[i],a[k]);
		int inv=qp(a[i][i],M-2);
		for(int j=i;j<=6;j++)(a[i][j]*=inv)%=M;
		for(int j=1;j<=5;j++)if(i!=j){
			int v=a[j][i];
			for(int k=i;k<=6;k++)
				(a[j][k]+=M-v*a[i][k]%M)%=M;
		}
	}
	cout<<"x_n = ";
	for(int i=1;i<=5;i++){
		cout<<a[i][6]<<"*"<<q[i]<<"^n \n";
		if(i<5)cout<<"    + ";
	}
}
```
:::

输出结果略。这样我们有

$$x_n = \sum\limits_{i=1}^5 c_iq_i^n$$

的形式。维护五棵线段树即可，时间复杂度为 $\mathcal O(k(n+q)\log n+\sqrt M)$，其中 $k=5$ 可以通过。注意由于线段树存储的是指数，所以模数为 $M-1$。

> 为了避免计算快速幂导致复杂度上升，我们可以使用光速幂。具体地，预处理 $\sqrt M$ 以内的次幂，以及 $\sqrt M$ 的倍数次幂，这样总体就是 $\mathcal O(\sqrt M)-\mathcal O(1)$ 的了。
