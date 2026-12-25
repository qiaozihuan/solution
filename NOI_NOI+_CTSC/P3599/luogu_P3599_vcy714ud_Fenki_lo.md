# [P3599 Koishi Loves Construction](https://www.luogu.com.cn/problem/P3599)
> 给定 $n$，并有两种类型的任务，分别为：
> - 求是否有一种构造 $[1,n]$ 排列的方案使得任意位置的前缀和在模 $n$ 意义下互不相同。
> - 求是否有一种构造 $[1,n]$ 排列的方案使得任意位置的前缀积在模 $n$ 意义下互不相同。
> $1\le n\le 10^5$。

## 第一类

由于 $n\equiv 0\pmod n$，所以 $n$ 一定要放在最前面。这也意味着在接下来的任意前缀和中不能有模 $n$ 为 $0$ 的情况。

显然，剩下的 $n-1$ 的数的和为 $\frac{n(n-1)}{2}$。当 $n$ 为奇数时，$2\mid n-1$，此时 $\frac{n(n-1)}{2}$ 一定是 $n$ 的倍数，即 $\frac{n(n-1)}{2}\equiv 0\pmod n$，因此不论如何安排，最后一位前缀和的取模结果一定是 $0$，无解。

当然需要特判一下 $1$ 的情况。

然后考虑对于 $n$ 为偶数的构造。对于剩下的 $[1,n-1]$，不难得到我们只需先放入 $n-1$，在放入 $2$，在放入 $n-3$，再放入 $4$……以此类推，最终我们的取模结果会以 $n-1,1,n-2,2,n-3\dots$ 出现。

例如 $n=8$，我们可以得到一个 $\{8,7,2,5,4,3,6,1\}$ 的合法构造。

## 第二类
依旧从 $n$ 考虑。如果乘上 $n$ 后，无论后面再选择什么数相乘，都一定是 $n$ 的倍数，因此 $n$ 一定放在最后面。

同理，现在位置 $[1,n-1]$ 的前缀积都不能是 $n$ 的倍数。

然后我们发现，若一个 $n$ 为合数，它一定能够从 $[1,n-1]$ 中找到其两个对应的因数相乘后为 $n$。例如 $24$，我们可以找到 $3,8$ 或 $4,6$。若是质数的平方，我们可以找到这个质数与其 $2$ 倍，相乘后是 $n$ 的倍数。如 $49=7\times 7$，我们就可以找 $7$ 和 $14$。

因此，除了 $4$ 以外的所有合数都没有合法构造方案。

$4$ 我们可以构造 $\{1,3,2,4\}$。这个比较特殊。

对于 $n$ 为质数的情况，首先 $1$ 一定要放在第一位。这个显然。

其次对于 $[2,n-1]$ 的位置，我们考虑让第 $i$ 个位置余数为 $i$。设第 $i$ 个位置填的数为 $t_i$，那么它应该满足 $(i-1)\times t_i\equiv i\pmod n$。

最显然地，令 $t_i\equiv\frac{i}{i-1}\pmod n$ 即可。

> 证明：$n$ 为质数时对于 $i\in[2,n-1]$，$t_i$ 互不相同。
>
> 考虑反证法。
>
> 假设存在 $i\ne j$ 且 $i,j\in[2,n-1]$ 且满足 $t_i\equiv t_j\pmod n$，那么我们有
> $$\begin{aligned}
> \frac{i}{i-1} &\equiv \frac{j}{j-1}\pmod n\\
> \frac{i}{i-1}\times(i-1)\times(j-1) &\equiv \frac{j}{j-1}\times (i-1)\times (j-1)\pmod n\\
> i\times(j-1) &\equiv j\times(i-1)\pmod n\\
> ij-i &\equiv ji-j\pmod n\\
> -i &\equiv -j\pmod n\\
> i &\equiv j\pmod n 
> \end{aligned}$$
>
> 由于 $i,j$ 限制了范围，因此这种情况下只有可能 $i=j$，矛盾。
## 代码
```cpp
#include<bits/stdc++.h>
#pragma GCC ("-Wl,--stack=268435456")
#pragma GCC ("-std=c++14")
#define ll long long
using namespace std;
template<typename T> inline void read(T &x){
	T w=1;
	x=0;
	char c=getchar();
	while(!isdigit(c)){
		if(c=='-') w=-1;
		c=getchar();
	}
	while(isdigit(c)) x=(x<<1)+(x<<3)+(c^48),c=getchar();
	x=x*w;
}
template<typename T> inline void write(T x){
	if(x<0) putchar('-'),x=(~x)+1;
	if(x>9) write(x/10);
	putchar(x%10^48);
}
const ll N=1e6+90;
ll n,type;
void exgcd(ll a,ll b,ll &x,ll &y){
	if(b==0){
		x=1,y=0;
		return ;
	}
	ll q=a/b,r=a%b;
	exgcd(b,r,y,x);
	y-=q*x; 
} 
void solve1(){
	if(n%2&&n!=1){
		putchar('0'),putchar('\n');
		return ;
	}
	putchar('2'),putchar(' ');
	write(n),putchar(' ');
	for(int i=n-1,j=2;i>=0,j<n;i-=2,j+=2) write(i),putchar(' '),write(j),putchar(' ');
	if(n!=1) putchar('1');
	putchar('\n');
}
void solve2(){
	bool fl=1;
	for(int i=2;i*i<=n;i++){
		if(n%i==0){
			fl=0;
			break;
		}
	}
	if(!fl&&n!=4){
		putchar('0');
		putchar('\n');
		return ;
	}
	putchar('2'),putchar(' ');
	if(n==1){
		putchar('1');
		putchar('\n');
		return ;
	}
	if(n==4){
		putchar('1'),putchar(' ');
		putchar('3'),putchar(' ');
		putchar('2'),putchar(' ');
		putchar('4'),putchar('\n');
		return ;
	}//剩下的都是纯质数 
	putchar('1'),putchar(' ');
	for(int i=2;i<n;i++){
		ll x,y;
		exgcd(i-1,n,x,y);
		write(i%n*(x+n)%n),putchar(' ');
	}
	write(n),putchar('\n');
//	ll x,y;
//	exgcd(5,n,x,y);
//	cout<<(x+n)%n<<"\n";
} 	
int main(){
//	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T;
	read(type),read(T);
	while(T--){
		read(n);
		if(type==1) solve1();
		else solve2();
	}
	return 0;
}
/*
a*b = a(mod n)
b=1 (mod n)
*/
```
