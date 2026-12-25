这道题感觉思路很妙。

卡西尼恒等式是什么？我不知道。

但这道题可以数形结合乱搞。

![](https://cdn.luogu.com.cn/upload/image_hosting/i58mizcd.png?x-oss-process=image/resize,m_lfit,h_6800,w_9000)

所以 $f(i)=\operatorname{fib}(i)*\operatorname{fib}(i+1)$。

代入可得 $\text{原式}=(\sum\limits^n_{i=1}\operatorname{fib}(i)*\operatorname{fib}(i-1)*\operatorname{fib}(i-2)+\operatorname{fib}^3(i))+f(n)=(\sum\limits^n_{i=1}\operatorname{fib}(i)*\operatorname{fib}(i-1)*\operatorname{fib}(i-2)+\operatorname{fib}^3(i))+\operatorname{fib}(n)*\operatorname{fib}(n+1)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/zyqj9ajt.png?x-oss-process=image/resize,m_lfit,h_6800,w_9000)

设最大的正方体边长为 $\operatorname{fib}(i)$，你发现 $\operatorname{fib}(i)*\operatorname{fib}(i-1)*\operatorname{fib}(i-2)$ 就是大正方体右面的，第二大的正方体上面的，有一条边和大正方体上表面右棱长度一样且完全重合的长方体体积。

然后你会发现 $\sum\limits^n_{i=1}\operatorname{fib}(i)*\operatorname{fib}(i-1)*\operatorname{fib}(i-2)+\operatorname{fib}^3(i))$ 就是 $\operatorname{fib}^2(n)*\operatorname{fib}(n+1)$。

于是 $\text{原式}=\operatorname{fib}(n)*\operatorname{fib}(n+1)*(\operatorname{fib}(n)+1)$。

然后就是基础的矩阵快速幂优化DP了。

Talking is cheap,show me the code：
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
int mod;
struct matrix
{
	int c[2][2];
	matrix operator*(const matrix &p)const
	{
		matrix q;
		for(int i=0;i<2;i++)for(int j=0;j<2;j++)q.c[i][j]=0;
		for(int i=0;i<2;i++)for(int j=0;j<2;j++)for(int k=0;k<2;k++)(q.c[i][j]+=c[i][k]*p.c[k][j])%=mod;
		return q;
	}
	matrix operator^(int x)const
	{
		matrix q;
		for(int i=0;i<2;i++)for(int j=0;j<2;j++)q.c[i][j]=(i==j);
		matrix p=*this;
		for(int i=x;i;i>>=1)
		{
			if(i&1)q=q*p;
			p=p*p;
		}
		return q;
	}
}sta,res;
signed main()
{
	int t;
	cin>>t;
	sta.c[0][1]=res.c[0][1]=res.c[1][0]=res.c[1][1]=1;
	while(t--)
	{
		int n;
		scanf("%lld%lld",&n,&mod);
		matrix t=sta*(res^n);
		printf("%lld\n",t.c[0][0]*t.c[0][1]%mod*(t.c[0][0]+1)%mod);
	}
}
```
