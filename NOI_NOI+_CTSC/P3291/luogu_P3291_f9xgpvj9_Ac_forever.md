## 不正常人思路：模拟退火~~不~~好题。

思路很简单，每次随机 $(a,b)$ 并 $O(n)$ 计算答案，套一个退火模板即可。

时间复杂度很大，要吸氧才能过。

```cpp

#include<climits>
#include<cstdio>
#include<ctime>
#include<cmath>
#define max(a,b) ((a)>(b)?(a):(b))
#define min(a,b) ((a)<(b)?(a):(b))
#define N 1000001
using namespace std;
int n,atk[N],dnf[N];
typedef long long ll;
inline double Rand(){return rand()*2-RAND_MAX;}
double calc(ll a,ll b){
	double maxn=0;
	register int i;
	for(i=1;i<=n;i++)
		maxn=max(maxn,(double)(atk[i]*1.0/a*b+dnf[i]*1.0/b*a+atk[i]+dnf[i]));
	return maxn;
}
inline ll read()
{
    ll x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9')ch=getchar();
    while(ch>='0' && ch<='9')
        x=x*10+ch-'0',ch=getchar();
    return x;
}
void solve(){
	double T=1e6,ans=calc(1,1),lans=ans;
	ll x=1,y=1;
	// printf("%.lf\n",ans);
	while(T>1e-6){
		ll x1=x+Rand()*T;
		ll y1=y+Rand()*T;
		if(x1==0)x1=1;
		if(y1==0)y1=1;
		if(x1<0)x1=-x1;
		if(y1<0)y1=-y1;
		double qq=calc(x1,y1),delta=lans-qq;
		if(ans>qq)ans=qq;
		if(lans>qq||exp(delta/T)*RAND_MAX>rand())x=x1,y=y1,lans=qq;
		T*=0.9;
	}
	printf("%.4lf",ans);
}
int main(){
	srand(time(NULL));
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		atk[i]=read(),dnf[i]=read();
	solve();
}
```

## 正常人思路
由题意，我们可以得到这样一个式子：
$ans=\max_{i=1}^{i \leq n}(\frac{atk_i}{a} \times b+ \frac{dnf_i}{b} \times a+atk_i+dnf_i)$
 
 这是不难理解的吧？
 因为任意时刻 $atk$ 与 $dnf$ 均不能为负。
 
 可以想到的是二分一个 $mid$，判断是否有满足的 $(a,b)$，则要使 $mid$ 满足条件，必有 $\frac{atk_i}{a} \times b+ \frac{dnf_i}{b} \times a+atk_i+dnf_i \leq mid$。
 
 设 $k= \frac{b}{a}$，则原式 $=atk_i \times k + \frac{dnf_i}{k} +atk_i+dnf_i \leq mid$。
 
 将 $mid$ 移至右边，两边同时乘上 $k$，得到：$atk_i k^2+(atk_i+dnf_i-mid) k+dnf_i \leq 0$
 
 发现这是一个关于 $k$ 的一元二次不等式，解出 $k$ 的范围，若对于 $i (1 \leq i \leq n)$ 中的所有 $k$ 有公共解集，则此 $mid$ 合法，统计答案。 
 代码就不放了。
