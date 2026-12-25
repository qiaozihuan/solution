## 【模板】牛顿迭代法 ~~（题目别称）~~


### 题目描述

平面的原点上有两个人。$1$ 号人可以 **水平移动** 或 **竖直移动**，且 水平向右移动速度为 $A(x)$，竖直向上移动速度为 $B(x)$；$2$ 号人可以 **任选一个方向** 并 **沿该固定方向移动**，移动速度为 $C(x)$；$A(x),B(x),C(x)$ 均为关于 $x$ 的多项式。设移动时间为 $t$，要求在 $[L,R]$ 中找出一个 $x$ 使得 $t$ 单位时间后 $1$ 号人能和 $2$ 号人**恰好汇合**。


### 解题思路

首先有一个显然的转化：将 $1$ 号人的**若干次**水平移动 合并成 **一次**水平移动；将 $1$ 号人的**若干次**竖直移动 合并成 **一次**竖直移动。如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/n049vnh6.png)

当 $1$ 号人 的路径被确定了之后，$2$ 号人的路径也应被直接确定了，接上图：

![](https://cdn.luogu.com.cn/upload/image_hosting/c5v00hfw.png)

$1$ 号人的水平向右移动路程为 $A(x)\cdot t$，竖直向上移动路程为 $B(x)\cdot t$，$2$ 号人的移动路程为 $C(x)\cdot t$。因为这两个人走的路构成一个直角三角形，所以有 $(A(x)\cdot t)^2+(B(x)\cdot t)^2=(C(x)\cdot t)^2$，即 $A^2(x)+B^2(x)=C^2(x)$。

也就是说，这题要求关于 $x$ 的方程 $F(x)=C^2(x)-A^2(x)-B^2(x)=0$ 的解。因为它的次数不定，可考虑使用**牛顿迭代法**。

牛顿迭代法提供了一种快速求 $x$ 使得 $F(x)=0$ 的技巧。先随便定一个答案 $x_0$，在 $x_0$ 之上迭代出的 $x_1$ 将会更接近真实结果。具体的迭代方式为：作一条直线使它在 $x_0$ 处与 $F(x)$ 的函数图像相切，这条直线与 $x$ 轴的交点即为迭代出的 $x_1$，如下图（假设那条红色曲线就是函数图像）：

![](https://cdn.luogu.com.cn/upload/image_hosting/gdigtraj.png)

从 $x_1$ 迭代到 $x_2$ 也是同理。在 $x_1$ 处做切线，其与 $x$ 轴交于 $x_2$：

![](https://cdn.luogu.com.cn/upload/image_hosting/sl5c5kvp.png)

$x_2$ 跑到红色曲线右边去了也没关系，反正它依然更接近真正的函数零点。像这样重复迭代多次即可得到较精确的解。

由导数的几何意义可知，$x_n$ 处的切线斜率为 $F'(x_n)$，因为该切线过点 $(x_n, F(x_n))$，故该切线的方程为 $y=F(x_n)+F'(x_n)\cdot(x-x_n)$。若 $y=0$，可相应得出切线与 $x$ 轴的交点，即有 $x=x_n-\frac{F(x_n)}{F'(x_n)}$，它就是 $x_{n+1}$。

当然某些情况下这种方法找不到正确解，只需要迭代一定次数后特判即可。

~~牛顿迭代法的正确性证明暂缺。~~


### 参考代码

已将提交记录里源代码多余的部分删除。

```cpp
#include <iostream>
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <cmath>
#include <complex>
using namespace std;


const double pi = acos(-1.);
const double eps = 1e-10;


typedef long long ll;


vector<int> _vec;

template<typename T, typename _unitRoot>
struct poly{
	
	_unitRoot _urt;
	
	
	vector<T> _a;
	
	inline void clear(){_a.clear();}
	
	
	inline poly operator=(poly _f)
		{_a.resize(_f._a.size()), copy(_f._a.begin(), _f._a.end(), _a.begin()); return *this;}
	
	inline T& operator[](int _i) {return _a[_i];}
	
	
	T operator()(T x)
	{
		T _res = 0;
		for (int i = (int)_a.size() - 1; i >= 0; --i) _res = (_a[i] + x * _res);
		return _res;
	}
	
	
	inline poly deriv() // derivative.
	{
		poly _f; _f._a.resize(max((int)_a.size() - 1, 0));
		for (unsigned int i = 1; i < _a.size(); ++i) _f._a[i - 1] = _a[i] * i;
		return _f;
	}
	inline poly integr() // integral.
	{
		poly _f; _f._a.resize(_a.size() + 1);
		for (unsigned int i = 1; i <= _a.size(); ++i)
			_f._a[i] = _a[i - 1] / i;
		return _f;
	}
	
	
	inline poly operator+=(poly _f)
	{
		int len = max(_a.size(), _f._a.size());
		_a.resize(len), _f._a.resize(len);
		for (int i = 0; i < len; ++i) _a[i] = (_a[i] + _f._a[i]);
		return *this;
	}
	poly operator+(poly _f)
		{poly _res = *this; return _res += _f;}
	
	inline poly operator-=(poly _f)
	{
		int len = max(_a.size(), _f._a.size());
		_a.resize(len), _f._a.resize(len);
		for (int i = 0; i < len; ++i) _a[i] = (_a[i] - _f._a[i]);
		return *this;
	}
	poly operator-(poly _f)
		{poly _res = *this; return _res -= _f;}
	
	
	inline void FFT(int opt)
	{
		int _len = 1;
		for (; ; _len <<= 1)
			if ((unsigned)_len >= _a.size()) {_a.resize(_len); break;}
		_vec.resize(_len), _vec[0] = 0;
		for (int i = 1; i < _len; ++i)
			_vec[i] = ((_vec[i >> 1] >> 1) | ((i & 1) ? (_len >> 1) : 0));
		
		for (int i = 0; i < _len; ++i)
			if (_vec[i] < i) swap(_a[_vec[i]], _a[i]);
		for (int i = 2; i <= _len; i <<= 1)
		{
			T wn = _urt(i);
			if (opt == -1) wn = (T)1 / wn;
			for (int j = 0; j + i <= _len; j += i)
			{
				T w = 1;
				for (int k = 0; k < i/2; k++)
				{
					T k1 = _a[j + k], k2 = w * _a[j + i/2 + k];
					_a[j + k] = k1 + k2;
					_a[j + i/2 + k] = k1 - k2;
					w = w * wn;
				}
			}
		}
		T _vecLen = 1; _vecLen /= _len;
		if (opt == -1)
			for (int i = 0; i < _len; ++i) _a[i] = _a[i] * _vecLen;
	}
	
	poly operator*=(poly _f)
	{
		int len = _a.size() + _f._a.size();
		_a.resize(len), _f._a.resize(len);
		FFT(1), _f.FFT(1);
		for (unsigned int i = 0; i < _a.size(); ++i) _a[i] = _a[i] * _f._a[i];
		FFT(-1); return *this;
	}
	poly operator*(poly _f)
		{poly _res = *this; return _res *= _f;}
	
};

struct urt{
	complex<double> operator()(ll x)
		{double rad = 2 * pi / x; return complex<double>(cos(rad), sin(rad));}
};


complex<double> operator*(complex<double> a, ll b)
	{return a * complex<double>(b);}


int main()
{
	double l, r; int la, lb, lc, len;
	scanf("%d%d%d%lf%lf", &la, &lb, &lc, &l, &r);
	
	poly<complex<double>, urt> a, b, c;
	complex<double> x = (l + r) / 2;
	
	double i1;
	for (int i = 0; i <= la; i++) scanf("%lf", &i1), a._a.push_back(i1);
	for (int i = 0; i <= lb; i++) scanf("%lf", &i1), b._a.push_back(i1);
	for (int i = 0; i <= lc; i++) scanf("%lf", &i1), c._a.push_back(i1);
	
	a = c * c - a * a - b * b;
	len = max(max(la * 2 + 1, lb * 2 + 1), lc * 2 + 1), a._a.resize(len);
	for (int i = 0; i < a._a.size(); ++i) a[i] = a[i].real();
	b = a.deriv();
	
	for (int i = 30; i; i--)
	{
		double a1 = a(x).real();
		if (fabs(a1) < eps) break; else x = min(max(x.real() - a1 / b(x).real(), l), r);
	}
	if (fabs(a(x.real())) < eps) printf("%.10lf", x.real());
	else printf("Inconsistent!");
	
	return 0;
}
```
