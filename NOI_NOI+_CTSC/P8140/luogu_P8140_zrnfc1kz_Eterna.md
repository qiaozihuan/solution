对于答案为 $k$ 的一组解，它一定为 $10^k x+\underbrace{dd \dots dd}_{k 个 d}$ 的形式。

对于一个解合法若不考虑 $a$ 的限制，条件为 $10^k x+\underbrace{dd \dots dd}_{k 个 d} \equiv 0 \pmod{b} $。

设 $10^k x+\underbrace{dd \dots dd}_{k 个 d}=p\times b$，其中 $p$ 未知。有 $10^k x -pb = -\underbrace{dd \dots dd}_{k 个 d}$，是一个 exgcd 的形式。

预处理 $\displaystyle \underbrace{dd \dots dd}_{k 个 d}\bmod b$，和 $10^k\bmod b$ 跑出最小的 $x$。

从到小枚举 $k$，然后将 $10^k x+\underbrace{dd \dots dd}_{k 个 d}$ 与 $a$ 比较大小即可。比较大小可以直接将 $x$ 后面拼 $k$ 个 $d$ 与 $a$ 继续字符串比较。




```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=10005;
int b,d,p[N],pd[N];string a;
inline bool check(string t)
{
	if(a.size()!=t.size())return t.size()<a.size();
	int n=a.size();
	for(int i=0;i<n;i++)if(a[i]!=t[i])return t[i]<a[i];
	return 1;
}
inline void exgcd(int A,int B,int &x,int &y)
{
	if(!B)return x=1,y=0,void();
	exgcd(B,A%B,y,x),y-=A/B*x;
}
inline void find(int a,int b,int &x,int c)
{
	c=(c%b+b)%b;
	int X,Y,gcd=__gcd(a,b),H=b/gcd;
	if(c%gcd)return x=-1,void();
	exgcd(a,b,X,Y),x=(X*c/gcd%H+H)%H,x+=(!x&&!d)*H;
}
inline bool chk(int x)
{
	int X;
	find(p[x],b,X,-pd[x]);
	if(X==-1)return 0;
	string t=X?to_string(X):"";
	for(int i=1;i<=x;i++)t=t+char(d+'0');
	return check(t);
}
signed main()
{
	cin>>b>>d>>a;p[0]=1;
	for(int i=1;i<=a.size();i++)p[i]=p[i-1]*10%b,pd[i]=(pd[i-1]*10+d)%b;
	for(int i=a.size();i>=0;i--)if(chk(i)){cout<<i<<'\n';return 0;}
	return 0;
}
```
