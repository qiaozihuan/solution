# 思路

讲详细一点。

首先我们用生活常识来看一下这个题。

首先因为一杯水的能量 $E$ 与其 $V,T$ 成正比，然后此题又没有其它与 $E$ 相关的量，所以不妨设 $E=V*T$。

- 能量守恒： $\sum_{i=1}^n l_i\cdot a_i=\sum_{i=1}^n l_i\cdot b_i$，因为全过程能量并没有任何的损失或增加，只有水之间能量的转移，所以该式显然即为 $E_前=E_后$。
- 熵增定律：简单来说，就是正常情况下你显然无法用两杯温水淦出一杯冷水和一杯热水，只能用一杯冷水和一杯热水混合成两杯温水。

能量守恒显然是好判的，那熵增定律是否满足怎么判断呢？

有点难搞，考虑画图表示出所有的水杯辅助思考。

我们考虑用一个向量 $(V,E)$ 来表示一杯水，然后将其扔到平面直角坐标系上，容易发现此时斜率 $k=\dfrac{E-0}{V-0}=T$，质量守恒与能量守恒在图上的含义即为 $\sum_{i=1}^n(l_i,a_i)=(\sum_{i=1}^nl_i,\sum_{i=1}^n l_i\cdot a_i)=(\sum_{i=1}^nl_i,\sum_{i=1}^n l_i\cdot b_i)=\sum_{i=1}^n(l_i,b_i)$，这又启示我们可以将前后水杯所对应的向量首尾相接，就像这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/r1i5lue2.png?x-oss-process=image/resize,m_lfit,h_600,w_600)

接下来，我们来挖掘这个玩意的一些性质。

![](https://cdn.luogu.com.cn/upload/image_hosting/krghtolw.png?x-oss-process=image/resize,m_lfit,h_600,w_600)

而又根据贪心思想，我们会先尝试就 $T$ 从高到低地将水杯混合，先尝试去凑所要求的最高温的水杯，然后次高温……直到把要凑的全部凑完，所以们可以将前后水杯按 $T$ 从大到小排序，然后再依次首尾相接。

就像这样：（其中蓝线为初始状态，红线为要转化成的状态）

![](https://cdn.luogu.com.cn/upload/image_hosting/5sytssns.png?x-oss-process=image/resize,m_lfit,h_600,w_600)

先凑红线上温度最高的水杯：

![](https://cdn.luogu.com.cn/upload/image_hosting/4ta8z1q3.png?x-oss-process=image/resize,m_lfit,h_600,w_600)

然后凑次高的：

![](https://cdn.luogu.com.cn/upload/image_hosting/uwah8tzt.png?x-oss-process=image/resize,m_lfit,h_600,w_600)

依此类推，我们就会发现若蓝线始终不在红线下就有解，否则就无解。

所以这道题就做完了，时间复杂度瓶颈在排序。

# 代码

$\text{Talk\ is\ cheap,show\ me\ the\ code.}$

```cpp
#include<bits/stdc++.h>
using namespace std;
#define f(n,m,i) for(int i(n);i<=m;++i)
#define ll long long
#define gc getchar_unlocked()
inline const int ip(){
	int g(0);char c(gc);bool ne(0);
	for(;c>'9'||c<'0';c=gc)	if(c=='-')	ne^=1;
	for(;c<='9'&&c>='0';c=gc)	g=g*10+(c^48);
	return ne?-g:g;
}
inline const ll min(const ll &a,const ll &b){	return a<b?a:b;}
inline const ll max(const ll &a,const ll &b){	return a<b?b:a;}
const int N(100005);
int t,n,l,x,y;
ll e;
struct wat{
	int l,t;ll e,s;wat(int x=0,int y=0){	l=x,t=y;}
	friend bool operator<(wat a,wat b){	return a.t>b.t;}
	ll fun(ll x){	return e+(x-s)*t;}
}a[N],b[N];
int main(){
	t=ip();
	while(t--){
		n=ip(),e=0;
		f(1,n,i)	l=ip(),x=ip(),y=ip(),a[i]=wat(l,x),b[i]=wat(l,y),e+=1ll*(x-y)*l;
		if(e){	puts("NIE");continue;}
		sort(a+1,a+n+1),sort(b+1,b+n+1);
		f(1,n,i)	a[i].e=a[i-1].e+1ll*a[i].l*a[i].t,b[i].e=b[i-1].e+1ll*b[i].l*b[i].t;
		f(1,n,i)	a[i].s=a[i-1].s+a[i].l,b[i].s=b[i-1].s+b[i].l;
		int p(1);
		f(1,n,i){
			do{	ll x(max(a[i].s-a[i].l,b[p].s-b[p].l)),y(min(a[i].s,b[p].s));
				if(x<=y&&(a[i].fun(x)<b[p].fun(x)||a[i].fun(y)<b[p].fun(y))){	puts("NIE");goto o;}
				++p;
			}while(a[i].s>b[p].s);
			--p;
		}
		puts("TAK");o:;
	}
	return 0;
}
```
