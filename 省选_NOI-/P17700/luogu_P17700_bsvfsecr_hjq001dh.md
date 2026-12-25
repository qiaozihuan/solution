# 题解：P17700 [ICPC 2019 Nanjing R] Chessboard
## 题目简述
求 $n\times m$ 大小的棋盘有多少种不同的令人满意的策略能够将整个棋盘粉刷完毕，使得任意两个格子之间的最短距离在它们被粉刷后保持不变。

其实就是不能在刷的时候出现跳格子被刷。可以看下面的图片。
## 做法
先考虑一下小的数据。

不妨设 $n\le m$，$f(n,m)$ 为所求值。

$m=1$ 此时一定是 $f(1,1)=1$。

$n=1$ 且 $m\ne 1$。此时一定是 $f(1,m)=2$，即从左往右刷和从右往左刷。

$n=2$ 可以找规律得到 $f(2,m)=m\times 4$。例如 $m=6$ 时如图：
有 $4$ 个形如：
![](https://cdn.luogu.com.cn/upload/image_hosting/vk81qrox.webp)
有 $m\times 4-4$ 个形如：
![](https://cdn.luogu.com.cn/upload/image_hosting/90ws1sou.webp)
这里是从左往右，从 $(1,3)$ 开始的图，当然还有 $(i,j)$ 其中 $i=1,2$，$j=1,2,\dots m-1$。还有从右往左再翻两倍。

并且没有别的解了。

最难的部分在 $3\le n$。
首先先发现最后一定是在四个角，且概率（出现的个数）相等。

而且最后一定完整刷过边上的一整行或列。
这也很明显，假设红色是已经经过的区域。
![](https://cdn.luogu.com.cn/upload/image_hosting/92h1soax.webp)
蓝色两点的最短距离减小了，开始要绕过中间的点，现在就不用了。

于是就可以递归了：
$$f(i,j)=(f(i-1,j)\times \frac{1}{4}+f(i,j-1)\times \frac{1}{4})\times 4=f(i-1,j)+f(i,j-1)$$
意思是到每个角落的路线个数是从 $i-1,j$ 的一个角落或 $i,j-1$ 的一个角落出发得到的。这只对$i,j\ge 3$有效，因为要保证 $(i-1,j)$ 和 $(i,j-1)$ 有四个角。

这就是著名的杨辉三角的表达式，就不多讲了。
$$f(i,j) = \mathrm{C}_{i+j-2}^{i-1} = \frac{(i+j-2)!}{i! j!}$$
```cpp
#include<bits/stdc++.h>
using namespace std;
#define LL long long
#define mod 1000000007
#define N 1000005
int jc[N],inv[N];
int f(int n,int m){
	if(n==1&&m==1)return 1;
	if(n==1||m==1)return 2;
	if(n==2||m==2){
		n=max(n,m);
		return 4*n%mod;
	}
	return 4LL*jc[n+m-2]%mod*inv[n-1]%mod*inv[m-1]%mod;
}
int pow(int a,int b){
	int mul=1;
	while(b){
		if(b&1)mul=mul*1LL*a%mod;
		a=a*1LL*a%mod;
		b>>=1;
	}
	return mul;
}
int main(){
	jc[0]=1;
	jc[1]=1;
	for(int i=2;i<=1000000;i++)jc[i]=jc[i-1]*1LL*i%mod;
	for(int i=2;i<=1000000;i++)inv[i]=pow(jc[i],mod-2);
	int T;
	cin>>T;
	while(T--){
		int n,m;
		cin>>n>>m;
		cout<<f(n,m)<<endl;
	}
	return 0;
}
```
