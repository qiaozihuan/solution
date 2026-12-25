由于每次都是一个部件从头连着加工到尾，没有停下的情况，所以我们仅考虑相邻两个部件的关系。

（即如果把第一个部件删掉，第二个部件和第三个部件在最优策略下生产的时间差并不会有改变。）

什么关系呢？

设第 $i$ 个部件和第 $i+1$ 个部件的时间差为 $x_i$，那么，对于任意 $k$：

$$x_i+C_{i+1}\sum_{j\leq k-1}T_j\geq C_{i}\sum_{j\leq k}T_j$$

这是根据题目定义来的，对于每个工厂 $k$，若以 $1$ 号工厂生产 $i$ 为时间轴原点，则左边为 $k-1$ 工厂结束生产 $i+1$ 的时间，右边是 $k$ 工厂结束生产 $i$ 的时间，显然根据题意前者应当不小于后者。

变变形，令 $S_x=\sum_{i\leq x}T_i$，则上式变为：

$$x_i+C_{i+1}S_{k-1}\geq C_{i}S_k\\x_i\geq C_{i}S_k-C_{i+1}S_{k-1}$$

由于我们要最小的等待时间，那么：

$$x_i=\max_k\left(C_{i}S_k-C_{i+1}S_{k-1}\right)\\x_i=C_i \max_k \left(S_k-\frac{C_{i+1}}{C_i}S_{k-1}\right)$$

为什么把 $C_i$ 提到前面去呢，因为 $x_i$ 和 $C_i$ 是一家，提完了之后 $\max$ 部分就变成了一个 $y-kx$ 的形式了。

把平面和直线的定义带进去，就相当于我们要求有若干个点坐标 $(S_{k-1},S_k)$，每次询问一个斜率 $\frac{C_{i+1}}{C_i}$，问使得截距 $b=y-kx=\frac{x_i}{C_i}$ 最大成立的点坐标是什么。

（斜率优化并不是求出截距用截距转移，会有精度误差，而是求出使得截距最大成立的整数点坐标用那个转移，注意不要用分数式子转移，用变换前的整数式子。）

本题不同于一般的斜率优化，不需要求出一个值添加一个点坐标。

Code:
```cpp
#include<bits/stdc++.h>
#define x(a) a.x
#define y(a) a.y
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
using namespace std;typedef long double db;typedef long long ll;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char *p1,*p2,buf[1<<21];
int read() {
	int s=0,w=0;char ch=gc();
	while(ch<'0'||ch>'9') w|=(ch=='-'),ch=gc();
	while(ch>='0'&&ch<='9') s=(s<<3)+(s<<1)+(ch^48),ch=gc();
	return w?-s:s;
} const int N=1e5+5;const db l=1;
struct P {
	ll x,y;P() {}
	P(ll _x,ll _y) {x=_x;y=_y;}
} st[N];ll ans,c[N],s[N];db k[N];int n,m,tp;
bool sd(P p1,P p2,P p3) {return (y(p2)-y(p1))*(x(p3)-x(p1))<(y(p3)-y(p1))*(x(p2)-x(p1));}
P Max(db K) {return st[upper_bound(k+1,k+tp+1,K,greater<db>())-k-1];}
int main() {
	n=read();m=read();
	F(i,1,n) s[i]=s[i-1]+read();
	F(i,1,m) c[i]=read();
	if(n==1) {
		F(i,1,m) ans+=s[1]*c[i];
		cout<<ans<<endl;
		return 0;
	}
	F(i,1,n) {
		while(tp>1&&sd(st[tp-1],st[tp],P(s[i-1],s[i]))) tp--;
		st[++tp]=P(s[i-1],s[i]);
	}
	F(i,2,tp) k[i]=l*(y(st[i])-y(st[i-1]))/(x(st[i])-x(st[i-1]));k[1]=1e20;
	F(i,1,m-1) {
		P x=Max(l*c[i+1]/c[i]);
		ans+=1ll*c[i]*y(x)-1ll*c[i+1]*x(x);
	} ans+=1ll*s[n]*c[m];cout<<ans;
	return 0;
}
```
