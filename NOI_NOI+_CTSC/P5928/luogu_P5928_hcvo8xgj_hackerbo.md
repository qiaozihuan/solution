# 题意简化
本人比较菜，不知道半平面是什么东西，题意不就是有 $n$ 个方案，$p$ 本书，然后给你几个参数，让你自己算每个方案包含哪几本书，再求出读完所有书所需价值的最小值吗？

看到 $n,p\leq100$，有机会进行模拟退火，思路比较简单，主要是优化。

先预处理出来个每阅读方案能读哪几本书，注意 $a\cdot x + b\cdot y$ 可达 $2\times10^{12}$，要开 `long long`。如果有一本书没有任何一个方案包含它，那么无论如何都无法读完，直接输出 $-1$。

然后开一瓶 $19937$ 年的茅台。

# `calc()` 优化
一个 $01$ 串 `b[i]` 表示方案 $i$ 是否被选。
如果是枚举一遍选了哪个方案，然后再枚举已经选择的方案所包含的书籍，时间复杂度大约是 $O\big(np\big)$，而每次退火要调用成千上万次 `calc()`，所以考虑优化。

为了降低 `calc()` 的时间复杂度，我们可以用位运算，不再枚举每个方案包含的书籍，用一个二进制数的第 $i$ 位来存储该方案是否包含了第 $i$ 本书。

但是问题来了，$n,p\leq100$，$2^{100}$ 会爆 `long long` 怎么办？

`STL` 中有一个叫 `bitset` 的容器，`bitset` 是一串二进制数，常数很小，为 $\frac{1}{w}$（$w$ 为计算机位数）。

我们可以通过 `bitset<105> www;` 来定义一个长度为 $105$ 的 `bitset`，通过 `bitset<105> www[N];` 来定义一个有 $N$ 串长度为 $105$ 的二进制数的数组。

现在可以大胆的用位运算了，对于每个方案，预处理出来它包含哪几本书，并存在一个 `bitset` 中（在我的代码里是 `www[i]`），在 `calc()` 函数中，定义一个 `bitset<105> mask` 来存储是否包含所有书籍，枚举一遍已经选择的方案，用 `mask | www[i]` 对所有方案所包含的书籍求并集，然后用 `mask.count()` 来统计二进制字符串中 $1$ 的个数，如果 `mask.count()<p` 说明有书籍没有被包含，返回 `INF`（一个极大值），使退火只在可行域内活动，避免在非法区域迭代。

优化后 `calc()` 时间复杂度 $$O\bigg(n\cdot\frac{p}{w}\bigg)$$

# 警示

`bitset` 在预处理时不要用 `(1ll<<i)`，`long long` 只有 $64$ 位，会爆，直接 `www[j][i]=1` 即可（第 $j$ 个方案，包含第 $i$ 本书）。

# 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
const ll INF=0x3f3f3f3f3f3f3f3f;
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
//高精度时钟,更高质的随机数 
uniform_real_distribution<double> ddd(0,1.0);
const ll N=105;
ll n,p;
bitset<N> www[N];//一串二进制数
struct Node
{
	ll a,b,c,w;
}node[N];
bool b[N]; //方案i是否被选退火的状态
bool in[N];//判断是否全部书籍都包含（用于无解判断）
ll ans=INF;
inline ll calc()
{
	ll res=0;
	bitset<N> mask=0;
	for(ll i=1;i<=n;i++)
	{
		if(b[i])
		{
			res+=node[i].w;
			mask|=www[i];
		}
	}
	ll cnt=mask.count();
	if(cnt<p) return INF;
	else return res;
}
void sa()
{
	//该参数仅供参考
	double T=4000.0;
	double cool=0.9999;
	double eps=1e-10;
	ll now_v=calc();
	uniform_int_distribution<ll> get_int(1,n);
	while(T>eps)
	{
		
		ll x=get_int(rng);
		b[x]=(b[x])?0:1;//随机扰动 
		ll new_v=calc();
		ll delta=new_v-now_v;
		if(delta<0)
			now_v=new_v;
		else
		{
			if(ddd(rng)<exp(-delta/T))
				now_v=new_v;
			else
				b[x]=(b[x])?0:1;
		}
		T*=cool;
	}
	ans=min(ans,now_v);
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	double start=clock();
	cin>>n>>p;
	for(ll i=1;i<=n;i++)
	{
		cin>>node[i].a>>node[i].b>>node[i].c>>node[i].w;
	}
	for(ll i=1;i<=p;i++)
	{
		ll x,y;
		cin>>x>>y;
		for(ll j=1;j<=n;j++)
		{
			if(node[j].a*x+node[j].b*y<=node[j].c)
			{
				www[j][i]=1;
				in[i]=1;
			}
		}
	}
	for(ll i=1;i<=p;i++)//有一本书，无论哪种方案都不能读完，无解。 
	{
		if(in[i]==0)
		{
			cout<<-1;
			return 0;
		}
	}
	while(double(clock()-start)/CLOCKS_PER_SEC<0.965)//卡时 
	{
		for(int i=1;i<=n;i++)
			b[i]=1;
		sa();
	}
	cout<<ans;
}
```

第九个测试点比较卡模拟退火，如果不过，调调参，多交几次即可。什么？你说考试的时候不给重新提交的机会？在不会正解的情况下紫题拿 $90$ 分已经很顶了，如果不能接受，可以去看 `DP` 正解。

如有错误或不规范的地方，欢迎指出。
