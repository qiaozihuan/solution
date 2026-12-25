中档题。  
容易看出光路折射模型，将坐标摊平，二分入射角，维护入射角的 $\operatorname{sin}$ 值，注意特判全反射的情况。

UPD：我们首先处理横坐标变换，改为全部向右走的形式（$\Delta x_i=x_i'-x'_{i-1}=|x_i-x_{i-1}|,x_{n+1}=0$），这样当前单位长度路径所耗费的代价就仅与当前横坐标位置相关。考虑代价可以转化为类似路程除以速度（速度 $v_i$ 为当前总质量 $M_i=\sum_{j=i}^n m_i+M$ 的倒数）的形式，根据拉格朗日乘数法证明或者利用初中物理知识可以知道，如果我们模拟类似光路折射的入射角偏转并最后到达了某个点，则经过的路径一定是到达该点的最小代价路径。同理可以证明，由于光速不断变快，入射角单调增加，在中途不发生全反射的情况下，最后到达 $x=x'_{n+1}$ 的时候 $y$ 坐标是入射角的单调增函数。因此可以二分入射角，在二分过程中维护当前偏转角 $\theta$（为了保留精度，维护 $\delta=\sin\theta$），在第 $i$ 个介质内经过的路程为 $S_i=\dfrac{x'_i-x'_{i-1}}{\cos\theta}=\dfrac{\Delta x_i}{\sqrt{1-\delta^2}}$，代价为 $\dfrac {S_i}{v_i}$。光线离开介质 $i$ 时由折射定律，$\dfrac{\sin \theta}{\sin\theta'}=\dfrac{v_i}{v_{i+1}}$。假设计算出的 $\sin{\theta'}>1$，说明发生了全反射。若最终 $y>y_0$ 或者中途发生了全反射则说明入射角过大，否则说明入射角过小。

细节比较多。
```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int maxn=10009;
using ld=long double;
#define eps 1e-12
ld m[maxn],x[maxn];
ld X[maxn];
ld v[maxn];
int main()
{
	int n;
	ld M,y;

	scanf("%d",&n);
	scanf("%Lf %Lf",&M,&y);
	for(int i=1;i<=n;++i) scanf("%Lf",m+i);
	for(int i=1;i<=n;++i) scanf("%Lf",X+i);
	int fl=1;
	for(int i=1;i<=n;++i){
		if(std::abs(X[i])>eps){
			fl=0;
		}
	}
	if(fl){
		printf("%.9Lf\n",y*M);
		return 0;
	}
	for(int i=1;i<=n;++i)
		x[i]=x[i-1]+std::abs(X[i]-X[i-1]);
	x[n+1]=x[n]+std::abs(X[n]);
	v[++n]=M;
	for(int i=n-1;i;--i)
		v[i]=v[i+1]+m[i];
	ld sum=v[1];
	long double l=0,r=std::acos(-1)/2-eps;
	long double res=-1,mid,ans=-1;
	while(r-l>eps)
	{
		mid=(l+r)/2; res=0;
		long double san=std::sin(mid),cy=0;
		int flag=0;
		for(int i=1;i<n;++i)
		{
			ld R=(x[i]-x[i-1])/std::sqrt(1-san*san);
			res+=R*v[i];
			cy=cy+R*san;
			san*=v[i]/v[i+1];
			if(san>1){
				flag=1;
				break;
			}
		}
		ld R=(x[n]-x[n-1])/std::sqrt(1-san*san);
		res+=R*v[n];
		cy=cy+R*san;
		if(flag || cy>y)
		{
			r=mid;
			if(flag!=1)ans=res;
		}
		else{
			l=mid;
			ans=res;
		}
	}
	printf("%.9Lf\n",ans);
	return 0;
}
```
