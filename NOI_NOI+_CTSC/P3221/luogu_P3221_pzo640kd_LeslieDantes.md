## 前言
其他题解的方法和代码都看着又臭又长的，所以我尝试写一篇清晰简洁的题解。题意很简洁，就不重复了。

## 题解

首先我们可以用这几个信息刻画一个双十字：

- 竖轴的坐标。
- 两条横轴的坐标，至少差 $2$。
- 上横轴以上的竖轴长度 $u$。
- 下横轴以下的竖轴长度 $d$。
- 上横轴的半臂长度 $x$。
- 下横轴的半臂长度 $y$。

需要满足的条件：$u>0$，$d>0$，$x<y$。

观察上面的信息，不难注意到竖轴的坐标是最关键的信息，所以我们先**枚举竖轴的坐标**。如果再确定了两个横轴坐标的位置，我们可以直接考虑**其余四个变量能够延伸的最远位置**，设分别为 $u_0$，$d_0$，$x_0$，$y_0$。这些值都可以预处理得到。

首先 $u$ 和 $d$ 只要非负就一定合法，这会让数量乘上 $u_0d_0$。对于 $(x_0,y_0)$：

- 如果 $x_0\ge y_0$，则为 $1+2+\dots+y_0-1=\frac{y_0(y_0-1)}{2}$。（因为每个 $y$ 对应 $y-1$ 个 $x$。）
- 如果 $x_0 < y$，考虑跟上面一种情况相比要加上的值（因为多算了），为 $\frac{-y^2+(2x_0+1)y-x_0(x_0+1)}{2}$。

我们惊奇地发现这相当于**单点修改、求前缀和**的问题（相当于在 $1$ 和 $x_0$ 两处分界点修改式子的值），所以我们用**树状数组**来维护。

具体地，我们对当前枚举的竖轴从上到下扫，如果遇到 `0` 位置就清空树状数组（因为中间断了）。我们先把它下面的点当作下横轴更新答案，再修改当前点信息，这样就解决了上下横轴要隔开至少一行的要求。

树状数组每个点维护三个值 $a,b,c$，表示查询 $y$ 时的三项系数，即查询 $y$ 时答案为 $ay^2+by+c$。树状数组求和相当于对三项分别求和。单点修改时所有点还要乘上 $u_0$，更新答案时再乘以这个点的 $d_0$，这样就算上了 $u_0d_0$ 的贡献。

## 代码

细节：

- 因为题目中 $r,c\le 10^4$，$rc\le 2 \times 10^6$，所以可以用 `vector` 来存所有的数组，就不需要开 $10^8$ 的空间了。
- 因为所有计数都要除以 $2$，所以在最后输出答案的时候再乘以 $2$ 的逆元，可以减小常数。
- 把 $(a,b,c)$ 开成一个结构体，重载它的加法运算，这样可以使代码难度降低。但是记得**取模**。
- 我的代码中树状数组求前缀和时传的参数是 $y_0-1$，所以相应的公式也会略有变动，但是大家理解了思路就没有影响了。

```cpp
#include<iostream>
#include<vector>
#include<cstring>
using namespace std;
typedef long long ll;
const ll mod = 1e9 + 9;
int n , m , q;
vector<bool> p[10005];
vector<int> u[10005] , d[10005] , l[10005] , r[10005];
struct node
{
	ll a , b , c;
	void init()
	{
		a = b = c = 0;
	}
	node operator + (const node &y) const
	{
		return {(a + y.a) % mod , (b + y.b) % mod , (c + y.c) % mod};
	}
	node& operator += (const node &y)
	{
		return *this = *this + y;
	}
} bit[5005];
void init(vector<bool> vec[])
{
	for (int i = 0; i <= n; i++)
	{
		vec[i].resize(m + 1);
		for (int j = 0; j <= m; j++) vec[i][j] = true;
	}
}
void init(vector<int> vec[])
{
	for (int i = 0; i <= n + 1; i++)
	{
		vec[i].resize(m + 2);
		for (int j = 0; j <= m + 1; j++) vec[i][j] = -1;
	}
}
int lowbit(int x)
{
	return x & -x;
}
void assign(int x , node c)
{
	for (; x <= (m >> 1); x += lowbit(x)) bit[x] += c;
}
void insert(ll x , ll c)
{
	assign(1 , {c , c , 0});
	assign(x + 1 , {-c , c * ((x << 1) - 1) % mod , (-(x * x) % mod + x + mod) % mod * c % mod});
}
ll half(ll x)
{
	if (x & 1) x += mod;
	return x >> 1;
}
ll sum(int x)
{
	node ret; ret.init();
	for (int i = x; i; i -= lowbit(i)) ret += bit[i];
	return (ret.a * x % mod * x % mod + ret.b * x % mod + ret.c) % mod;
}
int main()
{
	scanf("%d%d%d" , &n , &m , &q);
	init(p) , init(u) , init(d) , init(l) , init(r);
	while (q --)
	{
		int x , y; scanf("%d%d" , &x , &y);
		p[x][y] = 0;
	}
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++)
			if (p[i][j]) u[i][j] = u[i - 1][j] + 1 , l[i][j] = l[i][j - 1] + 1;
	for (int i = n; i >= 1; i--)
		for (int j = m; j >= 1; j--)
			if (p[i][j]) d[i][j] = d[i + 1][j] + 1 , r[i][j] = r[i][j + 1] + 1;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++) l[i][j] = min(l[i][j] , r[i][j]);
	ll ans = 0;
	for (int j = 1; j <= m; j++)
	{
		memset(bit , 0 , sizeof(bit));
		for (int i = 2; i < n - 1; i++)
		{
			if (!p[i][j]) memset(bit , 0 , sizeof(bit));
			else if (u[i][j])
			{
				if (l[i + 1][j] >= 2 && d[i + 1][j])
					ans = (ans + sum(l[i + 1][j] - 1) * d[i + 1][j]) % mod;
				insert(l[i][j] , u[i][j]);
			}
		}
	}
	printf("%lld" , half(ans));
	return 0;
}

//夹带私货：强烈推荐大家看姜文导演的7部电影，部部都是经典，尤其是《让子弹飞》《太阳照常升起》和《一步之遥》直接封神！
```
