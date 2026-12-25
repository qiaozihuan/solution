直接做肯定不好做，考虑拆成整数和小数部分。

因为是期望，所以每次应该都是 $\dfrac{d}{2}$，然后每次整数是固定的，所以对小数 ```dp``` 直接算期望就好。 

设 $f_{i,j}$ 表示还剩 $i$ 次投掷，$j$ 次取票，且至少投掷过一次的期望。

首先，可以取票，由 $f_{i,j-1}+1$ 转移。

其次，可以投掷，由 $f_{i-1,j-1}+x$ 转移。

所以 $f_{i,j}=\max(f_{i,j-1}+1,f_{i-1,j-1}+x)$。

其中 $x\sim U(0,1)$，我们对 $x\in[0,1)$ 积分得到整体期望：

$$
f_{i,j}=\int_{0}^{1}\max\big(1+f_{i-1,j-1},\;x+f_{i-1,j}\big)\,\mathrm dx
$$

令 $a=f_{i-1,j}$，$b=f_{i-1,j-1}+1$。

分类讨论一下：

1. 若 $b \leq a$，那期望的贡献就是 $a+\dfrac{1}{2}$。
2. 若 $a+1 \leq b$，那有 $x+a\leq x+1 \leq b$，所以会取到 $b$。
3. 第三种情况就是 $a \leq b \leq a+1$，这种情况画个图，发现期望就是面积，所以是 $\dfrac{(1-(b-a))^2}{2}+b$。

因为这只是考虑到了小数部分，但是整数部分每次都是固定的，对于输入的 $n$ 和 $d$，他的贡献为 $\dfrac{d-1}{2} \times n$。

代码很简单。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
const int N=2010;
int T,n,k,d;
double f[N][N];
void init(){
	for(int i=1;i<=2000;i++){
		for(int j=1;j<=2000;j++){
			double a=f[i-1][j],b=f[i-1][j-1]+1,x=b-a;
			if(b<=a) f[i][j]=a+0.5;
			else if(b>=a+1) f[i][j]=b;
			else f[i][j]=(1.0-x)*(1.0-x)/2.0+b;
		}
	}
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	init();
	cin>>T;
	while(T--){
		cin>>n>>k>>d;
		cout<<fixed<<setprecision(8)<<1.0*f[n][k]+1.0*n*(d-1)/2.0<<"\n";
	}
	return 0;
}
```
