### 说句闲话

这是本人在赛场上除了第一题唯一 AC 的题目，我是废物。

### 题目来源

CSP-S 2023 第四题。

### 分析

两个二分（也可以只用一个）。

首先发现，如果 $x$ 天可以完成任务，那么比 $x$ 天更多一定也可以完成。

所以我们可以二分找到最小可以完成任务的 $x$。

我们继续发现，每棵树种得越早，长得越高，所以可以继续二分一个至少要种得时间，也可以求解一个简单的一元二次不等式。但是这题明显可以接受 $O(n \log n \log w)$ 的复杂度，所以我就又写了一个二分。注意直线斜率为正数，$0$ 和负数应当分开考虑，还有过程可能爆 ```long long```，应当使用 ```__int128```。

而计算函数就是一段直线和一段公差为 $1$ 的等差数列的和，很好计算。

然后这个问题就转化成了每个节点有一个最大访问顺序，其中最大访问顺序大于 $n$ 的视为 $n$，求能否访问按照题目的要求访问每个节点。

首先，可以发现：叶子节点**实际允许的**最大访问顺序就是它本身的最大访问顺序，非叶子节点的**实际允许的**最大访问顺序至少应该是所有儿子的**实际允许的**最大访问顺序减一，否则其儿子无法满足访问顺序的条件。

首先判掉根节点的最大访问顺序小于 $1$ 的情况。

然后，访问一定要可行。即 $\forall x \in [1,n],s_x \le x$，其中 $s_x$ 指**实际允许的**最大访问顺序小于等于 $x$ 的节点个数。容易发现如果满足这个条件，就一定能找到一组合法的访问顺序。

注意外层二分的下界为 $n$，上界为 $10^9$。

### 考场代码（不含文件输入输出）

```cpp
#include <bits/stdc++.h>
using namespace std;
template<typename T>inline void read(T &x)
{
	static int c,p;
	c = getchar(),p = 1,x = 0;
	while(c < 48||c > 57)
	{
		if(c == 45) p = -1;
		c = getchar();
	}
	while(48 <= c&&c <= 57)
	{
		x = (x<<3)+(x<<1)+(c^48);
		c = getchar();
	}
	x *= p;
}
template<typename T>inline void write(T x)
{
	static int c[40],len = 0;
	if(x < 0) putchar(45),x = -x;
	if(!x) putchar(48);
	while(x)
	{
		c[++len] = (x%10)^48;
		x /= 10;
	}
	while(len) putchar(c[len--]);
}
#define F(i,a,b) for(register int i = a;i <= b;++i)
#define D(i,a,b) for(register int i = a;i >= b;--i)
#define ull unsigned long long
#define ll long long
#define pii pair<int,int>
#define fi first
#define se second
#define N 100010
constexpr __int128 I = 1;
int head[N],nxt[N<<1],to[N<<1],cnt = 0;
inline void add(int u,int v)
{
	nxt[++cnt] = head[u];
	head[u] = cnt;
	to[cnt] = v;
}
int n,d[N],s[N],f[N],dep[N],arr[N],m = 0,top;
ll a[N],b[N],c[N],B,C,lim;
void dfs(int u,int fa)
{
	dep[u] = dep[fa] + 1,f[u] = fa;
	for(register int i = head[u];i;i = nxt[i])
	{
		int v = to[i];
		if(v == fa) continue;
		dfs(v,u);
	}
	arr[++m] = u;
}
inline bool fun(int x)
{
	if(I*C*top+B >= 1) return I*B*(top-x+1) + I*C*(x+top)*(top-x+1)/2 >= lim;
	if(I*C*x+B >= 1) 
	{
		int t = (B-1)/(-C);
		return I*B*(t-x+1) + I*C*(x+t)*(t-x+1)/2+(top-t) >= lim;
	}
	return top-x+1 >= lim;
}
bool check(int x)
{
	F(i,1,n)
	{
		if(!c[i]) 
		{
			d[i] = x - (a[i] - 1) / max(b[i],1ll);
			d[i] = min(d[i],n);
			if(d[i] < dep[i]) return 0;
			continue;
		}
		top = x,B = b[i],C = c[i],lim = a[i];
		if(!fun(dep[i])) return 0;
		if(fun(n)) 
		{
			d[i] = n;
			continue;
		}
		int l = dep[i],r = n,mid;
		while(l <= r)
		{
			mid = (l + r) >> 1;
			if(fun(mid)) l = mid + 1;
			else r = mid - 1;
		} 
		d[i] = r;
	}
	F(i,1,n) 
		if(f[arr[i]])
			d[f[arr[i]]] = min(d[f[arr[i]]],d[arr[i]] - 1);
	if(d[1] < 1) return 0;
	memset(s,0,(n+5)<<2);
	F(i,1,n) ++s[d[i]];
	F(i,1,n) 
	{
		s[i] += s[i-1];
		if(s[i] > i) return 0;
	}
	return 1;
}
int main()
{
	read(n);
	F(i,1,n) read(a[i]),read(b[i]),read(c[i]);
	F(i,1,n-1)
	{
		int u,v;
		read(u),read(v);
		add(u,v);
		add(v,u);
	}
	dfs(1,0);
	int l = n,r = 1e9,mid;
	while(l <= r)
	{
		mid = (l + r) >> 1;
		if(check(mid)) r = mid - 1;
		else l = mid + 1;
	}
	write(l);
	return 0;
}
```
