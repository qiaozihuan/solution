# P4213 题解
**upd on 2026/4/6：** 时间复杂度证明有误，已修改。

杜教筛模板题。

[题目传送门](https://www.luogu.com.cn/problem/P4213)
>杜教筛被用于处理一类数论函数的前缀和问题。对于数论函数 $f$，杜教筛可以在低于线性时间的复杂度内计算 
 $S(n)=\sum_{i=1}^{n}f(i)$ 的算法思想。
 >
>——以上内容来自 Oi-wiki。
## 1. 前置知识
### 1.1 积性函数
>对于一个定义域为所有正整数的函数（数论函数），若满足 $\forall p,q\in N^*$ 且 $\gcd(p,q)=1$ 时，有 $f(pq)=f(p)f(q)$，则称此数论函数为积性函数。
>
>特别的，若 $\forall p,q\in N^*$，都有  $f(pq)=f(p)f(q)$，则称此数论函数为**完全**积性函数。
>
这里举一些栗子，

比如 $\varphi$，$\sigma$，以及接下来1.3会讲的 $\mu$ 都是积性函数。

单位函数 $id(n)=n$，元函数 $\epsilon(n)=[n=1]$，幂函数 $I_k(n)=n^k$（特殊的，$I(n)=1$）

其中 $\left [   \right ] $ 是艾弗森括号，若 $\left [ P \right ] $ 中 $P$ 为真，则值为 1，否则为 0。（类似于布尔型变量）

### 1.2 数论分块（整除分块）
这是为了解决一类求和问题：$\sum_{i=1}^{n} \lfloor \frac{n}{i} \rfloor$。

这里如果我们打出表格（以 8 为例）


|i|1|2|3|4|5|6|7|8|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|8/i|8|4|2|2|1|1|1|1|

会发现有一些 $\lfloor \frac{n}{i} \rfloor$ 会重复连续出现，具体表现为，若 $l$ 为该块的左端点，则右端点为 $\lfloor \frac{n}{ \lfloor \frac{n}{i} \rfloor } \rfloor$。

证明如下
![](https://cdn.luogu.com.cn/upload/image_hosting/wz21gt15.png)

代码如下
```cpp
int ans=0;
for(int l=1,r;l<=n;l=r+1){
    r=n/(n/l);
    ans+=(r-l+1)*(n/l);
}
```

这样我们分块的数量小于 $2\sqrt{n}$ 种。时间复杂度为 $O(\sqrt{n})$

也简单证明一下
![](https://cdn.luogu.com.cn/upload/image_hosting/plt5kcan.png)
### 1.3 狄利克雷卷积
设 $f$，$g$ 为两个数论函数，则定义他们的狄利克雷卷积为 $(f*g)(n)=\sum_{d \mid n} f(d)g(\frac{n}{d})$。

注意：

1.狄利克雷卷积满足交换律和结合律。

2.$I*id=\sigma$，$\varphi*I=id$。

3.特别的，对于任意数论函数 $f$，都有 $f*\epsilon=\epsilon*f=f$。

4.两个积性函数的狄利克雷卷积仍是积性函数。
### 1.4 莫比乌斯函数&莫比乌斯反演
先给出莫比乌斯函数的定义。
$$
\mu(i)=\begin{cases}
 1 &  x=1 \\
 (-1)^{k} &  x= {\textstyle \prod_{i=1}^{k} p_i} \text{ 且 } p_i为互不相同的素数\\
 0 & \text{其他情况}
\end{cases}
$$

莫比乌斯函数也是一个积性函数，特别的

$$
\sum_{d\mid n} \mu(d)=\epsilon(n)=\left [ n=1 \right ] 
$$
接下来就可以给出莫比乌斯反演公式了。

若 $f$ 为一个算数函数（数论函数），$F$ 为 $f$ 的和函数，即 $F(n)=\sum_{d\mid n} f(d)$，则有
$$
f(n)=\sum_{d\mid n} \mu(d)F(\frac{n}{d})
$$
所以设 $f$ 是算术函数，它的和函数 $F(n)=\sum_{d\mid n} f(d)$。如果 $f$ 是积性函数，则 $F$ 也是积性函数。如果 $F$ 是极性函数，则 $f$ 也是也是积性函数。

注意莫比乌斯反演不需要 $f$ 是积性函数。
## 2. 算法介绍
### 2.1 推导
接下来就是 ~~无聊~~ 有趣的推式子。
问题的原型是这样的，设 $f$ 为一个积性函数，在低于线性时间复杂度内计算 $S(n)=\sum_{i=1}^{n} f(i)$。

为了使其低于线性时间复杂度，尝试构造形如 $\sum_{i=1}^{n} \lfloor \frac{n}{i} \rfloor$ 的整除分块。

构造两个积性函数 $h$ 和 $g$，满足狄利克雷卷积（以下简称卷积） $h=g*f$。

由卷积的定义得 $h(i)=\sum_{d\mid i} g(d)f(\frac{i}{d})$，对 $h(i)$ 求和，有
$$\begin{aligned} 
  \sum_{i=1}^{n} h(i)&=\sum_{i=1}^{n} \sum_{d\mid i}g(d)f(\frac{i}{d})\\
  &=\sum_{d=1}^{n}g(d)\sum_{d|i}^{n}f(\frac{i}{d})\text{(“杜教筛变换”)}\\
  &=\sum_{d=1}^{n}g(d)\sum_{i=1}^{\lfloor \frac{n}{d} \rfloor} f(i)\\
  &=\sum_{d=1}^{n}g(d)S(\lfloor \frac{n}{d} \rfloor)
\end{aligned}$$
最后一步得到 $\sum_{i=1}^{n} h(i)=\sum_{d=1}^{n}f(d)S(\lfloor \frac{n}{d} \rfloor)$。则
$$
\begin{aligned}
  \sum_{i=1}^{n} h(i)&=g(1)S(n)+\sum_{d=2}^{n}g(d)S(\lfloor \frac{n}{d} \rfloor)\\
  g(1)S(n)&=\sum_{i=1}^{n}h(i)-\sum_{i=2}^{n}g(i)S(\lfloor \frac{n}{i} \rfloor)
\end{aligned}
$$
这就是杜教筛公式。
### 2.2 实现
我们可以用递归来实现一个朴素版本（伪代码）：
```cpp
typedef long long ll;
ll getsum(ll n){
    ll ans=sumh(n);   //h 的前缀和
    for(int l=2,r;l<=n;l=r+1){
        r=n/(n/l);
        ans-=(sumg(r)-sumg(l-1))*(getsum(n/l));   //整除分块
    }
    return ans;
}
```
我们会发现这版代码时间复杂度为 $O(n^{\frac{3}{4}})$。

但我们发现其实还可以优化，比如用线性筛预处理一部分，还有在递归时加入记忆化。

先以此题为例，有特殊性质 $n=\sum_{d|n} \varphi(d)$，$[n=1]=\sum_{d|n} \mu(d)$。

对于 $\varphi$，有 $id=\varphi*I$，所以有
$$
\begin{aligned}
  S(n)&=\sum_{i=1}^{n}i-\sum_{i=2}^{n}S(\lfloor \frac{n}{i} \rfloor)\\
  &=\frac{n(n+1)}{2}-\sum_{i=2}^{n}S(\lfloor \frac{n}{i} \rfloor)
\end{aligned}
$$

对于 $\mu$，有 $\epsilon=\mu*I$，所以有
$$
\begin{aligned}
  S(n)&=\sum_{i=1}^{n}\epsilon(i)-\sum_{i=2}^{n}S(\lfloor \frac{n}{i} \rfloor)\\
  &=1-\sum_{i=2}^{n}S(\lfloor \frac{n}{i} \rfloor)
\end{aligned}
$$

[代码](https://www.luogu.com.cn/record/225579308)用 unordered_map 实现如下
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5e6+10;
ll mu[N],phi[N],vis[N],pri[N];
unordered_map<ll,ll> sumphi;
unordered_map<ll,ll> summu;
void init()
{
	vis[0]=vis[1]=1;
    mu[1]=phi[1]=1;
    int cnt=0;
    for(int i=2;i<N;i++){
        if(vis[i]==0){
            phi[i]=i-1;
            mu[i]=-1;
            vis[i]=1;
            pri[++cnt]=i;
        }
        for(int j=1;j<=cnt;j++){
            if(i*pri[j]>=N){
                break;
            }
            vis[i*pri[j]]=1;
            if(i%pri[j]==0){
                phi[i*pri[j]]=phi[i]*pri[j];
                mu[i*pri[j]]=0;
                break;
            }
            phi[i*pri[j]]=phi[i]*phi[pri[j]];
            mu[i*pri[j]]=-mu[i];
        }
    }
    for(int i=1;i<N;i++){
        phi[i]+=phi[i-1];
        mu[i]+=mu[i-1];
    }
}
ll getsphi(ll x){
	if(x<N){
		return phi[x];
	}
	else if(sumphi.count(x)){
		return sumphi[x];
	}
	ll ans=x*(x+1)/2;
	for(ll l=2,r;l<=x;l=r+1){
		r=x/(x/l);
		ans-=(r-l+1)*getsphi(x/l);
	}
	sumphi[x]=ans;
	return ans;
}//杜教筛
ll getsmu(ll x){
	if(x<N){
		return mu[x];
	}
	else if(summu.count(x)){
		return summu[x];
	}
	ll ans=1;
	for(ll l=2,r;l<=x;l=r+1){
		r=x/(x/l);
		ans-=(r-l+1)*getsmu(x/l);
	}
	summu[x]=ans;
	return ans;
}//杜教筛
int main(){
	init();
	int t;
	cin>>t;
	while(t--){
		ll n;
		cin>>n;
		cout<<getsphi(n)<<" "<<getsmu(n)<<endl;
	}
	return 0;
}
```
不过这版代码有个小问题，就是 unordered_map 会有一点常数。所以我们可以直接建一个长度为 $2\sqrt{n}$ 的数组。

[改进](https://www.luogu.com.cn/record/225582366)如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5e6+10,M=1<<17;
ll n,mu[N],phi[N],vis[N],pri[N],sumphi[M],summu[M];
ll ind(ll x){
    ll t=sqrt(n);
    if(x<=t) return x;
    if(x>t) return t+n/x;
}
\\线性筛略去
ll getsphi(ll x){
	if(x<N){
		return phi[x];
	}
	else if(sumphi[ind(x)]!=-1){
        return sumphi[ind(x)];
    }
	\\杜教筛略去
}
ll getsmu(ll x){
	if(x<N){
		return mu[x];
	}
	else if(summu[ind(x)]!=-1){
		return summu[ind(x)];
	}
	\\杜教筛略去
}
int main(){
	init();
	int t;
	cin>>t;
	while(t--){
        memset(summu,-1,sizeof(summu));
        memset(sumphi,-1,sizeof(sumphi));    //记得清空
		cin>>n;
		cout<<getsphi(n)<<" "<<getsmu(n)<<endl;
	}
	return 0;
}
```
这样时间复杂度是 $O(n^{\frac{2}{3}})$。
### 2.3 时间复杂度证明（~~过于~~比较复杂，可略过）

回到公式 $ g(1)S(n)=\sum_{i=1}^{n}h(i)-\sum_{i=2}^{n}g(i)S(\lfloor \frac{n}{i} \rfloor)$。

如果函数 $g$ 和 $h$ 选的好的话，可以在 $O(1)$ 时间复杂度内求出前缀和。

设计算 $\sum_{i=1}^{n} (f * g)(i)$ 和 $\sum_{i=1}^{n} g(i)$ 的时间复杂度均为 $O(1)$。设计算 $S(n)$ 的时间复杂度为 $T(n)$，则：
::::error[错误证法]

展开第一层，有
$$
\begin{aligned}
  T(n)&=O(\sqrt{n})+O \left[ \sum_{i=2}^{\sqrt{n}} T(\frac{n}{i}) \right ] 
\end{aligned}
$$

在展开一层，有
$$
\begin{aligned}
  T(\frac{n}{i})&=O(\sqrt{\frac{n}{i}})+O\left[ \sum_{k=2}^{\sqrt{\frac{n}{i}}} T(\frac{\frac{n}{i}}{k}) \right]\\
  &=O(\sqrt{\frac{n}{i}}) 
\end{aligned}
$$
第二项是高阶小量，可以直接省略。

回带可以得到
$$
\begin{aligned}
  T(n)&=O(\sqrt{n})+O \left[ \sum_{i=2}^{\sqrt{n}} T(\frac{n}{i}) \right ]\\
  &=O(\sqrt{n})+O \left[ \sum_{i=2}^{\sqrt{n}} (\sqrt{\frac{n}{i}}) \right ]
\end{aligned}
$$

可以看出最后一项最大，只看它就行了。

于是就有
$$
\begin{aligned}
  T(n)&=O \left[ \sum_{i=2}^{\sqrt{n}} (\sqrt{\frac{n}{i}}) \right ] \approx O(\int_{0}^{\sqrt n} \sqrt{\frac{n}{x}}\mathop{} \! \mathrm{d} x)\\&=O(n^{\frac{3}{4}}) 
\end{aligned}
$$
:::warning[错误原因（引自 OI Wiki）]
在“视为高阶无穷小量”时，这里的论断过于突然，我们仔细分析一下，将 $T\left(\left\lfloor \dfrac{n}{i} \right\rfloor\right)$ 代入 $T(n)$ 的式子里，有：

$$\begin{aligned} T(n) & = \Theta\left(\sqrt{n}\right) + O\left(\sum_{i=2}^{\lfloor\sqrt{n}\rfloor} \sqrt{\frac{n}{i}}\right) + O\left(\sum_{i=2}^{\lfloor\sqrt{n}\rfloor} \sum_{j=2}^{\lfloor\sqrt{n/i}\rfloor} T\left(\left\lfloor\frac{n}{ij}\right\rfloor\right)\right) \\ & = O\left(\sqrt{n} + \int_{0}^{\sqrt{n}} \sqrt{\frac{n}{x}} \mathrm{d}x\right) + O\left(\sum_{i=2}^{\lfloor\sqrt{n}\rfloor} \sum_{j=2}^{\lfloor\sqrt{n/i}\rfloor} T\left(\left\lfloor\frac{n}{ij}\right\rfloor\right)\right) \\ & = O\left(n^{3/4}\right) + O\left(\sum_{i=2}^{\lfloor\sqrt{n}\rfloor} \sum_{j=2}^{\lfloor\sqrt{n/i}\rfloor} T\left(\left\lfloor\frac{n}{ij}\right\rfloor\right)\right) \end{aligned}$$

我们考虑 $\displaystyle\sum_{i=2}^{\lfloor\sqrt{n}\rfloor} \sum_{j=2}^{\lfloor\sqrt{n/i}\rfloor} T\left(\left\lfloor\frac{n}{ij}\right\rfloor\right)$ 这部分，不难发现：

$$\begin{aligned} \sum_{i=2}^{\lfloor\sqrt{n}\rfloor} \sum_{j=2}^{\lfloor\sqrt{n/i}\rfloor} T\left(\left\lfloor\frac{n}{ij}\right\rfloor\right) & = \Omega\left(\sum_{i=2}^{\lfloor\sqrt{n}\rfloor} T\left(\left\lfloor\frac{n}{i} \cdot \left\lfloor\sqrt{\frac{n}{i}}\right\rfloor^{-1}\right\rfloor\right)\right) \\ & = \Omega\left(\sum_{i=2}^{\lfloor\sqrt{n}\rfloor} T\left(\left\lfloor\sqrt{\frac{n}{i}}\right\rfloor\right)\right) \end{aligned}$$

由于没有引入记忆化，因此上式中的 $T\left(\left\lfloor\sqrt{\dfrac{n}{i}}\right\rfloor\right)$ 仍然是 $\Omega\left(\left(\dfrac{n}{i}\right)^{1/4}\right)$ 的，进而所谓的「高阶无穷小」部分是不可以舍去的。

实际上杜教筛的亚线性时间复杂度是由记忆化保证的。只有使用了记忆化之后才能保证不会出现那个多重求和的项。

:::
::::
::::success[正确证明（引用自 OI Wiki）]
令 $R(n) = \left\{\left\lfloor \dfrac{n}{k} \right\rfloor : k = 2, 3, \ldots, n\right\}$。利用数论分块的性质可知，对任意的 $m \in R(n)$，都有 $R(m) \subseteq R(n)$（证明[见此处](https://oi-wiki.org/math/number-theory/sqrt-decomposition/#%E6%80%A7%E8%B4%A8)）。也就是说，使用记忆化之后，只需要对所有 $k \in R(n)$ 计算一次 $S(k)$ 就可以得到 $R(n)$ 的值。而这些点的数目 $|R(n)| = O(\sqrt{n})$。


$$\begin{aligned} T(n) & = \sum_{k \in R(n)} T(k) \\ & = \Theta(\sqrt{n}) + \sum_{k=1}^{\lfloor\sqrt{n}\rfloor} O(\sqrt{k}) + \sum_{k=2}^{\lfloor\sqrt{n}\rfloor} O\left(\sqrt{\frac{n}{k}}\right) \\ & = O\left(\int_{0}^{\sqrt{n}} \left(\sqrt{x} + \sqrt{\frac{n}{x}}\right) \mathrm{d}x\right) \\ & = O\left(n^{3/4}\right). \end{aligned}$$


若我们可以预处理出一部分 $S(k)$，其中 $k = 1, 2, \ldots, m$，$m \geq \lfloor\sqrt{n}\rfloor$。设预处理的时间复杂度为 $T_0(m)$，则此时的 $T(n)$ 为：

$$\begin{aligned} T(n) & = T_0(m) + \sum_{k \in R(n); k > m} T(k) \\ & = T_0(m) + \sum_{k=1}^{\lfloor n/m \rfloor} O\left(\sqrt{\frac{n}{k}}\right) \\ & = O\left(T_0(m) + \int_{0}^{n/m} \sqrt{\frac{n}{x}} \mathrm{d}x\right) \\ & = O\left(T_0(m) + \frac{n}{\sqrt{m}}\right). \end{aligned}$$

若 $T_0(m) = O(m)$（如线性筛），由均值不等式可知：当 $m = \Theta\left(n^{2/3}\right)$ 时，$T(n)$ 取得最小值 $O\left(n^{2/3}\right)$。
::::

所以该算法的关键就是要找到合适的 $h$ 和 $g$，使得它们可以快速（大多是情况为 $O(1)$）求出前缀和。

比如求解的函数由形如 $\sum_{d\mid n} f(d)$ 的性质，就容易找到 $g$ 和 $h$。
## 3. 应用
建议大家自己推一遍式子，感受其中的“杜教筛变换”。

然后大家可以完成 [P3768](https://www.luogu.com.cn/problem/P3768)。

有些莫比乌斯反演的推式子题可能会要求在低于线性时间复杂度内求出莫比乌斯函数前缀和，这时就可以用杜教筛。
## 4. 文献来源
1.杜教筛的介绍——[Oi-wiki](https://oi-wiki.org/math/number-theory/du/#%E7%AE%97%E6%B3%95%E6%80%9D%E6%83%B3)

2.前置知识、杜教筛的推导和时间复杂度错误证明——《算法竞赛》P454~P458，罗勇军等著

3.时间复杂度正确证明——[Oi-wiki](https://oi-wiki.org/math/number-theory/du/#%E6%97%B6%E9%97%B4%E5%A4%8D%E6%9D%82%E5%BA%A6)
