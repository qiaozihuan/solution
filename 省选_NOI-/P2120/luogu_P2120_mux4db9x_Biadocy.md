[本文同步发表于我的博客园](https://www.cnblogs.com/landsol/p/17766695.html)

令 $f_i$ 表示在 $i$ 工厂建立仓库，$i+1\sim n-1$ 工厂不建立仓库的最小费用。对成品数量 $p$ 做一遍前缀和。

转移直接枚举上一个建立的仓库位置：

$$f_i=\min\{f_j-(p_i-p_j)\times(x_n-x_i)+c_i|j<i\}$$

考虑两个转移点 $j<k$，若 $j$ 对于当前位置 $i$ 更优：

$$f_j-(p_i-p_j)\times(x_n-x_i)+c_i<f_k-(p_i-p_k)\times(x_n-x_i)+c_i$$

$$f_j-f_k<(x_n-x_i)\times(p_i-p_j-p_i+p_k)$$

$$\frac{f_k-f_j}{p_k-p_j}>x_i-x_n$$

$x_i-x_n$ 随着 $i$ 增大单调递增，维护 $(p,f)$ 的下凸包。

---

可惜这个做法被 hack 了，因为 $p_n$ 可能为 $0$，最后一个工厂不一定要建仓库，所以不能在前面就把后面的贡献计算好。

令 $f_i$ 表示只考虑前 $i$ 个工厂并在 $i$ 工厂建立仓库的最小费用。

转移直接枚举上一个建立的仓库位置：

$$f_i=\min\left\{\left.f_j+\left(\sum_{l=j+1}^i(x_i-x_l)\times p_l\right)+c_i\right|j<i\right\}$$

$$f_i=\min\left\{\left.f_j+\left(\sum_{l=j+1}^i x_i\times p_l\right)-\left(\sum_{l=j+1}^i x_l\times p_l\right)+c_i\right|j<i\right\}$$

令 $s_i$ 表示 $x_i\times p_i$ 的前缀和数组，然后对 $p$ 做一遍前缀和：

$$f_i=\min\{f_j+x_i\times(p_i-p_j)-(s_i-s_j)+c_i|j<i\}$$

考虑两个转移点 $j<k$，若 $j$ 对于当前位置 $i$ 更优：

$$f_j+x_i\times(p_i-p_j)-(s_i-s_j)+c_i<f_k+x_i\times(p_i-p_k)-(s_i-s_k)+c_i$$

$$f_j-x_i\times p_j+s_j<f_k-x_i\times p_k+s_k$$

$$f_j-f_k+s_j-s_k<x_i\times p_j-x_i\times p_k$$

$$\frac{f_k-f_j+s_k-s_j}{p_k-p_j}>x_i$$

$x_i$ 随着 $i$ 增大单调递增，维护 $(p,f+s)$ 的下凸包。

**如果中途出现了分母为 $\bm 0$ 的情况，斜率应视为无穷大乘上纵坐标差的符号。**因为下凸包横坐标相同时应保留纵坐标较小的点，加入一个纵坐标更小的点时队首会被弹掉，加入一个纵坐标更大的点时队尾会被弹掉，**所以始终只保留了纵坐标最小的一个点。**

**最后答案就在最后一个 $\bm{p>0}$ 的位置到 $\bm n$ 中。**

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define N 1000005
#define Db double
#define Min(x,y)((x)<(y)?x:y)
#define For(i,x,y)for(i=x;i<=(y);i++)
ll p[N],f[N],s[N];
int x[N],c[N],que[N];
int read()
{
	int A;
	bool K;
	char C;
	C=A=K=0;
	while(C<'0'||C>'9')K|=C=='-',C=getchar();
	while(C>'/'&&C<':')A=(A<<3)+(A<<1)+(C^48),C=getchar();
	return(K?-A:A);
}
Db slope(int j,int k)
{
	Db y=f[k]-f[j]+s[k]-s[j];
	return(p[k]==p[j]?(!y?0:(y>0?1e19:-1e19)):y/Db(p[k]-p[j]));
}
int main()
{
	int n,i,head,tail;
	n=read();
	head=tail=1;
	For(i,1,n)
	{
		x[i]=read(),p[i]=read(),c[i]=read();
		s[i]=s[i-1]+x[i]*p[i];
		p[i]+=p[i-1];
	}
	For(i,1,n)
	{
		while(head<tail&&slope(que[head],que[head+1])<=x[i])head++;
//		cerr<<que[head]<<' '<<i<<endl;
		f[i]=f[que[head]]+x[i]*(p[i]-p[que[head]])-(s[i]-s[que[head]])+c[i];
		while(head<tail&&slope(que[tail-1],que[tail])>=slope(que[tail-1],i))tail--;
		que[++tail]=i;
	}
	i=n;
	while(i&&!(p[i]-p[i-1]))i--;
//	cerr<<i<<endl;
	For(i,i,n-1)f[n]=Min(f[n],f[i]);
	cout<<f[n];
	return 0;
}
//#include<bits/stdc++.h>
//using namespace std;
//typedef long long ll;
//#define N 1000005
//#define Db double
//#define Min(x,y)((x)<(y)?x:y)
//#define For(i,x,y)for(i=x;i<=(y);i++)
//ll p[N],f[N];
//int x[N],c[N],que[N];
//int read()
//{
//	int A;
//	bool K;
//	char C;
//	C=A=K=0;
//	while(C<'0'||C>'9')K|=C=='-',C=getchar();
//	while(C>'/'&&C<':')A=(A<<3)+(A<<1)+(C^48),C=getchar();
//	return(K?-A:A);
//}
//Db slope(int j,int k)
//{
//	return Db(f[k]-f[j])/Db(p[k]-p[j]);
//}
//int main()
//{
//	int n,i,head,tail;
//	n=read();
//	head=tail=1;
//	For(i,1,n)
//	{
//		x[i]=read(),p[i]=read(),c[i]=read();
//		f[0]-=p[i]*x[i];
//		p[i]+=p[i-1];
//	}
//	f[0]+=p[n]*x[n];
//	For(i,1,n-1)
//	{
//		while(head<tail&&slope(que[head],que[head+1])<=x[i]-x[n])head++;
//		f[i]=f[que[head]]-(p[i]-p[que[head]])*(x[n]-x[i])+c[i];
//		while(head<tail&&slope(que[tail-1],que[tail])>=slope(que[tail-1],i))tail--;
//		que[++tail]=i;
//	}
//	For(i,1,n-1)f[0]=Min(f[0],f[i]);
//	cout<<f[0]+c[n];
//	return 0;
//}
```
