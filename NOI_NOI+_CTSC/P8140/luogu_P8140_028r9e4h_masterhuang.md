推销[博客](https://www.cnblogs.com/HaHeHyt/p/17773631.html)，第 $17$ 篇！

目前最优复杂度题解。

显然答案具有可二分性。现在考虑判断 $k$ 是否满足条件。

令 $A=10^k,c=d\times\dfrac{10^k-1}{9}$，则我们需要找到最小的非负整数 $x$ 使得 $Ax+c\equiv 0\pmod b$。

这显然是可以通过 **exgcd** $O(\log b)$ 求解的，具体细节看代码。

**注意**：当 $d=0$ 且解出 $x=0$ 时，需要把 $x$ 加到最小正整数。

然后考虑最终数 $\le a$ 的条件，只需 $Ax+c\le a$，把 $Ax+c$ 表示为字符串，进行 $O(len)$ 比较即可。

瓶颈在于二分加比较，复杂度 $O(len\log len)$。

---

注意到二分不同值时比较的不同位只有 $\lg b$ 级别，即前几位是解出来的 $x$，后面大多数为都是 $d$，于是存在 $O(len)$ 预处理 $O(\lg b)$ 比较的做法。留作思考（我懒得写了）。

于是最优复杂度可以看作 $O(len)$，于是可以加强到 $a=10^{10^7},b=10^9$ 这样。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define fr(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
using namespace std;
const int N=1e4+5;
int b,d;LL x,y;string a;
inline int ksm(int x,int p,const int mod){int s=1;for(;p;(p&1)&&(s=1ll*s*x%mod),x=1ll*x*x%mod,p>>=1);return s;}
void exgcd(int a,int b,LL &x,LL &y)
{
	if(!b) return x=1,y=0,void();
	exgcd(b,a%b,x,y);LL t=x-(a/b)*y;x=y;y=t;
}
inline int eq(int a,int b,int c)
{
	int t=__gcd(a,b);if(c%t) return -1;
	exgcd(a,b,x,y);b/=t;x=(x%b+b)*(c/t)%b;return (!x&&!d)?b:x;
}//exgcd 求解最小解，注意最小解要对 b/gcd 取模，而不是对 b 取模，注意 d=0 的 Corner Case
inline int pw(int k,const int mod){return ((ksm(10,k,9*mod)-1+9*mod)/9)%mod;}//求 c 的小手段
inline bool cmp(string b,string a){if(b.size()^a.size()) return b.size()<a.size();return b<=a;}//O(len) 比较
inline bool chk(int k)
{
	int a=ksm(10,k,b),c=1ll*(b-d)*pw(k,b)%b,t=eq(a,b,c);
	if(t==-1) return 0;string s=t?to_string(t):"";
	while(k--) s+=(d+'0');return cmp(s,::a);
}//二分判断答案，要注意同余方程无解的情况
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>b>>d>>a;
	int l=1,r=a.size(),mid,ans=0;
	while(l<=r) mid=(l+r)>>1,(chk(mid))?(ans=mid,l=mid+1):r=mid-1;
	return cout<<ans,0;
}
```
