首先，我们把正面当作 $0$，把反面当作 $1$。

那么，注意到每次变换就相当于左右的异或和了（$0\oplus0=0$，$1\oplus1=0$，$0\oplus1=1$，$1\oplus0=1$）。

那么，我们做出下表（`#` 表示空位）。

|操作|$A_1$|$A_2$|$A_3$|$A_4$|$A_5$|$A_6$|……|$A_{2n-1}$|$A_{2n}$|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|$T=0$|$a_1$|`#`|$a_2$|`#`|$a_3$|`#`|……|$a_n$|`#`|
|$T=1$|`#`|$a_1\oplus a_2$|`#`|$a_2\oplus a_3$|`#`|$a_3\oplus a_4$|……|`#`|$a_n\oplus a_1$|
|$T=2$|$a_n\oplus a_2$|`#`|$a_1\oplus a_3$|`#`|$a_2\oplus a_4$|`#`|……|$a_{n-1}\oplus a_1$|`#`|
|$T=3$|`#`|$a_n\oplus a_1\oplus a_2\oplus a_3$|`#`|$a_1\oplus a_2\oplus a_3\oplus a_4$|`#`|$a_2\oplus a_3\oplus a_4\oplus a_5$|……|`#`|$a_{n-1}\oplus a_n\oplus a_1\oplus a_2$|
|$T=4$|$a_{n-1}\oplus a_3$|`#`|$a_n\oplus a_4$|`#`|$a_1\oplus a_5$|`#`|……|$a_{n-2}\oplus a_2$|`#`|
|$T=5$|`#`|$a_{n-1}\oplus a_n\oplus a_3\oplus a_4$|`#`|$a_n\oplus a_1\oplus a_4\oplus a_5$|`#`|$a_1\oplus a_2\oplus a_5\oplus a_6$|……|`#`|$a_{n-2}\oplus a_n\oplus a_1\oplus a_2$|
|$T=6$|$a_{n-2}\oplus a_n\oplus a_2\oplus a_4$|`#`|$a_{n-1}\oplus a_1\oplus a_3\oplus a_5$|`#`|$a_n\oplus a_2\oplus a_4\oplus a_6$|`#`|……|$a_{n-3}\oplus a_{n-1}\oplus a_1\oplus a_3$|`#`|
|$T=7$|`#`|$a_{n-2}\oplus a_{n-1}\oplus a_n\oplus a_1\oplus a_2\oplus a_3\oplus a_4\oplus a_5$|`#`|$a_{n-1}\oplus a_n\oplus a_1\oplus a_2\oplus a_3\oplus a_4\oplus a_5\oplus a_6$|`#`|$a_n\oplus a_1\oplus a_2\oplus a_3\oplus a_4\oplus a_5\oplus a_6\oplus a_7$|……|`#`|$a_{n-3}\oplus a_{n-2}\oplus a_{n-1}\oplus a_n\oplus a_1\oplus a_2\oplus a_3\oplus a_4$|
|$T=8$|$a_{n-3}\oplus a_5$|`#`|$a_{n-2}\oplus a_6$|`#`|$a_n\oplus a_7$|`#`|……|$a_{n-4}\oplus a_4$|`#`|

我们可以发现，当 $T=2^k$ 且 $k>0$ 时，$a_i=a_{i-2^{k-1}}\oplus a_{i+2^{k-1}}$。

注意这里的加法与减法后的结果要对 $n$ 取模（公式为了简洁就没有写）。

我们再想一想，假设我们现在有 $x$ 次操作后的数列，他是不是就相当于 $x_1$ 次操作后的数列再操作 $x_2$ 次后的数列呢（$x_1+x_2=x$）？

答案是显然的：是的 ~~（废话）~~。

仔细想想，我们是不是可以对每个 $T$ 进行二进制拆分？

比如 $T=6$ 时，是不是可以拆分成 $2^1+2^2$，然后用上述式子解。

当然，当 $T$ 为奇数时，多出了一个 $2^0$，但可以特别求解。

总体复杂度：$\Theta(n\log T)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,T;
int a[200010],b[200010];//注意到更新时a数组会互相影响，所以开一个副本
int sub(int a,int b){//a-b
	int w=((a-b)%n+n)%n;
	if(w==0)return n;
	return w;
}
int add(int a,int b){//a+b
	int w=(a+b)%n;
	if(w==0)return n;
	return w;
}
signed main(){
	scanf("%lld%lld",&n,&T);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		a[i]--;//输入时不是01序列，所以减1 
	}
	for(int i=1;i<=n;i++)b[i]=a[i];//b是a的副本
	for(int i=1;i<=60;i++){
		if(T&(1ll<<i)){
			for(int j=1;j<=n;j++)a[j]=b[sub(j,1ll<<i-1)]^b[add(j,1ll<<i-1)];
			for(int j=1;j<=n;j++)b[j]=a[j];
		}
	}
	//由于我们前面减1，所以最后再加1 
	if(T&1){//2^0
		for(int i=1;i<=n;i++)printf("0 %d ",(a[i]^a[add(i,1)])+1);//参考表格中T=1时 
		return 0;
	}
	for(int i=1;i<=n;i++)printf("%d 0 ",a[i]+1);//参考表格中T=0时 
	return 0;
}

```
