一道莫反和组合的好题！

[题目链接](https://www.luogu.com.cn/problem/P4152)

## step 1：枚举方式
根据莫反题的经验，我们肯定要找到一种方法枚举最大公约数。

枚举每个点的坐标，再考虑经不经过同一直线，这样时间复杂度是指数级的，肯定不现实。

不如从直线出发，先枚举直线，再从直线上选整点。

但是，我们怎么枚举直线？难道对于所有 $x_i=p_i+tv_i$，我们枚举每一个 $p_i$ 和 $v_i$ 吗？这样整点也不好求。根据点斜式，只要有一个点和一个向量就能确定一条直线。我们能不能枚举第一个点和直线方向呢？显然可以，直线方向便可以是第一个点和最后一个点的差向量。

至于整点数目，还记得[ P1447 能量采集](https://www.luogu.com.cn/problem/P1447)这道题吗？其中的结论是：对于以原点 $O$ 和点 $A(x,y)$ 为端点的线段，不包括原点，过 $\gcd(x,y)$ 个整点。将线段扩展到高维，再平移使 $O$ 与枚举的的第一个的重合，就能求出整点数。

具体地，设直线的方向向量为 $(t_1,t_2,\cdots,t_n)$，第一个点为 $(x_1,x_2,\cdots,x_n)$，由于最后一个点为第一个点加上该向量，第 $i$ 维坐标不能超过 $m_i$，因此有 $x_i+t_i\le m_i$，即 $1\le x_i\le m_i-t_i$，根据乘法原理，第一个点共有 $(m_1-t_1)(m_2-t_2)\cdots(m_n-t_n)=\prod\limits_{i=1}^n{(m_i-t_i)}$ 种选法。

再考虑每一条直线的贡献。除去确定的一头一尾两个点，我们可以得到剩下的整点一共有 $\gcd(t_1,t_2,\cdots,t_n)-1$ 个，从中选出 $c-2$ 个就是贡献，即 $\dbinom{\gcd(t_1,t_2,\cdots,t_n)-1}{c-2}$。

这个式子与第一个点的位置无关，根据加法原理，我们得出了答案的表达式：

$$\sum\limits_{t_1=1}^{m_1}\sum\limits_{t_2=1}^{m_2}\cdots\sum\limits_{t_n=1}^{m_n}{\dbinom{\gcd(t_1,t_2,\cdots,t_n)-1}{c-2}\prod\limits_{i=1}^n{(m_i-t_i)}}$$

下面就是推式子时间了呢。

## step 2：推式子
为了大家看得方便，我们记 $m=\min\limits_i{m_i}$

原式为

$$\sum\limits_{t_1=1}^{m_1}\sum\limits_{t_2=1}^{m_2}\cdots\sum\limits_{t_n=1}^{m_n}{\dbinom{\gcd(t_1,t_2,\cdots,t_n)-1}{c-2}\prod\limits_{i=1}^n{(m_i-t_i)}}$$

莫反套路，枚举最大公约数，得

$$\sum\limits_{d=1}^m\sum\limits_{t_1=1}^{m_1}\sum\limits_{t_2=1}^{m_2}\cdots\sum\limits_{t_n=1}^{m_n}{[\gcd(t_1,t_2,\cdots,t_n=d)]\dbinom{d-1}{c-2}\prod\limits_{i=1}^n{(m_i-t_i)}}$$

最大公约数化为一，提取公因数 $\dbinom{d-1}{c-2}$，得

$$\sum\limits_{d=1}^m\dbinom{d-1}{c-2}\sum\limits_{t_1=1}^{\lfloor \frac{m_1}d\rfloor}\sum\limits_{t_2=1}^{\lfloor \frac{m_2}d\rfloor}\cdots\sum\limits_{t_n=1}^{\lfloor \frac{m_n}d\rfloor}{[\gcd(t_1,t_2,\cdots,t_n=1)]\prod\limits_{i=1}^n{(m_i-dt_i)}}$$

莫比乌斯反演，得

$$\sum\limits_{d=1}^m\dbinom{d-1}{c-2}\sum\limits_{t_1=1}^{\lfloor \frac{m_1}d\rfloor}\sum\limits_{t_2=1}^{\lfloor \frac{m_2}d\rfloor}\cdots\sum\limits_{t_n=1}^{\lfloor \frac{m_n}d\rfloor}\sum\limits_{k|t_1,k|t_2,\cdots,k|t_n}{\mu(k)\prod\limits_{i=1}^n{(m_i-dt_i)}}$$

枚举因数变为枚举倍数，得

$$\sum\limits_{d=1}^m\dbinom{d-1}{c-2}\sum\limits_{k=1}^{\lfloor \frac m d\rfloor}\mu(k)\sum\limits_{t_1=1}^{\lfloor \frac{m_1}{kd}\rfloor}\sum\limits_{t_2=1}^{\lfloor \frac{m_2}{kd}\rfloor}\cdots\sum\limits_{t_n=1}^{\lfloor \frac{m_n}{kd}\rfloor}\prod\limits_{i=1}^n{(m_i-kdt_i)}$$

设 $s=kd$，枚举 $s$，得

$$\sum\limits_{s=1}^m\sum\limits_{d|s}\dbinom{d-1}{c-2}\mu(\dfrac s d)\sum\limits_{t_1=1}^{\lfloor \frac{m_1}s\rfloor}\sum\limits_{t_2=1}^{\lfloor \frac{m_2}s\rfloor}\cdots\sum\limits_{t_n=1}^{\lfloor \frac{m_n}s\rfloor}\prod\limits_{i=1}^n{(m_i-st_i)}$$

到这里似乎不知道怎么推了，目前的各题解也没说后面的求积号是怎么换到前面去的。让我们记 

$$f(s,c)=\sum\limits_{d|s}\dbinom{d-1}{c-2}\mu(\dfrac s d)$$

$$g(n,s)=\sum\limits_{t_1=1}^{\lfloor \frac{m_1}s\rfloor}\sum\limits_{t_2=1}^{\lfloor \frac{m_2}s\rfloor}\cdots\sum\limits_{t_n=1}^{\lfloor \frac{m_n}s\rfloor}\prod\limits_{i=1}^n{(m_i-st_i)}$$

我们将在下一部分好好讨论怎么处理。这样，原式可化为

$$\sum\limits_{s=1}^m f(s,c)g(n,s)$$

## step 3：处理函数 $f$ 与 $g$
### 函数 $g$
先看看其他题解没说清楚的 $g(n,s)$。

其为

$$\sum\limits_{t_1=1}^{\lfloor \frac{m_1}s\rfloor}\sum\limits_{t_2=1}^{\lfloor \frac{m_2}s\rfloor}\cdots\sum\limits_{t_n=1}^{\lfloor \frac{m_n}s\rfloor}\prod\limits_{i=1}^n{(m_i-st_i)}$$

为了方便转化，拆开求积号，得

$$\sum\limits_{t_1=1}^{\lfloor \frac{m_1}s\rfloor}\sum\limits_{t_2=1}^{\lfloor \frac{m_2}s\rfloor}\cdots\sum\limits_{t_n=1}^{\lfloor \frac{m_n}s\rfloor}{(m_1-st_1)(m_2-st_2)\cdots(m_n-st_n)}$$

注意到只有最后一项和最里层求和号有关，乘法分配律提出其他项，得

$$\sum\limits_{t_1=1}^{\lfloor \frac{m_1}s\rfloor}\sum\limits_{t_2=1}^{\lfloor \frac{m_2}s\rfloor}\cdots\sum\limits_{t_{n-1}=1}^{\lfloor \frac{m_{n-1}}s\rfloor}(m_1-st_1)(m_2-st_2)\cdots(m_{n-1}-st_{n-1})\sum\limits_{t_n=1}^{\lfloor \frac{m_n}s\rfloor}{(m_n-st_n)}$$

最后一项就和前面没有关系了，当成一个常数，交换到前面，再用求积号缩写，得

$$\sum\limits_{t_n=1}^{\lfloor \frac{m_n}s\rfloor}{(m_n-st_n)}\sum\limits_{t_1=1}^{\lfloor \frac{m_1}s\rfloor}\sum\limits_{t_2=1}^{\lfloor \frac{m_2}s\rfloor}\cdots\sum\limits_{t_{n-1}=1}^{\lfloor \frac{m_{n-1}}s\rfloor}\prod\limits_{i=1}^{n-1}{(m_i-st_i)}$$

后面这玩意恰好是 $g(n-1,s)$，前面的东西可以拆开然后等差数列求和，得

$$(\lfloor\dfrac{m_n}s\rfloor m_n-\dfrac{s(\lfloor\dfrac{m_n}s\rfloor+1)\lfloor\dfrac{m_n}s\rfloor}2)g(n-1,s)$$

综上所述，我们有 

$$g(n,s)=g(n-1,s)(\lfloor\dfrac{m_n}s\rfloor m_n-\dfrac{s(\lfloor\dfrac{m_n}s\rfloor+1)\lfloor\dfrac{m_n}s\rfloor}2)$$

边界为 $g(0,s)=1$。

这就是一个常系数线性齐次递推，也不需要什么生成函数特征方程什么东西，直接不停展开，可以得到

$$g(n,s)=\prod\limits_{i=1}^n{(\lfloor\dfrac{m_i}s\rfloor m_i-\dfrac{s(\lfloor\dfrac{m_i}s\rfloor+1)\lfloor\dfrac{m_i}s\rfloor}2)}$$

就好了。

### 函数 $f$
再来看 $f(s,c)$。

其定义为

$$f(s,c)=\sum\limits_{d|s}\dbinom{d-1}{c-2}\mu(\dfrac s d)$$

怎么化简呢？虽然很像莫反的式子，但是好不容易化成这样又不能化回去。怎么办？

既然无法化简了，那就直接尝试计算！用类似埃氏筛的思想，对于每个 $c$，先枚举 $d$ 和其倍数并累加。
记第 $i$ 组数据中的 $c$ 为 $c_i$，再记 $C=\max\limits_{i} c_i$，则时间复杂度 $O(Cm\log\log m)$，完全够用。

## step 3：回到原式
将两个函数带回原式，有

$$\sum\limits_{s=1}^m f(s,c)\prod\limits_{i=1}^n{(\lfloor\dfrac{m_i}s\rfloor m_i-\dfrac{s(\lfloor\dfrac{m_i}s\rfloor+1)\lfloor\dfrac{m_i}s\rfloor}2)}$$

另外，右边这一堆看似能整除分块，但实际上即使分了块也是 $O(\sqrt m)$，还不如暴力计算的 $O(n)$。

但是，如果仅仅暴力计算，时间复杂度 $O(Tnm+Cm\log\log m)$，不算常数，极限数据大约在 $10^8$ 多，在超时的边缘疯狂试探。

怎么办？

等等，通常情况下，计算机一秒钟能跑 $10^9$，也就是说，卡卡常是能过的。

其他题解中的 dalao 已经说过计算 $O(Tn\sqrt m)$ 的做法了，在这里我就只具体讲如何卡常。详见下部分。

## step 4：卡常

让我们先写出毫无优化的代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define F(i,a,b) for(int i(a),i##i(b);i<=i##i;++i)
#define R(i,a,b) for(int i(a),i##i(b);i>=i##i;--i)
using namespace std;
const int MOD=10007,INV=5004; 
inline int input(){
	int x;char ch;
	for(ch=getchar();ch>'9'||ch<'0';ch=getchar());
	for(x=0;ch>='0'&&ch<='9';ch=getchar()) x=(x<<3)+(x<<1)+(ch^48);
	return x;
}
vector<int>prime;
bitset<100001>v;
int mu[100001];
inline void pre_mu(){
	mu[1]=1;v[1]=1;
	F(i,2,100000){
		if(!v[i]){prime.push_back(i);mu[i]=-1;}
		for(auto j:prime){
		    ll k=(ll)i*j;
			if(k>100000) break;
			v[k]=1;
			if(i%j) mu[k]=-mu[i];
			else break;
		}
	}
	return;
}
int C[100001][19],f[100001][21];
inline void pre_cf(){
	C[0][0]=C[1][0]=C[1][1]=1;
	F(i,2,100000){
		C[i][0]=1;
		F(j,1,min(i,18)) C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;
	}
	F(c,2,20) F(i,1,100000) for(int j(1),t(i);t<=100000;++j,t+=i) f[t][c]=(f[t][c]+(ll)C[i-1][c-2]*mu[j]+MOD)%MOD;
	return;
}
int n,m[12],c,ans;
int main(){
	pre_mu();
	pre_cf();
	R(T,input(),1){
		n=input(),c=input();
		int minm(0x7fffffff);
		F(i,1,n) m[i]=input(),minm=min(minm,m[i]);
		ans=0;
		F(s,1,minm){
			ll res(f[s][c]);
			F(i,1,n){
				int t=m[i]/s;
				res=res*((ll)t*m[i]%MOD-(ll)s*(t+1)%MOD*t%MOD*INV%MOD+MOD)%MOD;
			}
			ans=(ans+res)%MOD;
		}
		printf("%d\n",ans);
	}
	return 0;
}
```

结果是 [TLE 50pt](https://www.luogu.com.cn/record/116315038)。

我们知道，取模极其浪费时间，这里又大量取模。我们要减少取模次数，例如一起取模或变为减法。

首先，线性筛中的取模可不可以去掉？这里是为了保证质数只枚举到最小质因数以保证线性。为什么不修改数组 `v`，使其不仅仅记录是否是合数，更记录下每个数的最小质因数呢？这样，线性筛中就没有取模了。

此外，`vector` 常数也很大，直接改成普通数组。

将线性筛改为：

```cpp
int v[100001],prime[100001],head=0;
int mu[100001];
inline void pre_mu(){
	mu[1]=1;v[1]=1;
	F(i,2,100000){
		if(!v[i]){prime[++head]=i,mu[i]=-1,v[i]=i;}
		F(j,1,head){
		    ll k=(ll)i*prime[j];
			if(k>100000) break;
			v[k]=prime[j];
			if(prime[j]<v[i]) mu[k]=-mu[i];
			else break;
		}
	}
	return;
}
```

其次，这里模数特别小，一步一取模很浪费。尤其在第一层求和时，里面答案取模不超过 $10006$，个数不超过 $100000$，乘在一起，`long long` 完全够用，根本不需要取模。同样，算 $s(\lfloor\dfrac{m_i}s\rfloor+1)\lfloor\dfrac{m_i}s\rfloor$ 用 `long long` 也足够了，连 $2$ 的逆元都不用求，直接除就行，再用位运算优化。

中间改成：

```cpp
F(s,1,minm){
	ll res(f[s][c]);
	F(i,1,n){
		int t=m[i]/s;
		res=res*((ll)t*m[i]-((ll)s*(t+1)*t>>1)+MOD)%MOD;
	}
	ans+=res;
}
```

这样交上去，有 [TLE 80pt](https://www.luogu.com.cn/record/116321624)。

同样，把预处理的取模也改掉。又因为 $\mu$ 只有三个取值，我们把乘法写成三目运算符：

```cpp
inline void pre_cf(){
	C[0][0]=C[1][0]=C[1][1]=1;
	F(i,2,100000){
		C[i][0]=1;
		F(j,1,min(i,18)){
			C[i][j]=C[i-1][j]+C[i-1][j-1];
			C[i][j]=C[i][j]>MOD?C[i][j]-MOD:C[i][j];
		}
	}
	F(c,2,20) F(i,1,100000) for(int j(1),t(i);t<=100000;++j,t+=i) if(mu[j]){
		f[t][c]=f[t][c]+(ll)(mu[j]==1?C[i-1][c-2]:MOD-C[i-1][c-2]);
		f[t][c]=f[t][c]>MOD?f[t][c]-MOD:f[t][c];
	}
	return;
}
```

读入也是，`fread` 安排上，再加 O2 优化：

```cpp
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
char buf[1<<20],*p1(buf),*p2(buf);
```

[就可过了](https://www.luogu.com.cn/record/116345277)。

## step 5：附上代码
如果你不想把上面的代码拼起来，欢迎来[云剪贴板](https://www.luogu.com.cn/paste/gxeoe6ty)复制。

完结撒花 qwq~
