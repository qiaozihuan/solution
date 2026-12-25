矩阵加速求 $fib$

首先这道题让我们求 $g(x)$：

$$f(x)=\sum_{i=1}^{x}fib_i^2$$

$$g(x)=\sum_{i=1}^{x}fib_i\times(fib_i^2+fib_i+f(i-2))$$

显然，这样直接套着 $\sum$ 去求很复杂，算法效率也很低。

因此我们考虑推柿子。

$$f(x)=\sum_{i=1}^{x}fib_i^2$$

$$=fib_1^2+fib_2^2+……+fib_x^2$$

$$=fib_1\times fib_2+fib_2^2+fib_3^2+……+fib_x^2$$

$$=fib_2(fib_1+fib_2)+fib_3^2+……+fib_x^2$$

$$=fib_2\times fib_3+fib_3^2+……+fib_x^2$$

$$=fib_3(fib_2+fib_3)+fib_4^2+……+fib_x^2$$

$$=fib_4(fib_3+fib_4)+fib_5^2+……+fib_x^2$$

$$…………$$

$$=fib_x\times fib_{x+1}$$

第一步我们完美地完成了。

$$g(x)=\sum_{i=1}^{x}fib_i\times(fib_i^2+fib_i+f(i-2))$$

$$=\sum_{i=1}^{x}fib_i\times(fib_i^2+fib_i+fib_{i-2}\times fib_{i-1})$$

$$=\sum_{i=1}^xfib_i^2+\sum_{i=1}^{x}fib_i\times(fib_i^2+fib_{i-2}\times fib_{i-1})$$

$$=f(x)+\sum_{i=1}^{x}fib_i^3+\sum_{i=1}^{x}fib_ifib_{i-1}fib_{i-2}$$

$$=f(x)+\sum_{i=1}^{x}fib_i^3+\sum_{i=1}^{x}fib_ifib_{i-1}fib_{i-2}$$

我们先观察 $\sum_{i=1}^{x}fib_i^3$ 部分：

$$\sum_{i=1}^{x}fib_i^3$$

$$=fib_x^3+\sum_{i=1}^{x-1}fib_i^3$$

$$=fib_x^2fib_{x+1}-fib_x^2fib_{x-1}+\sum_{i=1}^{x-1}fib_i^3$$

$$=fib_x^2fib_{x+1}-fib_x^2fib_{x-1}+fib_xfib_{x-1}^2-fib_{x-1}^2fib_{x-2}+……$$

$$=fib_x^2fib_{x+1}-\sum_{i=1}^xfib_i^2fib_{i-1}-fib_ifib_{i-1}^2$$

再观察 $\sum_{i=1}^xfib_i^2fib_{i-1}-fib_ifib_{i-1}^2$：


$$\sum_{i=1}^xfib_i^2fib_{i-1}-fib_ifib_{i-1}^2$$

$$=\sum_{i=1}^xfib_ifib_{i-1}(fib_i-fib_{i-1})$$

$$=\sum_{i=1}^xfib_ifib_{i-1}fib_{i-2}$$

带回得到：

$$\sum_{i=1}^{x}fib_i^3$$

$$=fib_x^2fib_{x+1}-\sum_{i=1}^xfib_ifib_{i-1}fib_{i-2}$$

再带回得：

$$g(x)=f(x)+\sum_{i=1}^{x}fib_i^3+\sum_{i=1}^{x}fib_ifib_{i-1}fib_{i-2}$$

$$=f(x)+fib_x^2fib_{x+1}$$

$$=fib_x^2fib_{x+1}+fib_xfib_{x+1}$$

跑一遍矩阵加速求出$fib_x,fib_{x+1}$ 即可。

```cpp
#include<cstdio>
#include<algorithm>
#include<cstring>
#define int long long
using namespace std;
int T,n,p;
struct matrix{
	int m[2][2];
	matrix(){memset(m,0,sizeof(m));}
	void set(){
		memset(m,0,sizeof(m));
		m[0][0]=m[1][0]=m[0][1]=1;
	}
	void csh(){m[0][0]=m[1][1]=1;}
	matrix operator*(const matrix &a)const{
		matrix res;
		for(int i=0;i<2;i++){
			for(int j=0;j<2;j++){
				for(int k=0;k<2;k++){
					res.m[i][j]+=m[i][k]*a.m[k][j];
				}res.m[i][j]%=p;
			}
		}
		return res;
	}
	matrix operator^(int b){
		matrix res,a=*this;
		res.csh();
		while(b){
			if(b&1)res=res*a;
			a=a*a;
			b>>=1;
		}
		return res;
	}
}a,b;
signed main(){
	scanf("%lld",&T);
	while(T--){
		scanf("%lld%lld",&n,&p);
		a.set();
		a=a^n;
		int y=a.m[0][0],x=a.m[0][1];
		printf("%lld\n",((x*x%p)*y%p+x*y%p)%p); 
	}
	return 0;
}
```
