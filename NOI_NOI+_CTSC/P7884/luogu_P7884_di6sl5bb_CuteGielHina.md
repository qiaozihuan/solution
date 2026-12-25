:::info
致歉，这道题我最初贺了 [@ケロシ](https://www.luogu.com.cn/user/511639) 老师的板子，回来谢罪了。
:::

ML 的板子咋啥都有，还有个埃氏筛分块打表创过去的老哥。

这里讲下自己的见解。

刚学 OI 两年的萌新，如有错误之处还望指出 ><。

前置知识：线性筛（欧拉筛），容斥定理（话说都做这题了应该会这俩吧）。

**下文中值域限定为 $[1,n]$。**

提示：$n^{\frac{1}{2}}$ 等价于 $\sqrt{n}$。

# 一些定义

- $p_n$ 表示第 $n$ 个质数。
- $\pi(n)$ 表示 $[1,n]$ 中的质数个数。
- $\Phi(n,a)$ 表示 $[1,n]$ 中，不能被前 $a$ 个质数整除的数的个数。

# 先置：Legendre 公式

这个是 ML 的核心之一。

它的公式为 $\pi(n)=\Phi(n,a)+a-1$。

这个是结论，证明可能会有点长，所以放折叠框里了。

::::info[证明]
首先，对于任何一个合数 $n$，总满足一个定理：

**$n$ 至少有一个质因子 $p$，满足 $p \le n^{\frac{1}{2}}$**。

:::info[证明]
设两个整数 $p \times q = n$，其中 $n$ 为合数，$1 < p \le q$，且 $p,q$ 均为正整数。

假设 $p,q$ 均大于 $n^{\frac{1}{2}}$，那么 $p \times q>n^{\frac{1}{2}} \times n^{\frac{1}{2}}=n$。

由于 $p \times q = n$，因此假设不成立。

因为 $p \le q$，因此 $p$ 一定小于等于 $n^\frac{1}{2}$。

对于 $p$ 分讨：

- 当 $p$ 为质数时，那我们已经找到一个质因子 $\le n^{\frac{1}{2}}$。
- 当 $p$ 为合数时，我们可以对其进行质因数分解从而拆成更小的质数相乘，由于被拆出来的质数一定比 $p$ 小，所以也必然 $\le n^{\frac{1}{2}}$。

因此，对于任意合数 $n$，总满足其存在一个质因子 $p$，满足 $p \le n^{\frac{1}{2}}$。
:::

设 $a=\pi(n^\frac{1}{2})$，即不超过 $n^\frac{1}{2}$ 的质数个数，记这些质数为 $p_1,p_2,......,p_a$。

由定义可知，$\Phi(n,a)$ 就是求 $[1,n]$ 中不能被 $p_1,p_2,......,p_a$ 中任何一个数整除的数的个数。

设我们有任意两个合数 $m \le n$，根据刚才证明的定理，必定存在一个质因子 $p \le m^{\frac{1}{2}} \le n^{\frac{1}{2}}$。也就是说，任意合数 $m$ 总能被这 $a$ 个质数中的至少一个整除。

由此得出结论：**当我们用这 $a$ 个质数去筛时，所有小于等于 $n$ 的合数都会被筛去。**

因此，$\Phi(n,a)$ 中剩下的数，只会剩下 $2$ 种：

- $1$，**因为这个数筛不掉**。
- 所有大于 $n^{\frac{1}{2}}$ 的质数。

设 $S$ 为所有大于 $n^{\frac{1}{2}}$ 的质数个数。

那么 $\Phi(n,a) = 1+S$。

显然的，$\pi(n) = a+S$，也就是总质数个数等于小于 $n^{\frac{1}{2}}$ 的质数个数加大于 $n^{\frac{1}{2}}$ 的质数个数。

把 $S = \Phi(n,a)$ 套进去，可以得到 $\pi(n) = a + (\Phi(n,a)-1) = \Phi(n,a) + a - 1$。

这里要 $-1$ 是因为 $1$ 筛不掉。

由此，公式得证。
::::

# 思路

那有了 Legendre 公式之后，我们该怎么做呢。

观察公式发现，我们实际上只需要将 $\Phi(n,a)$ 求出来，就可以快速计算 $\pi(n)$ 了。

问题就转变为求 $\Phi(n,a)$。

设 $p_j$ 为第 $j$ 个质数。

假设我们要求 $\Phi(x,j)$。

显然的，它的取值和 $\Phi(x,j-1)$ 相关。

因此我们考虑如何转移。

先给出一个并不完整的公式：

$$
\Phi(x,j)=\Phi(x,j-1)-\text{剩下要筛去的数的个数}
$$

有了之后，问题就一目了然了：我们只需要把“剩下要筛去的数的个数”表示出来，就可以得到完整公式。

开始推导：

在 $[1,x]$ 中，能被 $p_j$ 整除的数的个数为 $\lfloor \frac{x}{p_j} \rfloor$ 个，但它里面可能有一些数已经被前 $j-1$ 个质数筛掉了，如果直接减的话我们会多扣一些数。

我们真正要减掉的，应该是这 $\lfloor \frac{x}{p_j} \rfloor$ 个数中，不能被前 $j-1$ 个质数整除的数的个数。

那么根据前文对 $\Phi$ 的定义，上面可以表示为 $\Phi(\lfloor \frac{x}{p_j} \rfloor,j-1)$。

将其带入原来的递推公式，我们可以得到：

$$
\Phi(x,j)=\Phi(x,j-1)-\Phi(\lfloor \frac{x}{p_j} \rfloor,j-1)
$$

这个就是 ML 最核心的公式。

但是到这里还没结束。

不加一些优化直接硬算的话，这就只是暴力递归。

那怎么优化呢？

我们有一个剪枝条件：如果递归到某一层时，发现 $p_j^2 \ge x$，那么 $\Phi(x,j)$ 就可以直接返回，不用继续递归。

为什么可以这么做呢：

根据前面证 Legendre 公式顺手证的定理，我们可以得知，如果存在一个合数 $m \le x$，那么它必然有一个质因子 $\le m^{\frac{1}{2}} \le x^{\frac{1}{2}} \le p_j$。

因此，这个质因子一定落在前 $j$ 个质数之间，由此可知 $m$ 已经被筛掉了，与“$\Phi(x,j)$ 中剩下的数”矛盾，因此，剩下的全是质数。

我们可以开一个前缀和数组 $g$，$g_x$ 表示 $[1,x]$ 中有多少质数。

当 $p_j^2 \ge x$ 时，直接返回 $\Phi(x,j)=g_x-j+1$ 即可。$-j$ 是要去掉前 $j$ 个质数，$+1$ 是要把 $1$ 给算上。

一个比较基础的 ML 原理就讲完了。

# 实现

先用线性筛预处理出 $n^{\frac{1}{2}}$ 的 $\pi(n)$（这里预处理得大一点也没有问题，注意时空限制就行），用一个二维数组 $f$ 来存储 $\Phi(n,a)$，第一维为 $n$，第二维为 $a$；$g$ 数组作用同上文。

然后实现一个 `calc` 函数，作用等同于上面的递推。

`ML` 函数就没啥好讲的了。

按这个代码写法的话复杂度大概是 $O(n^{\frac{2}{3}})$ 的，具体我也分析不出来。

代码实现，和 [@ケロシ](https://www.luogu.com.cn/user/511639) 老师的基本一样，各位也可以看他的。

```
#include<bits/stdc++.h>
#define IL inline
#define ll long long
#define ri register int
#define F(i,a,b) for(ri i=a;i<=b;i++)
#define FF(i,a,b) for(ri i=b;i>=a;i--)
#define u64 uint64_t
#define ull unsigned long long
#define i128 __int128
#define vec vector
#define vi vector<int>
#define vll vector<ll>
#define vb vector<bool>
#define prq priority_queue
#define pii pair<int,int>
#define pill pair<int,ll>
#define plli pair<ll,int>
#define um unordered_map
#define mii map<int,int>
#define us unordered_set
#define pb(x) push_back(x)
#define fi first
#define se second
#define fr() front()
#define bk() back()
#define beg() begin()
#define Fill(a,b) memset(a,b,sizeof(a))
using namespace std;
const int N=8e6+5,MI=5e5+5,MJ=65;
const ll inf=0x3f3f3f3f3f3f3f3fLL;
int f[MI+5][MJ+5],p[N/10],g[N],cnt;
ll n;
bool p2[N];
IL ll read(){
	ll k=0,f=1;
	char c=getchar_unlocked();
	while(c<'0'||c>'9'){
		if(c=='-') f=-1;
		c=getchar_unlocked();
	}
	while(c>='0'&&c<='9') k=k*10+c-'0',c=getchar_unlocked();
	return k*f;
}
IL void write(ll x){
	if(x<0) putchar('-'),x=-x;
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
IL void init(){
	Fill(p2,0);
	p2[0]=p2[1]=1,cnt=g[0]=0;
	F(i,2,N-1){
		if(!p2[i]) p[++cnt]=i;
		for(ri j=1;j<=cnt&&1LL*i*p[j]<N;j++){
			p2[i*p[j]]=1;
			if(i%p[j]==0) break;
		}
	} 
	F(i,1,N-1) g[i]=g[i-1]+(p2[i]?0:1);
    F(i,1,MI){
        f[i][0]=i;
        F(j,1,MJ){
            if(p[j]>i||j>cnt) f[i][j]=f[i][j-1];
            else f[i][j]=f[i][j-1]-f[i/p[j]][j-1];
        }
    }
}
IL ll calc(ll i,ll j){
    if(i<=0) return 0;  
    if(j<=0) return i;   
    if(i<=MI&&j<=MJ) return f[i][j]; 
    if(j>cnt||p[j]>i) return 1; 
    if(i<N&&1LL*p[j]*p[j]>=i) return g[i]-j+1; 
    return calc(i,j-1)-calc(i/p[j],j-1);
}
IL ll Meissel_Lehmer(ll n) {
    if(n<2) return 0;         
    if(n<N) return g[n];
    ll s=cbrtl(n),m=g[s];     
    ll res=(calc(n,m)-1)+m;
    for(m++;m<=cnt&&1LL*p[m]*p[m]<=n;m++) res-=Meissel_Lehmer(n/p[m])-(m-1);
    return res;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
    init();
	n=read();
	write(Meissel_Lehmer(n));
	return 0;
}
```
