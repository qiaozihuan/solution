### 题目传送门

[P6740](https://www.luogu.com.cn/problem/P6740)

### 分析

一道小清新数位分治题目。

我们有 $K$ 个数字，可以转化为 $K$ 个限制，每一个限制可以用一个 $10$ 位的 bitset 存储。

发现，当 $K \le 10^5$ 时，$N = 102345678900000$ 一定能满足要求，故如果答案大于 $102345678900000$ 一定不是最优解，所以可以直接剔除超过 $16$ 位的答案。

我们从低位到高位枚举，对当前限制已经满足的，直接去掉即可。再把前面位都相同的归为一类，此时，规模从宏观上缩小到原来的 $\frac{1}{10}$。

最后考虑在只有一个限制的时候怎么做，就是前面的数必须包含集合中的数。为了保证答案最小化，容易想到要将集合中的数排序，但还要考虑 $0$。当然，如果中只有一个 $0$，就不得不在前面凭空加上一个 $1$；如果还有别的数字，就把 $0$ 插入到第二位。

这样还有一个问题，虽然前导零对答案本身的计算并不影响，但它会去掉 $0$ 的限制导致错误。所以我们要加一个布尔变量，表示是否有前导零，同时判断是否可以直接结束。

时间复杂度为 $O(K \lg{K})$。

### 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
template<typename T>inline void read(register T &x)
{
	register T p = 1;
	x = 0;
	char c = getchar();
	while(c < '0'||c > '9')
	{
		if(c == '-') p = -p;
		c = getchar();
	}
	while('0' <= c&&c <= '9')
	{
		x = (x<<3)+(x<<1)+(c^48);
		c = getchar();
	}
	x *= p;
}
template<typename T>inline void write(register T x)
{
	if(x < 0) putchar('-'),x = -x;
	if(x > 9) write(x/10);
	putchar(x%10+48);
}
#define D(i,a,b) for(register int i=a;i>=b;--i)
#define F(i,a,b) for(register int i=a;i<=b;++i)
#define ll long long
#define pii pair<int,int>
#define N 100010
ll pw[20];
int n;
vector<bitset<10> > t; 
ll solve(int p,vector<bitset<10> > now,bool b)
{
	if(p > 16) return 1e18;
	if(p&&!b)
	{
		bool flag = 1;
		F(j,0,(int)now.size() - 1)
			F(i,0,9)
			{
				if(!now[j][i]) continue;
				int x = j;
				bool f = 1;
				while(x) 
				{
					if(x % 10 == i) 
					{
						f = 0;
						break;
					}
					x /= 10;
				}
				if(f == 1) 
				{
					flag = 0;
					break;
				}
			}
		if(flag) return 0ll;
	}
	if(now.size() == 1)
	{
		bitset<10> lim = now[0];
		if(p + lim.size() > 16) return 1e18;
		ll ret = 0;
		F(i,1,9)
			if(lim[i])
			{
				if(lim[0]) ret = i * 10,lim[0] = 0;
				else ret = ret * 10 + i;
			}
		if(lim[0]) ret = 10;
		if(b&&!ret) ret = 1;
		return ret * pw[p];
	}
	ll ans = 1e18;
	F(i,0,9)
	{
		t.clear();
		bitset<10> tp = 0;
		F(j,0,(int)now.size()-1)
		{
			bitset<10> lim = now[j];
			if(lim[(i+j)%10]) lim[(i+j)%10] = 0;
			tp |= lim;	
			if((i+j)%10 == 9||j == (int)now.size()-1) 
			{
				t.push_back(tp);
				tp = 0;
			}
		} 
		ans = min(ans,pw[p] * i + solve(p+1,t,(i == 0)));
	}
	return ans;
}
int main()
{
	pw[0] = 1;
	F(i,1,16) pw[i] = pw[i-1] * 10;
	read(n);
	F(i,1,n) 
	{
		int x;
		read(x);
		t.push_back(1<<x);	
	}	
	write(solve(0,t,0));  
	return 0;
}
```
