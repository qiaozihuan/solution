## 分析

前置知识：行列式，这里默认读者会计算行列式，不会的可以左转 [Acoipp 的线性代数总结](https://www.luogu.com.cn/blog/674469/shuo-xue-xue-xi-bi-ji-1note-10-post)。

接下来步入正题。

设 $k$ 维空间中存在 $k$ 个点，则这 $k$ 个点和原点构成的凸包面积 $\times k!$ 就是：

$$
A=\begin{vmatrix}
x_{1,1} & x_{2,1} & \cdots & x_{k,1} \\
x_{1,2} & x_{2,2} & \cdots & x_{k,2} \\
\vdots & \vdots & \ddots & \vdots \\
x_{1,k} & x_{2,k} & \cdots & x_{k,k}
\end{vmatrix}
$$

行列式的值为 $\det(A)$，答案就是 $|\det(A)|$ 这是一个结论，二维的情况显然可以证明，三维及以上就需要想象力了。

如果是给定的 $k+1$ 个点构成的凸包，我们就需要任意指定一个点为原点建系即可。

为了方便起见，以下介绍的凸包体积均乘上了 $k!$。


与上面的描述不同的是，此题给的是 $k+2$ 个点，相当于有一个点是多余的，这个时候我们充分发扬人类智慧，任选 $k+1$ 个点计算凸包体积，这样的话我们可以得到 $k+2$ 个答案，那么最后这 $k+2$ 个点的凸包体积就是这 $k+2$ 个答案的和除以 $2$。

以样例为例，这 $k+2$ 个答案都是一个三角形的面积，都为 $\dfrac12$，加起来就是 $2$，除以 $2$ 之后是 $1$，但是还要乘上 $2!$，答案就是 $2$ 了。

## 细节

因为我们要知道行列式的绝对值，所以只能用 `double` 或者 `long double` 进行运算。

笔者使用的是 `long double`，每次算行列式进行高斯消元的时候，因为高斯消元有一个性质，就是把绝对值最大的项交换过来误差会更小，所以我们用 `fabs` 函数比较绝对值大小就可以了。

最后我们还需要进行随机扰动，即加上一个比较小的值，或者你也可以四舍五入用 `round` 函数才能避免精度问题。

有的时候 `long double` 比 `double` 慢得多，所以建议尽可能使用 `double` 而不是 `long double`。

时间复杂度是 $O(Tn^4)$，小常，可过。

## 代码

`long double` 代码如下：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define double long double
#define mod 1000000007
#define N 55
using namespace std;
ll T,n,p[N][N],i,j,k,tot,has,ans;
double a[N][N];
inline double solve(ll n){
	ll i,j,k;
	double res,ans=1;
	for(i=1;i<=n;i++){
		ll pos = i;
		for(j=i+1;j<=n;j++) if(fabs(a[j][i])>fabs(a[pos][i])) pos=j;
		for(j=1;j<=n;j++) swap(a[i][j],a[pos][j]);
		if(fabs(a[i][i])<1e-7) return 0;
		for(j=i+1;j<=n;j++){
			res = a[j][i]/a[i][i];
			for(k=1;k<=n;k++) a[j][k]-=a[i][k]*res;
		}
	}
	for(i=1;i<=n;i++) ans=ans*a[i][i];
	return fabs(ans);
}
int main(){
	ios::sync_with_stdio(false);
	cin>>T;
	while(T--){
		ans=0;
		cin>>n;
		for(i=1;i<=n+1;i++) for(j=1;j<=n-1;j++) cin>>p[i][j];
		for(i=1;i<=n+1;i++){
			has = -1,tot = 0;
			if(i==1) has=2;
			else has=1;
			for(j=1;j<=n+1;j++){
				if(j==i||j==has) continue;
				tot++;
				for(k=1;k<=n-1;k++) a[k][tot]=p[j][k]-p[has][k];
			}
			ans = (ans+solve(n-1)+1e-7);
		}
		cout<<ans%mod*(1+mod)/2%mod<<endl;
	}
	return 0;
}
```

`double` 代码如下：

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define inv 500000004
#define N 40
using namespace std;
int T,n,p[N][N],i,j,k,tot,has;
long long ans;
double a[N][N];
inline char nc(){
	static char buf[1000000],*p=buf,*q=buf;
	return p==q&&(q=(p=buf)+fread(buf,1,1000000,stdin),p==q)?EOF:*p++;
}
inline int read(){
	int res = 0;
	char c = nc();
	while(c<'0'||c>'9')c=getchar();
	while(c<='9'&&c>='0')res=res*10+c-'0',c=nc();
	return res;
}
inline double solve(int n){
	int i,j,k,pos;
	double res,ans=1;
	for(i=1;i<=n;i++){
		pos = i;
		for(j=i+1;j<=n;j++) if(fabs(a[j][i])>fabs(a[pos][i])) pos=j;
		swap(a[i],a[pos]);
		for(j=i+1;j<=n;j++){
			res = a[j][i]/a[i][i];
			for(k=i+1;k<=n;k++) a[j][k]-=a[i][k]*res;
		}
	}
	for(i=1;i<=n;i++) ans=ans*a[i][i];
	return ans;
}
int main(){
	T=read();
	while(T--){
		ans=0;
		n=read();
		for(i=1;i<=n+1;i++) for(j=1;j<=n-1;j++) p[i][j]=read();
		for(i=1;i<=n+1;i++){
			has = -1,tot = 0;
			if(i==1) has=2;
			else has=1;
			for(j=1;j<=n+1;j++){
				if(j==i||j==has) continue;
				tot++;
				for(k=1;k<=n-1;k++) a[k][tot]=p[j][k]-p[has][k];
			}
			ans += fabs(floor(solve(n-1)+1e-3));
		}
		cout<<ans%mod*inv%mod<<endl;
	}
	return 0;
}
```
