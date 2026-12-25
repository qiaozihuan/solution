**观前提示：本篇题解面向萌新，有些部分（也可能是全篇）的描述可能过于详细。**  

# 引入：  

我们泱泱OI无奇不有，比如**在低于线性复杂度求解积性函数的前缀和**。  
显然，这类题目不适合每项计算答案并求和。主播主播，你的暴力求和还是太吃操作了，有没有更高效强势的算法推荐一下？  
有的兄弟有的，有一种能在 $O(n^{\frac{2}{3}})$ 的时间复杂度内解决此类问题的算法，它叫做**杜教筛**。  

# 前置知识的简单介绍：  

## 线性筛求解积性函数：  

对于积性函数 $f$，它满足性质：  
$$f(ij)=f(i)\times f(j)\qquad(i\perp j)$$  
在[线性筛](https://www.luogu.com.cn/problem/P3383)中，每次标记合数都由其最小的质因数完成，在大多数情况下，标记合数 $k$ 的最小质因数 $p$ 和 $\frac{k}{p}$ 是互质的，可以借助上述性质求解积性函数 $f(k)$ 的值。对于不互质的少数情况以及求解质数的积性函数值，就需要借助特定积性函数 $f$ 的本身性质求解（或暴力计算qaq）。  

## 狄利克雷卷积：  

设 $f$ 和 $g$ 是算术函数，记 $f$ 和 $g$ 的狄利克雷卷积为 $f * g$，定义为：  
$$(f * g)(n)=\sum_{d\mid n}f(d)g(\frac{n}{d})$$  
其中 $d\mid n$ 表示 $d$ 整除 $n$，卷积是对**正因数求和**。  
**狄利克雷卷积满足交换律、
结合律和分配律**。  

## 整除分块：  

[整除分块](https://www.luogu.com.cn/problem/P2261)利用了一个性质：  
对于正整数 $n$ 和正整数 $i$ 满足 $i\le n$，将 $\lfloor\frac{n}{i}\rfloor$ 按相同值分块，块数小于 $2\sqrt n$。对于正整数 $i$ 和 $j$，若 $\lfloor \frac{n}{i} \rfloor=\lfloor \frac{n}{j} \rfloor$，那么对于给定的 $i$，$j$ 的最大值为 $\lfloor \frac{n}{\lfloor \frac{n}{i} \rfloor} \rfloor$。详细实现见整除分块的相关题目。 

# 杜教筛：  

杜教筛的核心思想是对于不方便计算的积性函数 $f$，利用**狄利克雷卷积**和**整除分块**的思想，构造容易计算的函数 $g$ 和 $h$，满足 $h=g * f$（也即 $h=f*g$）。  
根据定义，对 $h(i)$ 求和，有：  
$$\sum_{i=1}^{n}h(i)=\sum_{i=1}^{n}\sum_{d\mid i}^{i}g(d)f(\frac{i}{d})$$  
接下来的一步变换昵称为“杜教筛变换”：  
$$\sum_{i=1}^{n}\sum_{d\mid i}^{i}g(d)f(\frac{i}{d})=\sum_{d=1}^{n}g(d)\sum_{d\mid i}^{n}f(\frac{i}{d})$$  
让我们**感性理解**一下这里发生了什么。在左式，对于每一个小于等于 $n$ 的正整数 $i$，它每一个正因数 $d$ 的 $g(d)$ 的值都会乘上 $f(\frac{i}{d})$并计入总和。在右式，对于每一个小于等于 $n$ 的正整数 $d$，$g(d)$ 的值会乘上 $d$ 的所有小于等于 $n$ 的正整数倍数 $i$ 的 $f(\frac {i}{d})$ 的和。通过直观感受，我们~~口胡~~发现**杜教筛变换可以近似视作乘法分配律的应用，将每一项乘积重新分组**，并且**左右两式的求和方式是等价的，不重不漏**。  
然后：  
$$\sum_{d=1}^{n}g(d)\sum_{d\mid i}^{n}f(\frac{i}{d})=\sum_{d=1}^{n}g(d)\sum_{i=1}^{\lfloor\frac{n}{d}\rfloor}f(i)$$  
这步变换是显然的，将右侧的 $\frac{i}{d}$ 换成了 $i$，并且求和的实际范围不变。  
我们记$S(n)=\sum_{i=1}^n f(i)$，那么 $S(n)$ 即为所求。因此：  
$$\sum_{d=1}^{n}g(d)\sum_{i=1}^{\lfloor\frac{n}{d}\rfloor}f(i)=\sum_{d=1}^{n}g(d)S(\lfloor\frac{n}{d}\rfloor)$$  
即：  
$$\sum_{i=1}^n h(i)=\sum_{d=1}^{n}g(d)S(\lfloor\frac{n}{d}\rfloor)$$  
为计算 $S(n)$，我们要构造递推式：  
$$\sum_{i=1}^n h(i)=\sum_{d=1}^{n}g(d)S(\lfloor\frac{n}{d}\rfloor)$$  
$$\sum_{i=1}^n h(i)=g(1)S(n)+\sum_{d=2}^{n}g(d)S(\lfloor\frac{n}{d}\rfloor)$$  
移项得：  
$$g(1)S(n)=\sum_{i=1}^n h(i)-\sum_{d=2}^{n}g(d)S(\lfloor\frac{n}{d}\rfloor)$$  
出于此时求和不再嵌套，即 $d$ 与 $i$ 无关，我们可以化为：  
$$g(1)S(n)=\sum_{i=1}^n h(i)-\sum_{i=2}^{n}g(i)S(\lfloor\frac{n}{i}\rfloor)$$  

# 实现方式：  

在复杂度证明（后文）中，我们认为能通过**线性筛**预处理出数据范围 $n$ 中前 $n^\frac{2}{3}$ 的 $S(i)$，然后通过**整除分块**和**记忆化搜索**进行递推（递归）。  

# 应用：  

狄利克雷卷积是杜教筛的基本原理之一，观察定义$(f * g)(n)=\sum_{d\mid n}f(d)g(\frac{n}{d})$，注意到有一部分 $\sum_{d\mid n}f(d)$，这启示我们，如果发现求解的函数 $f$  具有形如 $\sum_{d\mid n}f(d)$ 的性质，我们便可以**根据性质对症下药构造简单易算**的 $g$ 和 $h$。  
*P.S.因为狄利克雷卷积满足交换律，$f$ 和 $g$ 的先后顺序是允许交换的，上文杜教筛公式的证明过程是 $g$ 在前 $f$ 在后，但这并无太大影响。*  
以此题为例，欧拉函数 $\phi$ 具有性质：  
$$n=\sum_{d\mid n} \phi(d)$$  
我们将其改写为：  
$$id=\phi * I$$  
带入公式：  
$$S_{\phi}(n)=\sum_{i=1}^n i-\sum_{i=2}^n S_{\phi}(\lfloor\frac{n}{i}\rfloor)=\frac{n(n+1)}{2}-\sum_{i=2}^n S_{\phi}(\lfloor\frac{n}{i}\rfloor)$$  
同样的，莫比乌斯函数 $\mu$ 具有性质：  
$$[n=1]=\sum_{d\mid n}\mu(d)$$  
$[n=1]$ 表示条件 $n=1$ 的布尔值。  
因此：  
$$S_{\mu}(n)=\sum_{i=1}^n [n=1]-\sum_{i=2}^{n}S_{\mu}(\lfloor\frac{n}{i}\rfloor)=1-\sum_{i=2}^{n}S_{\mu}(\lfloor\frac{n}{i}\rfloor)$$  
对于这两个函数，我们构造的 $g$ 和 $h$ 是极其简单的，我们可以开始计算了。  
因为当 $p$ 为质数，$k$ 为大于 $1$ 的正整数时：  
$$\phi(p^k)=(p-1)p^{k-1}$$  
$$\mu(p^k)=0$$  
所以结合积性函数的性质，我们能解决上文提到的线性筛求积性函数值的毒点。  
观察数据范围，$n^\frac{2}{3}\approx 1.6\times 10^6$，这显然是可以接受的，明显优于线性做法。我们先预处理这部分的 $\phi$ 和 $\mu$ 的函数值，然后求出前缀和（其实多处理一点也不会出大问题）。  
然后对于每次询问，我们结合公式递归记忆化搜索，将每一次算出、未被预处理的前缀和记录在 unordered_map 中（因为它基于哈希表，比基于红黑树的 map **查询更快**）之后的每一次询问，我们都可以利用之前记忆化储存的答案，对搜索进行剪枝。  
当然，观察数据范围，[不开 long long 见祖宗](https://www.luogu.com.cn/discuss/1104054)。  

# ACcode：  

```cpp
#include <bits/stdc++.h>
using namespace std;
int p[5000010],mu[5000010],cnt,n,T;
bool isp[5000010];
long long phi[5000010];
unordered_map<int,int> summu;
unordered_map<int,long long> sumphi;
void euler_sieve(){
	isp[0]=isp[1]=true;
	mu[1]=phi[1]=1;
	for(int i=2;i<=5000000;++i){
		if(!isp[i]){
			p[++cnt]=i;
			mu[i]=-1;
			phi[i]=i-1;
		}
		for(int j=1;j<=cnt&&p[j]*i<=5000000;++j){
			isp[i*p[j]]=true;
			if(i%p[j]){
				mu[i*p[j]]=-mu[i];
				phi[i*p[j]]=phi[i]*phi[p[j]];
			}
			else{
				mu[i*p[j]]=0;
				phi[i*p[j]]=phi[i]*p[j];
                break;
			}
		}
	}
	for(int i=1;i<=5000000;++i){
		mu[i]+=mu[i-1];
		phi[i]+=phi[i-1];
	}
}
long long solve_mu(int x){
	if(x<=5000000) return mu[x];
	if(summu[x]) return summu[x];
	long long ans=1;
	for(register long long i=2,j;i<=x;i=j+1){
		j=x/(x/i);
		ans-=(j-i+1)*solve_mu(x/i);
	}
	return summu[x]=ans;
}
long long solve_phi(long long x){
	if(x<=5000000) return phi[x];
	if(sumphi[x]) return sumphi[x];
	long long ans=x*(x+1)/2;
	for(register long long i=2,j;i<=x;i=j+1){
		j=x/(x/i);
		ans-=(j-i+1)*solve_phi(x/i);
	}
	return sumphi[x]=ans;
}
int main(){
	euler_sieve();
	scanf("%d",&T);
	for(int i=1;i<=T;++i){
		scanf("%d",&n);
		printf("%lld %lld\n",solve_phi(n),solve_mu(n));
	}
	return 0;
}
```

# 说句题外话：复杂度证明：

其实只记结论也没什么问题的awa。  
省略公式中的函数 $h$ 与 $g$，不考虑线性筛，分析简化后 $S(n)=\sum_{i=2}^n S(\lfloor\frac{n}{i}\rfloor)$ 的复杂度。
设 $T(n)$ 为 $S(n)$ 的时间复杂度，展开第一层：  
$$S(n)=S(\lfloor\frac{n}{2}\rfloor)+S(\lfloor\frac{n}{3}\rfloor)+...+S(\lfloor\frac{n}{n}\rfloor)$$  
根据整除分块的原理，右式一共有 $O(\sqrt n)$ 种 $S$，相加时又有 $O(\sqrt n)$ 次合并，总时间：  
$$T(n)=O(\sqrt n)+O(\sum_{i=2}^{\sqrt n}T(\frac{n}{i}))$$  
再展开一层：  
$$T(\frac{n}{i})=O(\sqrt{\frac{n}{i}})+O(\sum_{j=2}^{\sqrt {\frac{n}{i}}} T(\frac{\frac{n}{i}}{j}))$$  
省略高阶小项，$T(\frac{n}{i})=O(\sqrt{\frac{n}{i}})$，简洁明了。  
合并得：  
$$T(n)=O(\sqrt n)+O(\sum_{i=2}^{\sqrt n}(\sqrt\frac{n}{i}))$$  
后一项更大，因为：  
$$O(\sum_{i=2}^{\sqrt n}(\sqrt\frac{n}{i}))\approx O(\int_0^{\sqrt n} \sqrt{\frac{n}{x}}dx)=O(n^{\frac{3}{4}})$$   
所以对于记忆化搜索：  
$$T(n)=O(n^{\frac{3}{4}})$$
然而我们如果用线性筛预处理前 $k$ 项的答案，我们就只要在搜索中求 $k<\lfloor\frac{n}{i}\rfloor\le n$的部分，即有 $1<i\le\frac{n}{k}$。  
因此，复杂度变为：  
$$T(n)=\sum_{i=2}^{\frac{n}{k}}O(\sqrt{\frac{n}{i}})\approx O(\int_0^{\frac{n}{k}}\sqrt{\frac{n}{x}}dx)=O(\frac{n}{\sqrt k})$$  
考虑线性筛时间，则总算法复杂度：  
$$T'(n)=O(k)+T(n)=O(k)+O(\frac{n}{\sqrt k})$$  
联系均值不等式，我们认为差不多 $k=\frac{n}{\sqrt k}$ 时，即 $k=n^{\frac{2}{3}}$ 时 $T'(n)$ 取到最小值 $O(n^{\frac{2}{3}})$，且优于 $O(n^{\frac{3}{4}})$。  
我们预处理前 $O(n^{\frac{2}{3}})$ 的答案就好。
