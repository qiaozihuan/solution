**能做到的也只不过是静等缘分耗尽的那一天。**

来个详细点的排列组合题解。

不妨设 $x<y$，其余情况可以特判。

我们可以认为是 $y$ 不断向左跳它的前驱，但不能跨过 $>y$ 的数。如果设 $y$ 左侧第一个 $>y$ 的点为 $Y$，$x$ 左侧第一个 $x<v<y$ 的点为 $X$，若不存在则记为 $0$。可以发现 $y\to x$ 的条件是 $X=Y=0$ 或 $X<Y<x<y$。

枚举 $Y=i$，设钦定 $\le x$ 的共 $A$ 个，$\le y$ 的共 $B$ 个，无限制的共 $C$ 个。

- 若 $i=0$，则 $(A,B,C)=(x,y-x,n-y)$。
- 若 $i\ne 0$，则 $(A,B,C)=(x-i,y-x,n-y-i+1)$。注意这里还有一个钦定 $>y$ 的 $Y$，所以总数少了一个。

一种想法：可以考虑先放 $C$ 个数，然后插入 $B$ 个数，并记录此时 $y$ 前面实际有 $j$ 个数，然后插入 $A$ 个数，插入 $Y$，最后考虑内部的顺序。但是发现要枚举 $i,j$，非常复杂，需要用数学知识化简。

其实只要先合并 $A$ 和 $B$，然后插入 $Y$，然后插入 $C$，就不用枚举 $i$ 了。并注意到 $Y$ 实际上没有贡献任何系数，因为它在插入时必须放在最后。现在这两个式子可以写作统一形式：
$${A+B-1\choose B-1}{n\choose C}C!(A-1)!(B-1)!$$
:::info[Code]
```
for(int i=0;i<x;i++)
{
	int A=x-i,B=y-x,C=(i==0)?(n-y):(n-y+i-1);
	int cs=mul(choose(A+B-1,B-1),choose(n,C));
	int fa=mul(fact[C],mul(fact[A-1],fact[B-1]));
	add(ans,mul(cs,fa));
}
```
:::
这个式子乘出来就是
$$\dfrac{(A+B-1)!}{A!}\dfrac{n!}{(n-C)!}$$
对于 $i\ne 0$，是
$$\dfrac{n!}{(y-i+1)(y-i)(x-i)}$$
也就是求
$$\sum\left(\dfrac1{y-i}-\dfrac1{y-i+1}\right)\dfrac1{x-i}$$
令 $y'=y+1$，两者同构，所以就是求
$$\sum\dfrac1{y-i}\dfrac1{x-i}=\left(\dfrac1{y-i}-\dfrac1{x-i}\right)\dfrac1{x-y}$$
所以都是调和级数前缀和的形式。
如果记
$$H(l,r)=\sum_{l\le i\le r}\dfrac1i$$
则满足条件的答案为
$$\dfrac1{x-y}\bigl[H(y-x+1,y-1)-H(1,y-1)\bigr]-\dfrac1{x-y-1}\bigl[H(y-x,y)-H(1,y)\bigr]$$
对于 $i=0$，是
$$\dfrac{n!}{xy}$$
## 代码
:::info[Code]
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e6+1;
int MOD,fact[N],ifac[N],hs[N];
int mul(int x,int y){return (ll)x*y%MOD;}
void add(int& x,int y){x+=y;if(x>=MOD)x-=MOD;}
int _add(int x,int y){x+=y;if(x>=MOD)x-=MOD;return x;}
int sub(int x,int y){x-=y;if(x<0)x+=MOD;return x;}
int pw(int x,int y)
{
	int res=1;
	for(;y;y/=2,x=mul(x,x))if(y&1)res=mul(res,x);
	return res;
}
int inv(int x,int y){return mul(x,pw(y,MOD-2));}
int get_hs(int l,int r){return sub(hs[r],hs[l-1]);}
int choose(int x,int y){return mul(fact[x],mul(ifac[y],ifac[x-y]));}
void solve()
{
	int n,x,y;cin>>n>>x>>y;
	if(x>y)swap(x,y);
	if(x==y)return void(cout<<fact[n]<<'\n');
	int ans0=inv(1,mul(x,y));
	int ansA=x>1?inv(sub(get_hs(y-x+1,y-1),get_hs(1,x-1)),sub(x,y)):0;
	int ansB=x>1?inv(sub(get_hs(y-x+2,y),get_hs(1,x-1)),sub(x,y+1)):0;
	int ans=mul(fact[n],_add(sub(ansA,ansB),ans0));
	cout<<ans<<'\n';
}
void prepare()
{
	fact[0]=1;hs[0]=0;
	for(int i=1;i<N;i++)fact[i]=mul(fact[i-1],i);
	ifac[N-1]=pw(fact[N-1],MOD-2);
	for(int i=N-1;i>=1;i--)ifac[i-1]=mul(ifac[i],i);
	for(int i=1;i<N;i++)hs[i]=hs[i-1],add(hs[i],mul(fact[i-1],ifac[i]));
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int T;
	cin>>T>>MOD;
	prepare();
	while(T--)solve();
	return 0;
}
```
:::
## 复杂度
时间复杂度为 $O(N+T)$，其中 $N=5\times 10^6$，空间复杂度为 $O(N)$。
