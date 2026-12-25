## 背景
本人常数很大，刚开始一直 T 飞，但是在坚持不懈地卡常后获得了这篇文章写作时的最优解（翻看了所有可见的提交记录），用时不到 $2$ 秒。

$10^6$ 组数据的测试结果（输出出错的组号）：

![](https://cdn.luogu.com.cn/upload/image_hosting/ysml63u0.png)

没有使用奇技淫巧。
## 题意
通信。你要传 $100$ 个取值 $[0,998244353)$ 中的数字。你可以传递 $750$ 个值域也在 $[0,998244353)$ 之内的数，但是每个数有 $50\%$ 的概率被随机修改。

## 分析
不妨认为修改之后的数都不相等，因为值域足够大。

首先如果直接传原来的数，每个 $7$ 到 $8$ 次，对于每个数如果收到至少两个一样的数字就认为是正确的，但是只要有一个数字全被改没或者只剩一个了就爆炸了，而组数 $10^4$，就算每个数都传 $8$ 个，失败的期望次数也是 $100\times 10^4\times 2^{-7}$。

这个方案的问题在于只要有一个数字没了无法传递，不够稳定，那我们要想办法把他们绑在一起。这时可以想到用拉格朗日差值扩充这个数列，只要能确定 $100$ 个原来的数就能得出答案。

设扩充 $x$ 项，那么每个数字都可以放 $k=\left\lfloor\dfrac{750}{100+x}\right\rfloor$ 次，每个数字的错误率 $p=2^{1-k}$，至少 $100$ 项存在的概率为 $\sum\limits_{i=100}^{x+100}C^i_{x+100}(1-p)^{i}p^{x+100-i}$。让 $k=5$ 的时候比较优，那么 $x=50$。

我们插出 $50$ 个点的点值，然后加上原来的 $100$ 个点，每个放 $5$ 次，然后解码的时候就选 $5$ 次中有重复的 $100$ 个，插出剩余的点。

那怎样快速得到多个点的点值呢？

我们知道，已知 $n$ 个点 $(a_i,b_i)$，一个点 $k$ 的对应值 $f(k)$ 可以这样插值求：

$$f(k) = \sum^n_{i = 1} b_i \prod^n_{j \neq i} \dfrac{k - a_j}{a_i - a_j}$$
:::info[求单点]
```cpp
int n,k;
cin>>n>>k;
for(int i = 1; i <= n; i ++) cin>>a[i]>>b[i];
LL res = 0;
for(int i = 1; i <= n; i ++)
{
	LL x = 1,y = 1;
	for(int j = 1; j <= n; j ++)
		if(i != j) x = x * (k - a[j]) % mod,y = y * (a[i] - a[j]) % mod;
	res = (res + b[i] * x % mod * qmi(y,mod - 2) % mod) % mod;
}
cout<<(res % mod + mod) % mod<<'\n';
```
:::
复杂度是 $O(n^2)$ 的。如果直接这样算 $m$ 个点的值，$O(n^2m)$ 显然不可行。

可以先把分母的常数提出来，像下面这样：
:::info[分母]
```cpp
for(int i = 1; i <= n; i ++) f[i] = 1; 
for(int i = 1; i <= n; i ++)
{
	for(int j = 1; j <= n; j ++)
		if(i != j) f[i] = f[i] * (a[i] - a[j]) % mod;
	f[i] = inv(f[i]);
}
```
:::
然后因为 $\prod\limits^n_{j\neq i}(k-a_j)=\dfrac{\prod\limits^n_{j=1} (k-a_j)}{k-a_i}$，所以上面的也是可以先算出来的。
:::info[分子的一部分]
```cpp
for(int k = 1; k <= m; k ++)
	for(int i = 1; i <= n; i ++) s[k] = s[k] * (q[k] - a[i]) % mod;
```
:::
然后就可以计算答案了。逆元预处理后复杂度 $O(n^2+nm)$。
:::info[计算答案]
```cpp
for(int k = 1; k <= m; k ++)
	for(int i = 1; i <= n; i ++) res[k] = (res[k] + s[k] * inv(q[k] - a[i]) % mod * f[i] % mod * b[i] % mod) % mod;
```
:::
## 实现
让点为 $(i,a_i)$，这样横坐标的差绝对值在 $150$ 以内。然后预处理逆元，原来的分母计算改成这样即可：
:::info[修改后的分母]
```cpp
for(int i = 1; i <= n; i ++)
	for(int j = 1; j <= n; j ++)
		if(i != j) f[i] = f[i] * inv(a[i] - a[j]) % mod;
```
:::

然后其实对于第一次插值，因为 $n=100,m=50$ 而且调用次数比较多，可以预处理出分子和分母的大部分，只用 $O(nm)$ 计算总的答案，可以减小一些常数，详见代码。（不加这个优化勉强卡过，有一定风险。）

注意不要对已知的点插值。

为了适应交互，下面的代码下标从 $0$ 开始，使用 `vector<int>` 类型。
:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod = 998244353,N = 200,prt = 0;
typedef long long LL;
typedef vector<int> vec;
vec f0,s0;
int inv[N];
inline LL get_inv(LL a)
{
	if(a < 0) return mod - inv[-a];
	return inv[a];
}
void out(string name,const vec &a)
{
	if(!prt) return;
	cout<<'\n'<<name<<'\n';
	for(auto x : a) cout<<x<<' ';
	cout<<"\n\n";
}
inline vec get0(const vec &b)
{
	vec res;
	int n = 100,m = 50;
	res.resize(m,0);
	if(!inv[1])
	{
		f0.resize(n,1);
		s0.resize(m,1);
		inv[1] = 1;
		for(int i = 2; i <= 150; i ++) inv[i] = (LL) inv[mod % i] * (mod - mod / i) % mod;
		for(int i = 0; i < n; i ++)
			for(int j = 0; j < n; j ++)
				if(i != j) f0[i] = (LL) f0[i] * get_inv(i - j) % mod;
		for(int k = 0; k < m; k ++)
			for(int i = 0; i < n; i ++) s0[k] = (LL) s0[k] * (k + 100 - i) % mod;
	}
	for(int k = 0; k < m; k ++)
		for(int i = 0; i < n; i ++) res[k] = (res[k] + (LL) s0[k] * get_inv(k + 100 - i) % mod * f0[i] % mod * b[i] % mod) % mod;
	for(auto &x : res) x = (x + mod) % mod;
	out("res",res);
	return res;
}
inline vec get(const vec &a,const vec &b,const vec &q)
{
	vec res,s,f;
	f.resize(a.size(),1);
	res.resize(q.size(),0);
	s.resize(q.size(),1);
	int n = a.size(),m = q.size();
	for(int i = 0; i < n; i ++)
		for(int j = 0; j < n; j ++)
			if(i != j) f[i] = f[i] * get_inv(a[i] - a[j]) % mod;
	for(int k = 0; k < m; k ++)
		for(int i = 0; i < n; i ++) s[k] = (LL) s[k] * (q[k] - a[i]) % mod;
	for(int k = 0; k < m; k ++)
		for(int i = 0; i < n; i ++) res[k] = (res[k] + s[k] * get_inv(q[k] - a[i]) % mod * f[i] % mod * b[i] % mod) % mod;
	for(auto &x : res) x = (x + mod) % mod;
	out("res",res);
	return res;
}
vec Encode(vec x)
{
	vec q,res;
	for(int i = 0; i < 100; i ++)
		for(int j = 0; j < 5; j ++) res.push_back(x[i]);
	vec s = get0(x);
	for(int i = 0; i < 50; i ++)
		for(int j = 0; j < 5; j ++) res.push_back(s[i]);
	return res;
}
unordered_map<int,int> mp;
vec Decode(vec x)
{
	vec a,b,q,res;
	res.resize(100);
	for(int i = 0; i < x.size(); i += 5)
	{
		int f = 0;
		mp.clear();
		for(int j = i; j < i + 5; j ++) mp[x[j]] ++;
		for(auto y : mp)
			if(y.second >= 2)
			{
				a.push_back(i / 5);
				b.push_back(y.first);
				if(i / 5 < 100) res[i / 5] = y.first;
				f = 1;
				break;
			}
		if(!f && i / 5 < 100) q.push_back(i / 5);
	}
	a.resize(100);
	b.resize(100);
	vec s = get(a,b,q);
	for(int i = 0; i < q.size(); i ++) res[q[i]] = s[i];
	return res;
}
int main1()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	mt19937 rd(chrono::steady_clock::now().time_since_epoch().count());
	int t = 10000;
	while(t --)
	{
		vec a,b,c;
		for(int i = 0; i < 100; i ++) a.push_back(rd() % mod);
		b = Encode(a);
		out("a",a);
		out("b",b);
		for(auto &x : b)
			if(rd() & 1) x = rd() % mod;
		Encode(a);
		c = Decode(b);
		Encode(a);
		out("b2",b);
		out("c",b);
		if(prt)
		{
			if(a == c) cout<<"ok\n";
			else cout<<"fail\n";
		}
		assert(a == c);
	}
	return 0;
}
```
:::
:::info[不加上述优化的代码，比较慢。]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod = 998244353,N = 200,prt = 0;
typedef long long LL;
typedef vector<int> vec;
vec f0,s0;
int inv[N];
inline LL get_inv(LL a)
{
	if(a < 0) return mod - inv[-a];
	return inv[a];
}
void out(string name,const vec &a)
{
	if(!prt) return;
	cout<<'\n'<<name<<'\n';
	for(auto x : a) cout<<x<<' ';
	cout<<"\n\n";
}
inline vec get(const vec &a,const vec &b,const vec &q)
{
	vec res,s,f;
	f.resize(a.size(),1);
	res.resize(q.size(),0);
	s.resize(q.size(),1);
	int n = a.size(),m = q.size();
	if(!inv[1])
	{
		inv[1] = 1;
		for(int i = 2; i <= 150; i ++) inv[i] = (LL) inv[mod % i] * (mod - mod / i) % mod;
	}
	for(int i = 0; i < n; i ++)
		for(int j = 0; j < n; j ++)
			if(i != j) f[i] = f[i] * get_inv(a[i] - a[j]) % mod;
	for(int k = 0; k < m; k ++)
		for(int i = 0; i < n; i ++) s[k] = (LL) s[k] * (q[k] - a[i]) % mod;
	for(int k = 0; k < m; k ++)
		for(int i = 0; i < n; i ++) res[k] = (res[k] + s[k] * get_inv(q[k] - a[i]) % mod * f[i] % mod * b[i] % mod) % mod;
	for(auto &x : res) x = (x + mod) % mod;
	out("res",res);
	return res;
}
vec Encode(vec x)
{
	vec q,res,a,b;
	for(int i = 0; i < 100; i ++) a.push_back(i);
	for(int i = 100; i < 150; i ++) b.push_back(i);
	for(int i = 0; i < 100; i ++)
		for(int j = 0; j < 5; j ++) res.push_back(x[i]);
	vec s = get(a,x,b);
	for(int i = 0; i < 50; i ++)
		for(int j = 0; j < 5; j ++) res.push_back(s[i]);
	return res;
}
unordered_map<int,int> mp;
vec Decode(vec x)
{
	vec a,b,q,res;
	res.resize(100);
	for(int i = 0; i < x.size(); i += 5)
	{
		int f = 0;
		mp.clear();
		for(int j = i; j < i + 5; j ++) mp[x[j]] ++;
		for(auto y : mp)
			if(y.second >= 2)
			{
				a.push_back(i / 5);
				b.push_back(y.first);
				if(i / 5 < 100) res[i / 5] = y.first;
				f = 1;
				break;
			}
		if(!f && i / 5 < 100) q.push_back(i / 5);
	}
	a.resize(100);
	b.resize(100);
	vec s = get(a,b,q);
	for(int i = 0; i < q.size(); i ++) res[q[i]] = s[i];
	return res;
}
int main1()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	mt19937 rd(chrono::steady_clock::now().time_since_epoch().count());
	int t = 10000;
	while(t --)
	{
		vec a,b,c;
		for(int i = 0; i < 100; i ++) a.push_back(rd() % mod);
		b = Encode(a);
		out("a",a);
		out("b",b);
		for(auto &x : b)
			if(rd() & 1) x = rd() % mod;
		Encode(a);
		c = Decode(b);
		Encode(a);
		out("b2",b);
		out("c",b);
		if(prt)
		{
			if(a == c) cout<<"ok\n";
			else cout<<"fail\n";
		}
		assert(a == c);
	}
	return 0;
}
```
