前面部分 @zhouhuanyi 的[题解](https://www.luogu.com.cn/article/vxb8tab8)已经说的很清楚了，我就来说下后面求生成树个数的另一种方法。

设 $F$ 满足 $[x^ny^m]F$ 为 $n$ 个左部点，$m$ 个右部点的生成树个数，还要拟定一个左部点作为根的 EGF，$G$ 同理，拟定的是右部点。

因为加子树是一个任意组合，相当于 $\exp$，所以我们就可以把对应的二元多项式直接写出来：

$$F=xe^G$$

$$G=ye^F$$

答案就是 $[\dfrac{x^ny^m}{n!m!}](F+G)$。接下来怎么做呢？有一个很无脑并且容易算的办法。

科普一下多元拉反：

多元拉格朗日反演给出了如下方程的一个形式幂级数解：

设总共有 $m$ 个变元 $x_1,x_2,\dots,x_m$ 以及 $m$ 个 $m$ 元形式幂级数 $f_1(\bold x),f_2(\bold x),\dots,f_m(\bold x)$。其中 $\bold x=(x_1,x_2,\dots,x_m),\bold f=(f_1,f_2,\dots,f_m)$。

我们不知道每个 $f_i$，但是知道它的“复合逆”$\bold g$，**注意函数个数和复合逆个数都和变元数一致**。

$\bold g$ 满足如下等式：

$$x_ig_i(\bold f)=f_i,\forall 1\leq i\leq m$$

我们采用 $\bold n$ 描述一个 $\bold x$ 的幂次，即 $\bold x^{\bold n}=(x_1,x_2,\dots,x_m)^{(n_1,n_2,\dots n_m)}$。同时我们记 $\bold 1=(1,1,\dots,1),\bold n!=n_1!n_2!\dots n_m!,[\bold n\geq \bold 1]\iff \forall 1\leq i\leq m,n_i\geq 1$。

设 $[A]B$ 表示 $B$ 中 $A$ 的系数，例如 $[\frac{x^5}{13}](x+1)^6=78$。

其实这里的 $\bold g$ 和真正的复合逆还不是特别一样，主要是比掉了一个 $x_i$，从下面的拉反公式上能看出好处。

### 引理

设 $\bold f,\bold g$ 满足条件 (1)。$\Phi$ 是任意函数，则：

$$[\frac{\bold x^{\bold n}}{\bold n!}]\Phi(\bold f(\bold x))=[\frac{\bold x^{\bold n}}{\bold n!}]\Phi(\bold x)\bold g^{\bold n}(\bold x)\det(\delta_{ij}-\frac{x_j}{g_i}\frac{\partial g_i(\bold x)}{\partial x_j})_{m\times m}$$

其中 $\bold g^{\bold n}=g_1^{n_1}g_2^{n_2}\dots g_m^{n_m}$。

证明参考[论文](https://uwaterloo.ca/math/sites/default/files/uploads/documents/gkulkjcta1997.pdf)。

我们容易发现 $F,G$ 的一组复合逆可以是 $e^y$ 和 $e^x$。

由此知答案差不多就是 $[x^ny^m](x+y)e^{ny+mx}(1-xy)$，枚举 $x,y$ 分别几个，在中间的 $exp$ 部分算出来，就好了！

代码（注意 $n,m$ 别打反）：

```cpp
#include<bits/stdc++.h>
#define mod 998244353
using namespace std;
int di[305],id[305];
int powdv(int x,int y=mod-2){
	int ans=1;
	while(y){
		if(y&1)ans=1ll*ans*x%mod;
		y>>=1,x=1ll*x*x%mod;
	}
	return ans;
}
int f(int m,int n,int a,int b){
	if(a<0||b<0)return 0;
	return 1ll*powdv(n,a)*powdv(m,b)%mod*id[a]%mod*id[b]%mod;
}
int main(){
	int N,M;
	scanf("%d%d",&N,&M);
	int n=max(N,M);
	di[0]=1;
	for(int i=1;i<=n;++i)di[i]=1ll*i*di[i-1]%mod;
	id[n]=powdv(di[n]);
	for(int i=n-1;i>=0;--i)id[i]=1ll*id[i+1]*(i+1)%mod;
	for(int i=1;i<=N;++i){
		for(int j=1;j<=M;++j){
			int a=(0ll+f(i,j,i-1,j)+f(i,j,i,j-1)-f(i,j,i-2,j-1)-f(i,j,i-1,j-2)+3ll*mod)%mod;
			int an=1ll*di[i]*di[j]%mod*a%mod;
			printf("%d ",an);
		}
		printf("\n");
	}
	return 0;
}
```
