update:2026.6.16 感谢 YuHuiQwQ 指出错误

挺好的一道整数三分。

根据题目要求，操作后的数列中只有不多于两种数。一种数的情况可以归入两种数，不作讨论。设这两种分别为 $x,y(x<y)$。

我们要做的事就很明显了：先排序，枚举一个分界点，将分界点前的数跟分界点后的数分别推平为 $x,y$，计算推平的代价并选出最小值。

推平的代价很好计算。预处理出 $a_i$ 的前缀和 $pre_i$，假设我们要将 $[l,r]$ 推平为 $x$，二分出一个点 $pos$，使 $\forall i<pos,a_i<x$，则推平的代价为 
$$g(l,r,x)=(pos-l)x-pre_{pos-1}-pre_{l-1}+pre_r-pre_{pos-1}-(r-pos+1)x$$

现在的问题是如何选取合适的 $x$ 和 $y$。考虑函数
$$y=\sum_{i=1}^n |x-a_i|$$
它是下凸函数，图像由若干段一次函数拼接而成，如下图

![](https://cdn.luogu.com.cn/upload/image_hosting/lijk7s2s.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

注意到当 $x$ 取 $\{a\}$ 的中位数时，$y$ 有最小值，证明如下：
由不等式 
> $|x-a|+|x-b|\ge b-a(a<b)$，当且仅当 $x\in[a,b]$ 时等号成立

可知 $y$ 取最小值时不等式组 
$$\begin{array}
|x-a_1|+|x-a_n|\ge a_n-a_1\\
|x-a_2|+|x-a_{n-1}|\ge a_{n-1}-a_2\\
\cdots
\end{array}$$

等号同时成立，即
$$\begin{cases}
x=a_{\frac{n+1}{2}},n为奇数 \\
x\in[a_{\frac{n}{2}},a_{\frac{n}{2}+1}],n为偶数
\end{cases}$$
也就是 $x$ 取 $\{a\}$ 的中位数时 $f(x)$ 取最小值。

设推平的分界点为 $pos$，按照这个结论，我们不妨令 $x$ 为 $[1,pos]$ 的中位数，$y$ 为 $[pos+1,n]$ 的中位数，对 $x$ 与 $y$ 的关系进行分讨：
1. 若 $x$ 为等腰三角形的底边：
	 $x$ 与 $y$ 间没有任何约束条件，数列中有且仅有一个 $x$，令 $x=a_1,y=a_{\frac{n-1}{2}+1}$，计算将 $[2,n]$ 推平为 $y$ 的代价即可。
2. 若 $x$ 为等腰三角形的腰：
	此时需要满足 $2x>y$，若 $x$ 与 $y$ 已经满足该条件，则直接计算答案；若不满足，则意味着我们需要对 $x,y$ 进行调整。

    同时对 $x,y$ 调整较为麻烦，由于只调整 $x$ 与只调整 $y$ 是等价的，考虑只调整 $x$。

   将 $x$ 向右调整为 $x'$。调整的过程中存在调整后仍不满足条件的情况，此时可以将 $y$ 向左调整，即 $y'=2x'-1$。

   统一一下，则有 $y'=\min(y,2x'-1)$。
	调整后的代价为 $f(x)=g(1,pos,x')+g(pos+1,n,y')$，由上文可知，该函数是下凸的，所以可以用三分解决调整的过程。

## _**Code**_
```cpp
#include<bits/stdc++.h>
namespace solve{
	#define ll long long
	inline ll read(){
		ll x=0,t=1;
		char a;
		while(!isdigit(a=getchar()))t=a=='-'?-1:t;
		do{x=(x<<3)+(x<<1)+(a^48);}while(isdigit(a=getchar()));
		return x*t;
	}
	inline void write(ll x){
		if(x<0)putchar('-'),x=-x;
		if(x>9)write(x/10);
		putchar(x%10+48);
	}
	const ll N=1e6+5,mod=998244353,LEN=450;
	int n,m;
	ll a[N],pre[N],ans=1e18;
	inline ll calc(int l,int r,ll x){
		int pos=std::upper_bound(a+l,a+r+1,x)-a;
		return (pos-l)*x-(pre[pos-1]-pre[l-1])+pre[r]-pre[pos-1]-(r-pos+1)*x;
	}
	inline ll f(int pos,ll x,ll y){
		ll ans=1e18,l=x,r=y;
		while(r-l>=114){
			ll lmid=l+(r-l)/3,rmid=r-(r-l)/3,lans=calc(1,pos,lmid)+calc(pos+1,n,std::min(y,(lmid<<1ll)-1)),
			rans=calc(1,pos,rmid)+calc(pos+1,n,std::min(y,(rmid<<1ll)-1));
			lans>rans?l=lmid:r=rmid;
		}
		for(ll i=l;i<=r;i++)ans=std::min(ans,calc(1,pos,i)+calc(pos+1,n,std::min(y,(i<<1ll)-1)));
		return ans;
	}
	inline void main(){
		n=read();
		for(int i=1;i<=n;i++)a[i]=read();
		std::sort(a+1,a+n+1);
		for(int i=1;i<=n;i++)pre[i]=pre[i-1]+a[i];
		for(int i=1;i<=n;i++){
			ll x=a[(i>>1)+1],y=a[i+(n-i+1>>1)];
			//std::cout << (i>>1)+1 << ' ' << x << ' ' << (n-i+1>>1)+i << ' ' << y << '\n';
			if((x<<1ll)>y)ans=std::min(ans,calc(1,i,x)+calc(i+1,n,y));
			else ans=std::min(ans,f(i,x,y));
		}
		ans=std::min(ans,std::min(calc(2,n,a[2+(n-1>>1)]),calc(2,n,a[1+(n-1>>1)])));
		write(ans);
	}
}
int main(){return solve::main(),0;}

```
