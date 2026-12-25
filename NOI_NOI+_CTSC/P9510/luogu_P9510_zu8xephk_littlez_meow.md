虽然说数形结合是很好了，但我还是更喜欢纯代数推导些。

【引理】求证：$f(n)=\operatorname{fib}(n)\operatorname{fib}(n+1)$

证明：当 $n=1$ 时，$f(n)=f(1)=1=\operatorname{fib}(1)\operatorname{fib}(2)$，显然成立。

假设当 $n=t$ 时该式成立，下证当 $n=t+1$ 时该式也成立。

$$f(t+1)=f(t)+\operatorname{fib}^2(t+1)$$

$$=\operatorname{fib}(t)\operatorname{fib}(t+1)+\operatorname{fib}^2(t+1)$$

$$=\operatorname{fib}(t+1)(\operatorname{fib}(t+1)+\operatorname{fib}(t))$$

$$=\operatorname{fib}(t+1)\operatorname{fib}(t+2)$$

故对于 $n\ge 1$，均有 $f(n)=\operatorname{fib}(n)\operatorname{fib}(n+1)$。

$\Box$

下面开始推式子，原式为：

$$\sum\limits_{i=1}^n\operatorname{fib}(i)\cdot(f(i-2)+\operatorname{fib}^2(i)+\operatorname{fib}(i))$$

展开 $f(i-2)$，得：

$$\sum\limits_{i=1}^n\operatorname{fib}(i)\cdot(\operatorname{fib}(i-2)\operatorname{fib}(i-1)+\operatorname{fib}^2(i)+\operatorname{fib}(i))$$

去括号并拆开求和号，得：

$$\sum\limits_{i=1}^n(\operatorname{fib}(i-2)\operatorname{fib}(i-1)\operatorname{fib}(i)+\operatorname{fib}^3(i))+\sum\limits_{i=1}^n\operatorname{fib}^2(i)$$

将左边求和号中的 $\operatorname{fib}(i-2)$ 替换为 $\operatorname{fib}(i)-\operatorname{fib}(i-1)$，右边求和号用 $f(n)$ 替换，得：

$$\sum\limits_{i=1}^n((\operatorname{fib}(i)-\operatorname{fib}(i-1))\operatorname{fib}(i-1)\operatorname{fib}(i)+\operatorname{fib}^3(i))+f(n)$$

去括号，整理：

$$\sum\limits_{i=1}^n(\operatorname{fib}^2(i)\operatorname{fib}(i-1)+\operatorname{fib}^3(i)-\operatorname{fib}^2(i-1)\operatorname{fib}(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$$

提出 $\operatorname{fib}^2(i)$：

$$\sum\limits_{i=1}^n(\operatorname{fib}^2(i)(\operatorname{fib}(i-1)+\operatorname{fib}(i))-\operatorname{fib}^2(i-1)\operatorname{fib}(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$$

$\operatorname{fib}(i-1)+\operatorname{fib}(i)$ 正好可以加成 $\operatorname{fib}(i+1)$：

$$\sum\limits_{i=1}^n(\operatorname{fib}^2(i)\operatorname{fib}(i+1)-\operatorname{fib}^2(i-1)\operatorname{fib}(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$$

求和号里面就可以裂项相消了：

$$\operatorname{fib}^2(n)\operatorname{fib}(n+1)-\operatorname{fib}^2(0)\operatorname{fib}(1)+\operatorname{fib}(n)\operatorname{fib}(n+1)$$

递推式可以倒推出 $\operatorname{fib}(0)=0$，因此答案就是：

$$\operatorname{fib}^2(n)\operatorname{fib}(n+1)+\operatorname{fib}(n)\operatorname{fib}(n+1)$$

矩阵加速递推就可以了，时间复杂度 $O(T\log n)$

注意到矩阵每次可以同时求出 $\operatorname{fib}(n),\operatorname{fib}(n+1)$，只需递推一次。

矩阵乘法不要一步一取模，否则你的常数会让你 [TLE 三个点](luogu.com.cn/record/119865361)。

自此，本题完成。

## 附上代码

```cpp
#include<bits/stdc++.h>
#define ll long long
#define f(i,a,b) for(register int i(a);i<=b;++i)
#define r(i,a,b) for(register int i(a);i>=b;--i)
using namespace std;
ll n;
int p,t;
struct vec{
	ll range[3];
	void init(){
		f(i,1,2) range[i]=0;
		return;
	}
};
struct matrix{
	ll range[3][3];
	void init(){
		f(i,1,2) f(j,1,2) range[i][j]=0;
		return;
	}
	matrix operator*(const matrix a)const{
		matrix res;
		res.init();
		f(i,1,2) f(j,1,2){
			f(k,1,2) res.range[i][j]+=range[i][k]*a.range[k][j];
			res.range[i][j]%=p;
		}
		return res;
	}
	vec operator*(const vec a)const{
		vec res;
		res.init();
		f(i,1,2) f(j,1,2) res.range[i]=(res.range[i]+range[i][j]*a.range[j])%p;
		return res;
	}
};
const matrix E={{{0,0,0},{0,1,0},{0,0,1}}};
inline matrix qpow(matrix base,ll expo){
	matrix res=E;
	while(expo){
		if(expo&1) res=res*base;
		base=base*base;
		expo>>=1;
	}
	return res;
}
const matrix f={{{0,0,0},{0,1,1},{0,1,0}}};
const vec a={{0,1,1}};
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	for(cin>>t;t;--t){
		cin>>n>>p;
		vec ans=qpow(f,n-1)*a;
		cout<<ans.range[1]*ans.range[2]%p*(ans.range[2]+1)%p<<"\n";
	}
	return 0;
}
```
不喜勿喷 qwq~
