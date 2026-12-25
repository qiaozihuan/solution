## 题意

给定质数 $P$ 和它的一个原根 $g$，$Q$ 次询问每次给定 $n$ 求最小的非负整数 $x$ 满足 $g^x\equiv n\pmod P$，也就是 https://www.luogu.com.cn/problem/P3846 但是批量求 $Q$ 个数的离散对数。

$1\le g,n<P\le 10^9+7$，$Q\le 5\times 10^5$。

## 题解

> ### 朴素 BSGS
>
> 对于方程 $a^x\equiv b\pmod P$ 其中 $P$ 是质数，首先注意到一定有 $x<\varphi(P)$ 的解。取块长 $B$，令 $x\equiv pB+q\pmod{\varphi(P)}$ 满足 $0\le q<B$，那么相当于解：
> $$
> \begin{aligned}a^{pB}\cdot a^q&\equiv b\pmod P\\\frac{a^q}b&\equiv a^{-pB}\pmod P\end{aligned}
> $$
> 于是我们枚举 $p$ 计算得到 $O\left(\frac PB\right)$ 个 $(a^{-B})^p$，将它们插入哈希表中；解方程时枚举 $q$ 并计算 $a^q\cdot b^{-1}$，检查这个值是否在哈希表中，若有则取出对应的 $p$ 就能算出答案 $x=pB+q$。设要求解 $Q$ 个 $b$，复杂度是：
> $$
> O(P/B+QB+Q\log Q)
> $$
> 里面的 $\log$ 是求逆元的复杂度。对于这题，取 $B=\frac{\sqrt P}{\sqrt Q}$ 就可以得到 $O(\sqrt{PQ}+Q\log Q)$ 的不太好过的复杂度。

~~由于这是模板题所以就直接抛开思路讲做法了。~~

为了方便我们记 $n$ 的离散对数为 $\log_g n\pmod {\varphi(P)}$。首先考虑预处理出 $\log_g1\sim \log_g\lfloor\sqrt P\rfloor$ 的值，直接做的话可以用上面的做法 $O(P^{\frac 34}+\sqrt P\log\sqrt P)$ 解决；但是由于我们要求解的离散对数的值域是连续的（$1\sim\lfloor\sqrt P\rfloor$），而离散对数有和实数域上的对数函数一样的性质：
$$
\log_gab\equiv(\log_ga)+(\log_gb)\pmod{\varphi(P)}
$$
记 $V=\lfloor\sqrt P\rfloor$，这说明在求 $\log_gn,n\le V$ 的时候，可以将 $n$ 质因数分解，然后只取质数的离散对数值就能得到 $\log_gn$。令 $\pi(n)$ 表示 $2\sim n$ 中质数的数量，那么询问数量就可以被缩减到 $O(\pi(V))=O\left(\frac{V}{\log V}\right)$。

这个预处理有什么用呢？考虑对于 ${\color{red}V}<n<P$ 计算 $\log_gn$，尝试使用上面提到的性质，对模数 $P$ 动手。接下来将会给出两种递归式子，保证问题规模至少缩小一半。

### 第一个式子

令：
$$
p=\lfloor P/n\rfloor,q=P\bmod n
$$
那么 $P=pn+q$，也即 $n\equiv(-q)\cdot p^{-1}\pmod P$。带回 $\log_g n$ 得到：
$$
\begin{aligned}\log_gn&\equiv \log_g (-q)p^{-1}\\&\equiv\left(\log_g-q\right)-\left(\log_g p\right)\pmod {\varphi(P)}\end{aligned}
$$
因为 $n>V$ 所以 $p\le V$，$\log_g p$ 可以直接查表；现在问题就在怎么算 $\log_g-q$ 上。注意到 $-q\equiv(P-1)\cdot q\pmod P$，因此 $\log_g-q\equiv(\log_gP-1)+(\log_gq)\pmod{\varphi(P)}$。对于 $\log_gP-1$ 可以预处理或推导一下得到其值恰好是 $\frac{P-1}2$。

> #### 欸这里的 $q$ 已经缩小到更小的规模了，此时直接开始递归计算是不是就可以了呀？
>
> 对于递归次数，等价于：对于 $n,P$，不断执行 $n\gets P\bmod n$ 直到 $n\le\sqrt P$，求递归次数的复杂度。**这仍然是 Open Problem**，最新的结论是复杂度大概在 $O(P^{1/3})$ 左右；但是经过实践这么跑跑得挺快的，有点像对数复杂度。还是谨慎使用吧。

### 第二个式子

$p,q$ 的意义仍然不变，但是考虑 $P=(p+1)n-(n-q)$，得到 $n\equiv(n-q)\cdot(p+1)^{-1}\pmod P$，于是：
$$
\log_gn\equiv\log_g(n-q)-\log_g(p+1)\pmod{\varphi(P)}
$$
$\log_g(p+1)$ 仍然可以查表。

有了上面两个式子，可以分别把问题缩小到 $q$ 和 $n-q$ 的规模；而 $\min(q,n-q)\le n/2$，因此选择递归规模更小的式子进行递归，就可以在 $O(\log P)$ 的时间复杂度内得到 $\log_gn$。总时间复杂度：
$$
\mathcal O\left(\frac{P^{\frac 34}}{\log^{\frac 12}P}+Q\log P\right)
$$
实现中要把 $V$ 取得比 $\sqrt P$ 稍大一点，保证 $p$ 能查到表。

```cpp
// 以 P=1e9+7,g=5 为例的模板

const int P=1e9+7,g=5,V=31642;
namespace ModOptions_Plus{
	template<typename T>inline T add(T x){return x;}
	template<typename T,typename...Args>inline T add(T x,Args...args){return(x+=add(args...))>=P?x-P:x;}
	inline void addto(int&x,int y){if((x+=y)>=P)x-=P;}
	template<typename T>inline T mul(T x){return x;}
	template<typename T,typename...Args>inline T mul(T x,Args...args){return 1ll*x*mul(args...)%P;}
	inline void multo(int&x,int y){x=1ll*x*y%P;}
	template<typename T>inline int qp(int x,T y){
		int res=1;for(;y;y>>=1,multo(x,x))
			if(y&1)multo(res,x);
		return res;
	}template<typename T,typename...Args>inline T divv(T x,Args...args){return 1ll*x*qp(mul(args...),P-2)%P;} 
	inline void divto(int&x,int y){x=divv(x,y);} 
	template<typename T,typename...Args>inline T sub(T x,Args...args){return(x=x+P-add(args...))>=P?x-P:x;}
	inline void subto(int&x,int y){if((x=x+P-y)>=P)x-=P;}
}using namespace ModOptions_Plus;
inline int phi_add(int a,int b){return (a+=b)>=P-1?a-P+1:a;}
inline int phi_sub(int a,int b){return (a=a+P-1-b)>=P-1?a-P+1:a;}
inline int phi_mul(int a,int b){return 1ll*a*b%(P-1);}
inline int phi_qp(int x,int y){
	int res=1;for(;y;y>>=1,x=phi_mul(x,x))if(y&1)res=phi_mul(res,x);
	return res;
}
const int maxv=V+5,B=542,a0=868739084; // a0 表示 g 的 -B 次方
int tab[maxv],prm[maxv>>2],pcnt;bool np[maxv];gp_hash_table<int,int>hsh;
inline int pre_logG(int n){
	int coe=divv(1,n);
	for(int q=0,a=1;q<B;q++,multo(a,g))if(hsh.find(mul(a,coe))!=hsh.end())return hsh[mul(a,coe)]*B+q;
	assert(0);return 114514;
}inline void init(){
	for(int cur=0,p=0,a=1;cur<P-1;cur+=B,p++,multo(a,a0))hsh[a]=p;
	tab[1]=0;for(int i=2;i<=V;i++){
		!np[i]&&(tab[i]=pre_logG(i),prm[++pcnt]=i);
		for(int j=1;j<=pcnt&&i*prm[j]<=V;j++){
			np[i*prm[j]]=1,tab[i*prm[j]]=phi_add(tab[i],tab[prm[j]]);
			if(i%prm[j]==0)break;
		}
	}
}inline int logG(int n){
	int res=0;while(n>V){
		int p=P/n,q=P%n;
		q<=n-q?(res=phi_add(res,phi_sub(P-1>>1,tab[p])),n=q):(res=phi_sub(res,tab[p+1]),n-=q);
	}return phi_add(res,tab[n]);
}
```
