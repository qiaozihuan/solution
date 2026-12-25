## 背景
个人认为短除法插多项式比较麻烦，因此使用了自创方法进行同样严格 $O(n^2)$ 的不连续多点插值。
## 题意
让你用 $30n$ 的信息量压缩 $n$ 个键值对。

## 分析
对函数进行压缩，不难想到拉格朗日插值。可以用给定的键值对插出 $n$ 个点值，把点值传出去，解密时就根据点值再插回来。

那怎样快速得到多个点的点值呢？下面记已知的点数为 $n$，要插出的点数为 $m$。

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
这样单点插值复杂度是 $O(n^2)$ 的。如果直接这样算 $m$ 个点的值，$O(n^2m)$ 显然不可行。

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
然后就可以计算答案了。逆元离线预处理后复杂度 $O(n^2+nm)$。
:::info[计算答案]
```cpp
for(int k = 1; k <= m; k ++)
	for(int i = 1; i <= n; i ++) res[k] = (res[k] + s[k] * inv(q[k] - a[i]) % mod * f[i] % mod * b[i] % mod) % mod;
```
:::

注意这种方法计算时不要对已知的点插值，否则会计算 $0$ 的逆元。

## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod = 1e9 + 7;
typedef long long LL;
typedef vector<LL> vec;
int n;
LL qmi(LL a,LL k)
{
	LL res = 1;
	while(k)
	{
		if(k & 1) res = res * a % mod;
		k >>= 1;
		a = a * a % mod;
	}
	return res;
}
vec get_inv(vec a)
{
	vec b,c = a,res;
	b.resize(a.size());
	res.resize(a.size());
	LL s = 1;
	for(auto x : a) s = s * x;
	for(int i = 1; i < a.size(); i ++) a[i] = a[i - 1] * a[i] % mod;
	b.back() = qmi(a.back(),mod - 2);
	for(int i = b.size() - 2; i >= 0; i --) b[i] = b[i + 1] * c[i + 1] % mod;
	res[0] = 1;
	for(int i = 1; i < a.size(); i ++) res[i] = a[i - 1] * b[i] % mod;
	for(int i = 0; i < c.size(); i ++) assert(c[i] * res[i] % mod == 1);
	return res;
}
vec get(const vec &a,const vec &b,vec q)
{
	vec res,s,f,q0,ans,inv;
	unordered_map<LL,int> st;
	for(int i = 0; i < a.size(); i ++) st[a[i]] = i;
	for(auto x : q)
		if(!st.count(x)) q0.push_back(x);
	swap(q,q0);
	int n = a.size(),m = q.size(),idx = 1;
	f.resize(n,1);
	res.resize(m,0);
	s.resize(m,1);
	inv.push_back(1);
	for(int i = 0; i < n; i ++)
		for(int j = 0; j < n; j ++)
			if(i != j) inv.push_back((a[i] - a[j] + mod) % mod);
	for(int k = 0; k < m; k ++)
		for(int i = 0; i < n; i ++) inv.push_back((q[k] - a[i] + mod) % mod);
	inv = get_inv(inv);
	for(int i = 0; i < n; i ++)
		for(int j = 0; j < n; j ++)
			if(i != j) f[i] = f[i] * inv[idx ++] % mod;
	for(int k = 0; k < m; k ++)
		for(int i = 0; i < n; i ++) s[k] = s[k] * (q[k] - a[i]) % mod;
	for(int k = 0; k < m; k ++)
		for(int i = 0; i < n; i ++) res[k] = (res[k] + s[k] * inv[idx ++] % mod * f[i] % mod * b[i] % mod) % mod;
	for(auto &x : res) x = (x + mod) % mod;
	for(int i = 0,j = 0; i < q0.size(); i ++)
	{
		if(st.count(q0[i])) ans.push_back(b[st[q0[i]]]);
		else ans.push_back(res[j ++]);
	}
	return ans;
}
string out(LL x)
{
	string s;
	for(int i = 0; i < 30; i ++) s = char(x % 2 + '0') + s,x >>= 1;
	return s;
}
LL in()
{
	LL res = 0;
	char ch;
	for(int i = 0; i < 30; i ++)
	{
		cin>>ch;
		while(ch != '0' && ch != '1') cin>>ch;
		res = res * 2 + ch - '0';
	}
	return res;
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	vec a,b,c,d;
	int t;
	cin>>t>>n;
	for(int i = 0; i < n; i ++) d.push_back(i);
	if(t == 1)
	{
		for(int i = 0,x,y; i < n; i ++) cin>>x>>y,a.push_back(x),b.push_back(y);
		c = get(a,b,d);
		string s;
		for(auto x : c) s += out(x);
		cout<<s.size()<<'\n'<<s<<'\n';
	}
	else
	{
		int m,k;
		cin>>m>>k;
		for(int i = 0; i < n; i ++) a.push_back(in());
		for(int i = 0,x; i < m; i ++) cin>>x,b.push_back(x);
		c = get(d,a,b);
		for(auto x : c) cout<<x<<'\n';
	}
	return 0;
}
```
