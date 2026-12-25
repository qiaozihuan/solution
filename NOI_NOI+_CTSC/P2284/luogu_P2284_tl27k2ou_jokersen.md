题目相当于询问同余方程组是否有解。

做法很简单，枚举任意两个同余方程作为方程组看是否有解，如果都有解则方程组有解，反之无解。

```cpp
#include<bits/stdc++.h>
#define N 55
using namespace std;
int n,a[N],b[N];
int main(){
	int T;scanf("%d",&T);
	while(T--){
		scanf("%d",&n);
		bool flag=false;
		for(int i=1;i<=n;i++){
			scanf("%d%d",a+i,b+i);
			for(int j=1;j<i;j++)
				flag|=(b[i]-b[j])%__gcd(a[i],a[j]);
		}puts(flag?"impossible":"possible");
	}
	return 0;
}
```

但别的题解好像都没有证明，这里写个证明。

基本结论：

$$
\left\{\begin{matrix} 
x\equiv a\pmod p\\
x\equiv b\pmod q
\end{matrix}\right. 
$$

有解当且仅当

$$a\equiv b\pmod{\gcd(p,q)}$$

:::info[证明]
$$
x\equiv a\pmod p\Leftrightarrow x=a+np,n\in \mathbb Z\\
x\equiv b\pmod q\Leftrightarrow x=b+mq,m\in \mathbb Z\\
\therefore 
\left\{\begin{matrix} 
x\equiv a\pmod p\\
x\equiv b\pmod q
\end{matrix}\right. 
\Leftrightarrow
a+np=b+mq
\Leftrightarrow
mq-np=a-b
$$

根据裴蜀定理可得其成立的充要条件是

$$\gcd(p,q)\mid a-b\Leftrightarrow a\equiv b\pmod{\gcd(p,q)}$$
:::

原命题为：同余方程组有解的充要条件是所有方程组内任意两个方程组成的方程组都有解。

必要性显然，下证充分性：

对 $n$ 使用归纳法，$n=2$ 时显然成立。

对于 $n>2$，设方程组为：

$$
\left\{\begin{matrix}
x\equiv a_1\pmod{p_1}\\
x\equiv a_2\pmod{p_2}\\
\dots\\
x\equiv a_n\pmod{p_n}\\
\end{matrix}\right. 
$$

假设原命题对前 $n-1$ 个方程成立，设前 $n-1$ 个方程的解为 $x_0$，$L=\operatorname{lcm}(p_1,p_2,\dots,p_{n-1})$。

原方程组有解等价于 $
\left\{\begin{matrix}
x\equiv x_0\pmod{L}\\
x\equiv a_n\pmod{p_n}
\end{matrix}\right. 
$ 有解。

由上文提到的基本结论可知该方程组有解等价于 $x_0\equiv a_n\pmod{\gcd(L,p_n)}$。

注意到

$$\gcd(L,p_n)=\operatorname{lcm}(\gcd(p_1,p_n),\gcd(p_2,p_n),\dots,\gcd(p_{n-1},p_n))$$

而由条件方程两两有解可得：

$$\forall i,x_0\equiv a_i\equiv a_n\pmod{\gcd(p_i,p_n)}$$

从而 $x_0\equiv a_n\pmod{\gcd(L,p_n)}$，证毕。
