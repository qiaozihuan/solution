## 前言

矩阵快速幂优化 DP 好题，虽然我怎么觉得是道分类讨论题。

题意很简单，求用单格或大小为 $3$ 的 L 型格填充有部分障碍的 $2\times n$ 区域的方案数，对给定大质数取模。

## 子任务：$m=0$

记 $F_n$ 表示 $2\times n$ 区域的填充方案数。

转移的时候，枚举最靠下的一条贯穿两列的横向分割线。

![](https://cdn.luogu.com.cn/upload/image_hosting/zku74dz9.png)

只有上述七种情况，$F_n=F_{n-1}+4F_{n-2}+2F_{n-3}$。

初始值 $F_0=F_1=1,F_2=5$。

用矩阵快速幂优化，时间复杂度 $O(\log n)$，有 $3^3$ 的常数。

:::success[代码]

我直接用的自己的矩阵模板 `Matrix<_Tp>` 和自动取模模板 `Mod<_Tp, _mod>`。

```cpp
const ll mod = 1e9+7;
Matrix<Mod<ll, mod> > A(3, 3),O(3, 1);
A[0][0] = 1; A[0][1] = 4; A[0][2] = 2; // 初始化转移矩阵
A[1][0] = 1; A[1][1] = 0; A[1][2] = 0;
A[2][0] = 0; A[2][1] = 1; A[2][2] = 0;
O[0][0] = 5; O[1][0] = 1; O[2][0] = 1; // DP 初始值矩阵
inline Mod<ll, mod> F(ll n) {return ((A ^ n) * O)[2][0];} // ^ 表示快速幂，不是异或
```
:::

## 正解

注意到对于每个障碍，不考虑特殊情况的话，和它 $y$ 相同的一格只有 $3$ 种放法。

![](https://cdn.luogu.com.cn/upload/image_hosting/fa30387p.png)

而两个障碍如果距离较远，那么确定它们为上述三种放法之一后，就可以用 $m=0$ 的方法快速求中间的情况了。

于是我们很容易形成思路：对障碍按 $y$ 从小到大 DP，$f_{i,0/1}$ 表示排序后，前 $i$ 个障碍，第 $i$ 个障碍是第三种 $/$ 前两种放法的方案数。

之所以做 $0/1$ 分类是为了方便转移。

:::info[$y_i-y_{i-1}\ge3$ 时的转移方程]
令 $d=y_i-y_{i-1}-1$，它表示两个障碍之间有多少个空行。

$$f_{i,0} = f_{i-1,0} \times F_{d-1} + f_{i-1,1} \times F_d\\
\ \\
f_{i,1} = f_{i,0} + f_{i-1,0} \times F_{d-2} + f_{i-1,1} \times F_{d-1}$$

特别地，$f_{i,1}$ 要加上 $f_{i,0}$，原因是转移的都是上文所写的放法一，放法二的情况和放法三的情况数量应当相同。
:::

当两个障碍距离较近时会出现问题，两个障碍之间会互相影响。

:::info[三种特殊情况]{open}

$y_i-y_{i-1}=2$ 时，情况如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/201drf67.png)

转移方程：

$$f_{i,0} = f_{i-1,0}+f_{i-1,1}\\
\ \\
f_{i,1} = f_{i,0} + f_{i-1,1}$$

---

$y_i-y_{i-1}=1$ 时，情况如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/u49r74pq.png)

情况虽然看起来复杂，但转移方程异常简洁：

$$f_{i,0}=f_{i,1}=f_{i-1,1}$$

---

最后一种特殊情况则是 $y_i=y_{i-1}$，也就是下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/spcr5jqg.png)

从转移的视角看，$i-1$ 的子问题必须不包括右侧节点，也就相当于放法三，而转移到 $i$ 的子问题就等价于放法二。

于是写出转移方程：

$$f_{i,0}=0\\\ \\f_{i,1}=f_{i-1,0}$$
:::

处理完特殊情况本题也就做完了，时间复杂度 $O(m\log n)$，其中 DP 有 $4$ 的常数，求 $F$ 有 $3^3$ 的常数，能够[轻松通过](https://www.luogu.com.cn/record/261945227)。

::::success[代码]
洛谷公开比赛，赛时可以使用自己赛前编写的代码。

:::info[使用的模板]
```cpp
template <typename _Tp>
class Matrix {
// By LittleAcbg
// Others must not use in Luogu public contests
private:
	vector<vector<_Tp> > val;
	typedef typename vector<vector<_Tp> >::size_type size_type;
public:
	Matrix(const size_type&r, const size_type&c)
	{
		val.resize(r);
		for (register size_type i = 0; i < r; ++i) val[i].resize(c);
	}
	Matrix() {val.clear();}
	inline void resize(const size_type&r, const size_type&c)
	{
		val.resize(r);
		for (register size_type i = 0; i < r; ++i) val[i].resize(c);
	}
	inline void clear() {val.clear();}
	inline const vector<_Tp>&operator [] (const size_type&r) const {return val[r];}
	inline vector<_Tp>&operator [] (const size_type&r) {return val[r];}
	inline size_type size() const {return val.size();}
	inline size_type row() const {return val.size();}
	inline size_type col() const {return val.size() ? val[0].size() : 0;}
	inline bool empty() const {return val.empty();}
	inline Matrix&operator = (const Matrix&m)
	{
		size_type r = m.row();
		val.resize(r);
		for (register size_type i = 0; i < r; ++i) val[i] = m[i];
		return *this;
	}
	inline Matrix&operator = (const vector<vector<_Tp> >&m)
	{
		size_type r = m.size();
		val.resize(r);
		for (register size_type i = 0; i < r; ++i) val[i] = m[i];
		return *this;
	}
	Matrix(const Matrix&m) {*this = m;}
	Matrix(const vector<vector<_Tp> >&m) {*this = m;}
	inline bool operator == (const Matrix&m) const
	{
		if (row() != m.row()) return 0;
		if (col() != m.col()) return 0;
		for (register size_type i = 0; i < row(); ++i) if (val[i] != m[i]) return 0;
		return 1;
	}
	inline Matrix operator + (const Matrix&m) const
	{
		assert(row() == m.row() && col() == m.col());
		Matrix ret(*this);
		for (register size_type i = 0; i < row(); ++i) for (register size_type j = 0; j < col(); ++j)
			ret[i][j] += m[i][j];
		return ret;
	}
	inline Matrix&operator += (const Matrix&m)
	{
		assert(row() == m.row() && col() == m.col());
		for (register size_type i = 0; i < row(); ++i) for (register size_type j = 0; j < col(); ++j)
			val[i][j] += m[i][j];
		return *this;
	}
	inline Matrix operator - (const Matrix&m) const
	{
		assert(row() == m.row() && col() == m.col());
		Matrix ret(*this);
		for (register size_type i = 0; i < row(); ++i) for (register size_type j = 0; j < col(); ++j)
			ret[i][j] -= m[i][j];
		return ret;
	}
	inline Matrix&operator -= (const Matrix&m)
	{
		assert(row() == m.row() && col() == m.col());
		for (register size_type i = 0; i < row(); ++i) for (register size_type j = 0; j < col(); ++j)
			val[i][j] -= m[i][j];
		return *this;
	}
	inline Matrix operator * (const Matrix&m) const
	{
		assert(col() == m.row());
		Matrix ret(row(), m.col());
		for (register size_type i = 0; i < row(); ++i) for (register size_type j = 0; j < m.col(); ++j)
			for (register size_type k = 0; k < col(); ++k) ret[i][j] += val[i][k] * m[k][j];
		return ret;
	}
	inline Matrix&operator *= (const Matrix&m) {return *this = *this * m;}
	template <typename __Tp>
	inline Matrix operator ^ (const __Tp&x) const
	{
		assert(row() == col());
		Matrix a(*this),ret(row(), col());
		for (register size_type i = 0; i < row(); ++i) ret[i][i] = 1; // construct idx
		__Tp b = x;
		while (b)
		{
			if (b % 2) ret *= a;
			a *= a;
			b /= 2;
		}
		return ret;
	}
	template <typename __Tp>
	inline Matrix operator ^= (const __Tp&b) {return *this = *this ^ b;}
};
namespace Bigint { // Unsigned bigint & auto-mod integers
    template <typename _Tp>
    class Unsigned {
    // By LittleAcbg
    // Others must not use in Luogu public contests
    private:
        typedef typename vector<_Tp>::size_type size_type;
        vector<_Tp> val;
    public:
        Unsigned(_Tp x = 0)
        {
            do {
                val.push_back(x % 10);
                x /= 10;
            } while (x);
        }
        _Tp operator [] (const size_type&pos) const {return val[pos];}
        _Tp&operator [] (const size_type&pos) {return val[pos];}
        inline size_type size() const {return val.size();}
        inline size_type length() const {return val.size();}
        void add(const _Tp&x) {val.push_back(x);}
        void del() {val.erase(val.end() - 1);}
        void read()
        {
            string s;
            cin >> s;
            val.clear();
            for (size_type i = s.length() - 1; i != numeric_limits<size_type>::max(); --i) add(s[i] - '0');
        }
        void print() const {for (size_type i = length() - 1; i != numeric_limits<size_type>::max(); --i) cout << val[i];}
		Unsigned&operator = (const Unsigned&x)
        {
            val.resize(x.length());
            for (size_type i = 0; i < x.length(); ++i) val[i] = x[i];
            return *this;
        }
        bool operator == (const Unsigned&x) const
        {
            if (length() != x.length()) return 0;
            for (size_type i = length() - 1; i != numeric_limits<size_type>::max(); --i)
                if (val[i] != x[i]) return 0;
            return 1;
        }
        bool operator == (const _Tp&x) const {return *this == Unsigned(x);}
        bool operator != (const Unsigned&x) const {return !(*this == x);}
        bool operator != (const _Tp&x) const {return !(*this == x);}
        bool operator < (const Unsigned&x) const
        {
            if (length() != x.length()) return length() < x.length();
            for (size_type i = length() - 1; i != numeric_limits<size_type>::max(); --i)
                if (val[i] != x[i]) return val[i] < x[i];
            return 0;
        }
        bool operator < (const _Tp&x) const {return *this < Unsigned(x);}
        bool operator > (const Unsigned&x) const
        {
            if (length() != x.length()) return length() > x.length();
            for (size_type i = length() - 1; i != numeric_limits<size_type>::max(); --i)
                if (val[i] != x[i]) return val[i] > x[i];
            return 0;
        }
        bool operator > (const _Tp&x) const {return *this > Unsigned(x);}
        bool operator <= (const Unsigned&x) const {return *this == x || *this < x;}
        bool operator <= (const _Tp&x) const {return *this == x || *this < x;}
        bool operator >= (const Unsigned&x) const {return *this == x || *this > x;}
        bool operator >= (const _Tp&x) const {return *this == x || *this > x;}
        Unsigned operator + (const Unsigned&x) const
        {
            if (x.length() > length()) return x + (*this);
            Unsigned ret = *this;
            for (size_type i = 0; i < x.length(); ++i) ret[i] += x[i];
            for (size_type i = 0; i < ret.length() - 1; ++i)
            {
                ret[i + 1] += ret[i] / 10;
                ret[i] %= 10;
            }
            while (ret[ret.length() - 1] >= 10)
            {
                ret.add(ret[ret.length() - 1] / 10);
                ret[ret.length() - 2] %= 10;
            }
            while (ret.length() > 1 && !ret[ret.length() - 1]) ret.del();
            return ret;
        }
        Unsigned&operator += (const Unsigned&x) {return *this = *this + x;}
        Unsigned operator + (const _Tp&x) const
        {
            Unsigned ret = *this;
            ret[0] += x;
            for (size_type i = 0; i < ret.length() - 1; ++i)
            {
                ret[i + 1] += ret[i] / 10;
                ret[i] %= 10;
            }
            while (ret[ret.length() - 1] >= 10)
            {
                ret.add(ret[ret.length() - 1] / 10);
                ret[ret.length() - 2] %= 10;
            }
            while (ret.length() > 1 && !ret[ret.length() - 1]) ret.del();
            return ret;
        }
        Unsigned&operator += (const _Tp&x) {return *this = *this + x;}
        Unsigned operator - (const Unsigned&x) const
        {
        	assert(*this >= x);
            Unsigned ret = *this;
            for (size_type i = 0; i < x.length(); ++i) ret[i] -= x[i];
            for (size_type i = 0; i < ret.length() - 1; ++i)
				if (ret[i] < 0)
				{
					--ret[i + 1];
					ret[i] += 10;
				}
            while (ret.length() > 1 && !ret[ret.length() - 1]) ret.del();
            return ret;
        }
        Unsigned&operator -= (const Unsigned&x) {return *this = *this - x;}
        Unsigned operator - (const _Tp&x) const
        {
        	assert(*this >= x);
            Unsigned ret = *this;
            ret[0] -= x;
            for (size_type i = 0; i < ret.length() - 1; ++i)
				if (ret[i] < 0)
				{
					--ret[i + 1];
					ret[i] += 10;
				}
            while (ret.length() > 1 && !ret[ret.length() - 1]) ret.del();
            return ret;
        }
        Unsigned&operator -= (const _Tp&x) {return *this = *this - x;}
        Unsigned operator * (const _Tp&x) const
        {
            Unsigned ret; ret.val.clear();
            for (size_type i = 0; i < length(); ++i) ret.val.push_back(val[i] * x);
            for (size_type i = 0; i < ret.length() - 1; ++i)
            {
                ret[i + 1] += ret[i] / 10;
                ret[i] %= 10;
            }
            while (ret[ret.length() - 1] >= 10)
            {
                ret.add(ret[ret.length() - 1] / 10);
                ret[ret.length() - 2] %= 10;
            }
            while (ret.length() > 1 && !ret[ret.length() - 1]) ret.del();
            return ret;
        }
        Unsigned&operator *= (const _Tp&x) {return *this = *this * x;}
        Unsigned operator * (const Unsigned&x) const
        {
            Unsigned ret; ret.val.clear();
            for (size_type i = 0; i < length() + x.length(); ++i)
            {
                _Tp sum = 0;
                for (size_type j = 0; j <= i; ++j)
                {
                    if (j >= length()) break;
                    if (i - j >= x.length()) continue;
                    sum += val[j] * x[i - j];
                }
                ret.add(sum);
            }
            for (size_type i = 0; i < ret.length() - 1; ++i)
            {
                ret[i + 1] += ret[i] / 10;
                ret[i] %= 10;
            }
            while (ret[ret.length() - 1] >= 10)
            {
                ret.add(ret[ret.length() - 1] / 10);
                ret[ret.length() - 2] %= 10;
            }
            while (ret.length() > 1 && !ret[ret.length() - 1]) ret.del();
            return ret;
        }
        Unsigned&operator *= (const Unsigned&x) {return *this = *this * x;}
        Unsigned operator / (const _Tp&x) const
        {
            Unsigned ret = *this;
            _Tp sum = 0;
            for (size_type i = length() - 1; i != numeric_limits<size_type>::max(); --i)
            {
                (sum *= 10) += val[i];
                ret[i] = sum / x;
                sum %= x;
            }
            for (size_type i = 0; i < ret.length() - 1; ++i)
            {
                ret[i + 1] += ret[i] / 10;
                ret[i] %= 10;
            }
            while (ret[ret.length() - 1] >= 10)
            {
                ret.add(ret[ret.length() - 1] / 10);
                ret[ret.length() - 2] %= 10;
            }
            while (ret.length() > 1 && !ret[ret.length() - 1]) ret.del();
            return ret;
        }
        Unsigned&operator /= (const _Tp&x) {return *this = *this / x;}
        _Tp operator % (const _Tp&x) const
        {
            _Tp sum = 0;
            for (size_type i = length() - 1; i != numeric_limits<size_type>::max(); --i)
            {
                (sum *= 10) += val[i];
                sum %= x;
            }
            return sum;
        }
        inline Unsigned&operator %= (const _Tp&x) {return *this = *this % x;}
        inline Unsigned operator ++ () {Unsigned ret = *this; *this += 1; return ret;}
    };
    template <typename _Tp>
    Unsigned<_Tp> operator + (const _Tp&x, const Unsigned<_Tp>&y) {return y + x;}
    template <typename _Tp>
    Unsigned<_Tp> operator * (const _Tp&x, const Unsigned<_Tp>&y) {return y * x;}
    template <typename _Tp>
    istream& operator >> (istream&cin, Unsigned<_Tp>&x)
    {
        x.read();
        return cin;
    }
    template <typename _Tp>
    ostream& operator << (ostream&cout, const Unsigned<_Tp>&x)
    {
        x.print();
        return cout;
    }
    template <typename _Tp>
    inline Unsigned<_Tp> &operator ++ (Unsigned<_Tp>&x) {return x += 1;}
    template <typename _Tp>
    inline Unsigned<_Tp> &operator -- (Unsigned<_Tp>&x) {return x -= 1;}
    template <typename _Tp, const _Tp mod>
    class Mod {
    // By LittleAcbg
    // Others must not use in Luogu public contests
    private:
    	_Tp val;
    	inline _Tp inv(const _Tp&x) const
    	{
    		_Tp a = x,b = mod - 2,ret = 1;
    		while (b)
    		{
    			if (b & 1) (ret *= a) %= mod;
    			(a *= a) %= mod;
    			b >>= 1;
			}
			return ret;
		}
    public:
    	Mod() {val = 0;}
    	Mod(const _Tp&x) {val = ((x % mod) + mod) % mod;}
    	Mod(const Mod&x) {val = x.val;}
    	inline Mod&operator = (const Mod&x) {val = x.val; return *this;}
    	inline bool operator == (const Mod&x) const {return val == x.val;}
    	inline bool operator != (const Mod&x) const {return val != x.val;}
    	inline Mod operator + (const Mod&x) const {return (val + x.val) % mod;}
    	inline Mod&operator += (const Mod&x) {(val += x.val) %= mod; return *this;}
    	inline Mod operator - (const Mod&x) const {return ((val - x.val) % mod + mod) % mod;}
    	inline Mod&operator -= (const Mod&x) {(((val -= x.val) %= mod) += mod) %= mod; return *this;}
    	inline Mod operator * (const Mod&x) const {return (val * x.val) % mod;}
    	inline Mod&operator *= (const Mod&x) {(val *= x.val) %= mod; return *this;}
    	inline Mod&operator = (const _Tp&x) {return *this = Mod(x);}
    	inline bool operator == (const _Tp&x) const {return *this == Mod(x);}
    	inline bool operator != (const _Tp&x) const {return *this != Mod(x);}
    	inline Mod operator + (const _Tp&x) const {return *this + Mod(x);}
    	inline Mod&operator += (const _Tp&x) {return *this += Mod(x);}
    	inline Mod operator - (const _Tp&x) const {return *this - Mod(x);}
    	inline Mod&operator -= (const _Tp&x) {return *this -= Mod(x);}
    	inline Mod operator * (const _Tp&x) const {return *this * Mod(x);}
    	inline Mod&operator *= (const _Tp&x) {return *this *= Mod(x);}
    	inline Mod operator / (const Mod&x) const
    	{
    		assert(__gcd(val, mod) == 1);
    		Mod ret(val * inv(x.val));
    		return ret;
		}
    	inline Mod operator /= (const Mod&x)
    	{
    		assert(__gcd(val, mod) == 1);
    		return *this *= inv(x.val);
		}
    	inline Mod operator / (const _Tp&x) const {return *this / Mod(x);}
    	inline Mod&operator /= (const _Tp&x) {return *this /= Mod(x);}
    	inline Mod operator ++ () {Mod ret = *this; *this += 1; return ret;}
    	inline Mod operator -- () {Mod ret = *this; *this -= 1; return ret;}
    	inline void read()
    	{
    		_Tp x;
    		cin >> x;
    		*this = x;
		}
		inline void print() const {cout << val;}
	};
    template <typename _Tp, const _Tp mod>
    istream& operator >> (istream&cin, Mod<_Tp, mod>&x)
    {
        x.read();
        return cin;
    }
    template <typename _Tp, const _Tp mod>
    ostream& operator << (ostream&cout, const Mod<_Tp, mod>&x)
    {
        x.print();
        return cout;
    }
    template <typename _Tp, const _Tp mod>
    inline Mod<_Tp, mod> &operator ++ (Mod<_Tp, mod>&x) {return x += 1;}
    template <typename _Tp, const _Tp mod>
    inline Mod<_Tp, mod> &operator -- (Mod<_Tp, mod>&x) {return x -= 1;}
    template <typename _Tp, const _Tp mod>
    Mod<_Tp, mod> operator + (const _Tp&x, const Mod<_Tp, mod>&y) {return y + x;}
    template <typename _Tp, const _Tp mod>
    Mod<_Tp, mod> operator - (const _Tp&x, const Mod<_Tp, mod>&y) {return Mod<_Tp, mod>(x) - y;}
    template <typename _Tp, const _Tp mod>
    Mod<_Tp, mod> operator * (const _Tp&x, const Mod<_Tp, mod>&y) {return y * x;}
    template <typename _Tp, const _Tp mod>
    Mod<_Tp, mod> operator / (const _Tp&x, const Mod<_Tp, mod>&y) {return Mod<_Tp, mod>(x) / y;}
    template <typename _Tp, const _Tp mod>
    inline Mod<_Tp, mod> operator - (const Mod<_Tp, mod>&x) {return 0 - x;}
}
using namespace Bigint;
```
:::

```cpp
#include <bits/stdc++.h>
using namespace std;
/*
class Matrix
class Mod
*/
typedef long long ll;
const int N = 2e4+9;
const ll mod = 1e9+7;
ll n;
Mod<ll, mod> f[N][2];
int m;
Matrix<Mod<ll, mod> > A(3, 3),O(3, 1);
struct Point {int x; ll y;} p[N];
inline bool operator < (const Point&a, const Point&b) {return a.y < b.y || a.y == b.y && a.x < b.x;}
inline Mod<ll, mod> F(ll n) {return ((A ^ n) * O)[2][0];}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    A[0][0] = 1; A[0][1] = 4; A[0][2] = 2;
    A[1][0] = 1; A[1][1] = 0; A[1][2] = 0;
    A[2][0] = 0; A[2][1] = 1; A[2][2] = 0;
    O[0][0] = 5; O[1][0] = 1; O[2][0] = 1;
    cin >> n >> m;
    for (int i = 1; i <= m; ++i) cin >> p[i].x >> p[i].y;
    sort(p + 1, p + m + 1);
    p[0] = (Point){1, 0};
    p[m + 1] = (Point){1, n + 1};
    f[0][1] = 1;
    for (int i = 1; i <= m + 1; ++i)
    {
        if (p[i].y - p[i - 1].y >= 3)
        {
            ll d = p[i].y - p[i - 1].y - 1;
            f[i][0] = f[i - 1][0] * F(d - 1) + f[i - 1][1] * F(d);
            f[i][1] = f[i][0] + f[i - 1][0] * F(d - 2) + f[i - 1][1] * F(d - 1);
            continue;
        }
        if (p[i].y - p[i - 1].y == 2)
        {
            f[i][0] = f[i - 1][1] + f[i - 1][0];
            f[i][1] = f[i][0] + f[i - 1][1];
            continue;
        }
        if (p[i].y == p[i - 1].y)
        {
            f[i][0] = 0;
            f[i][1] = f[i - 1][0];
            continue;
        }
        f[i][1] = f[i][0] = f[i - 1][1];
    }
    cout << f[m + 1][0] << endl;
    return 0;
}
```
::::
