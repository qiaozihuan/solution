## 思路

手搓几个 $A,B$，暴力跑 $1 \le t \le 100$，输出所有的 $(x,y)$，能够发现其存在周期性，假设周期长度为 $C$，即 $t=0,1,\cdots,C-1$ 为一个周期，$C,C+1,C+2,\cdots,2C-1$ 又为一个周期，以此类推。

考虑 $A,B,C$ 的关系，由于 $t=0$ 时，$x=y=0$，可以找其他 $x=y=0$ 的时刻以确定 $C$：

1. 从 $y$ 入手：$B\mid C$，即 $C$ 是 $B$ 的倍数。
2. 从 $x$ 入手：由于有 $\lfloor\frac{t}{B}\rfloor$ 的存在，考虑将 $B$ 个时刻分为一组，不难发现当 $t=k\cdot B$ 时，$x=k\cdot (B+1)\bmod A$，因此只需要找到最小的正整数的 $k$ 使得 $x=0$，周期长度 $C=k$。在 $k\cdot (B+1)=\text{lcm}(B+1,A)$ 时 $k$ 最小：

$$
\begin{aligned}
k&=\frac{\text{lcm}(B+1,A)}{B+1}\\
&=\frac{A}{\gcd(B+1,A)}
\end{aligned}
$$

因此令 $C=\frac{A}{\gcd(B+1,A)}$ 即可。

最后把数字都映射到 $[0,C-1]$ 上，问题转化为一个多次区间覆盖，求被覆盖格子数的问题，直接 `set` 维护多个不相交区间即可。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
long long a,b;
__int128_t c=1;//循环节长度
struct Node{
	__int128_t l,r;
	friend bool operator <(const Node& a,const Node& b){
		return a.r<b.r;
	}
};//覆盖范围[0,c-1]
set<Node> st;
void print(__int128_t x){
	if(x==0){
		putchar('0');
		return;
	}
	if(x>=10) print(x/10);
	putchar(x%10+'0');
}
void insert(__int128_t l,__int128_t r){
	if(st.empty()){
		st.insert({l,r});
		return;
	}
	auto pl=st.lower_bound({l,l});
	auto pr=st.lower_bound({r,r});
	if(pr==st.end()||pr->l>r){
		if(pl==pr){
			st.insert({l,r});
			return;
		}
		else pr--;
	}
	Node t={min(l,pl->l),max(r,pr->r)};
	pr++;
	st.erase(pl,pr);
	st.insert(t);
}
int main(){
	scanf("%d %lld %lld",&n,&a,&b);
	c=a/__gcd((b+1)%a,a);
	c*=b;
	for(int i=1;i<=n;i++){
		long long l,r;
		scanf("%lld %lld",&l,&r);
		if(r-l+1>=c) insert(0,c-1);
		l%=c,r%=c;
		if(l<=r) insert(l,r);
		else{
			insert(l,c-1);
			insert(0,r);
		}
	}
	__int128_t ans=0;
	for(auto e:st){
		ans+=e.r-e.l+1;
	}
	print(ans);
	return 0;
}

```
