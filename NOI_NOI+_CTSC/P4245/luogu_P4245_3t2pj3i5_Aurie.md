## 理论基础

提供一种**一组 NTT（三次）**！非拆系数，非 CRT 的做法。

这道题的模数不具有特殊性质，不能直接 NTT，拆系数或 CRT 又过于麻烦，本题解提供一种简单的做法。众所周知，对于 $0 \le x < m$ 有 $x \bmod m = x$。因此如果模数足够大，NTT 可以直接算出真实答案。这道题的值域 $V$ 高达 $a_i^2n\approx 10^{23}$ 那不妨选取一个更大的模数。这里提供一个模数: 

$$99943707008745603072001=355071375\times2^{48}+1\approx 9\times10^{22}$$

虽然其略小于 $10^{23}$，但实际上数据比它更小，即便数据真的达到了 $10^{23}$ 也无妨，换个模数就行了，这种模数一搜一大把。

## 一波三折

由于模数很大，因此进行相关计算时需使用 `__int128` 存储。但是还有一个问题，在乘法计算时需要临时存储模数的平方级别的数，其会超过 `__int128` 上限， 怎么办？自然而然的想到了 `__int256`，但编译器并没有相关实现。所以我手动实现了一个，**但这不是正确做法**。我按照 C++ 标准将两个 `unsigned __int128` 拼在一起实现了一个 `__int256`，其负数用补码存储，几乎支持所有常用功能包括位运算，重载了输入输出，几乎可以当作 C++ 原生类型使用。但是由于其常数过大惨遭 TLE。如果你感兴趣可以到[我的项目](https://github.com/ForAurie/int256)查看。

## 正解

我对 `__int256` 和 NTT 卡常了若干天，尝试了各种用于 `__int256` 的乘法分块优化以及用于 NTT 的优化，甚至删除了 `__int256` 负数相关判断。但最终只能卡到 [70](https://www.luogu.com.cn/record/239919186) 分。

但思路何必局限于此，既然只有乘法时可能会爆 `__int128`。那不妨实现一个特殊的乘法。

如果要计算 $x \times y \bmod m$（$x,y$ 均为 `__int128` 类型），那不妨按照乘法分块优化的思路把 $x,y$ 的前 $64$ 位和后 $64$ 位拆开运算。记 $x_h,y_h$ 是其在二进制下较高的 $64$ 位，$x_l,y_l$ 是较低的 $64$ 位，此时 $x=x_h\times2^{64}+x_l,y=y_h\times2^{64}+y_l$。

$$x\times y=x_ly_l+(x_hy_l+x_lyh)\times2^{64}+x_hy_h\times2^{128}$$

此时 $x_l,y_l,x_h,y_h$ 中任意一组乘法的结果都不会溢出，可以先将乘法算出然后取模。其中的加法不会溢出，直接计算即可。考虑如何实现 $\times2^{64}$，如果 $2^{64}$ 在模 $m$ 意义下并不大。保证 $2^{64} \bmod m \times m < 2^{127}$，也就是说其不会溢出，则可以预处理出来 $2^{64} \bmod m$ 的值，直接乘即可，大家可以尝试一下。这里我使用的是另一个办法，注意到 $\dfrac{2^{127}}{99943707008745603072001}> 2^{32}$ 因此可以把 $2^{64}$ 拆成两个 $2^{32}$。同理 $2^{128}$ 可以拆成四个 $2^{32}$。由于限制依然很宽松，采用更紧凑，计算次数更少的拆法也可以。

乘法问题被解决了，其它的按照普通 NTT 实现就行了，乘法过程中 $\times2^{32}$ 可以使用位运算实现，常数并不大，足够通过。

## 代码

去掉 `FastIO` 后并不长。

```cpp
#include <bits/stdc++.h>
using namespace std;
using i8 = unsigned __int128; // 这里使用 unsigned 实现 
static constexpr i8 mod = (i8) 99943707008 * 1000000000000 + 745603072001; // 小心溢出 
inline unsigned __int128 mul_mod(const unsigned __int128& a, const unsigned __int128& b) {
    const uint64_t a_low = a, a_high = a >> 64, b_low = b, b_high = b >> 64;
    unsigned __int128 low = (unsigned __int128) a_low * b_low % mod;
    unsigned __int128 mid = (unsigned __int128) a_low * b_high % mod;
	(mid += (unsigned __int128) a_high * b_low % mod) %= mod;
	unsigned __int128 high = (unsigned __int128) a_high * b_high % mod;
    mid <<= 32;
    mid %= mod;
    mid <<= 32;
    mid %= mod;
    // 经过实测，这样写也可以通过 
	high <<= 42;
	high %= mod;
	high <<= 43;
	high %= mod;
	high <<= 43;
	high %= mod;
//	high <<= 32;
//	high %= mod;
    return (low + mid + high) % mod;
}
i8 fp(i8 x, i8 n) {
	i8 r = 1;
	while (n) {
		if (n & 1) r = mul_mod(r, x);
		n >>= 1;
		x = mul_mod(x, x);
	}
	return r;
}
inline void DFT(vector<i8>& a) {
    i8 t;
    vector<i8> pre(__lg(a.size()));
    pre.back() = fp(23, (mod - 1) / a.size());
	for (int i = pre.size() - 2; i >= 0; i--)
		pre[i] = mul_mod(pre[i + 1], pre[i + 1]);
    for (int l = 2, idx = 0; l <= a.size(); l <<= 1, ++idx) {
        const i8 wn = pre[idx];
        const int l2 = l >> 1;
        vector<i8> w(l2); w.front() = 1;
        for (int i = 1; i < l2; i++) w[i] = mul_mod(wn, w[i - 1]);
        for (int i = 0; i < a.size(); i += l) {
            for (int j = 0; j < l2; ++j) {
                t = mul_mod(w[j], a[i + j + l2]);
				a[i + j + l2] = a[i + j] + mod - t, a[i + j] += t;
                if (a[i + j + l2] >= mod) a[i + j + l2] -= mod;
                if (a[i + j] >= mod) a[i + j] -= mod;
            }
        }
    }
}
inline void IDFT(vector<i8>& a) {
    i8 t;
    vector<i8> pre(__lg(a.size()));
    pre.back() = fp(fp(23, mod - 2), (mod - 1) / a.size());
	for (int i = pre.size() - 2; i >= 0; i--)
		pre[i] = mul_mod(pre[i + 1], pre[i + 1]);
    for (int l = 2, idx = 0; l <= a.size(); l <<= 1, ++idx) {
        const i8 wn = pre[idx];
        const int l2 = l >> 1;
        vector<i8> w(l2); w.front() = 1;
        for (int i = 1; i < l2; i++) w[i] = mul_mod(wn, w[i - 1]);
        for (int i = 0; i < a.size(); i += l) {
            for (int j = 0; j < l2; ++j) {
                t = mul_mod(w[j], a[i + j + l2]);
				a[i + j + l2] = a[i + j] + mod - t, a[i + j] += t;
                if (a[i + j + l2] >= mod) a[i + j + l2] -= mod;
                if (a[i + j] >= mod) a[i + j] -= mod;
            }
        }
    }
}
#define BUF_SIZE ((1 << 20) * 4)
namespace FastIO { // 粘一个之前写的 fastio 
    namespace in {
        size_t n = 0, idx = 0;
        char dat[BUF_SIZE];
        inline char gc() {
            if (idx >= n) {
                n = fread(dat, 1, BUF_SIZE, stdin);
                idx = 0;
                if (n == 0) return -1;
            }
            return dat[idx++];
        }
        template<typename T>
        inline void read(T& x) {
            x = 0;
            char ch = gc();
            while (ch < '0' || ch > '9') ch = gc();
            while (ch >= '0' && ch <= '9') {
                x = (x << 3) + (x << 1) + (ch & 15);
                ch = gc();
            }
        }
    }
    namespace out {
        size_t idx = 0;
        char dat[BUF_SIZE];
        inline void pc(char c) {
            dat[idx++] = c;
            if (idx == BUF_SIZE) {
                fwrite(dat, 1, BUF_SIZE, stdout);
                idx = 0;
            }
        }
        inline void flush() {
            if (idx) fwrite(dat, 1, idx, stdout), idx = 0;
        }
        template<typename T>
        inline void print(T x) {
            char s[24];
            int n = 0;
            do s[n++] = x % 10 | 0x30, x /= 10;
            while (x);
            while (n--) pc(s[n]);
        }
    }
}
using namespace FastIO;
int main() {
    int n, m, p;
    in::read(n), in::read(m), in::read(p);
    vector<i8> a(n + 1), b(m + 1);
    for (auto &i : a) in::read(i);
	for (auto &i : b) in::read(i);
	const int t = 1 << (__lg(n + 1 + m + 1 - 2) + 1);
    std::vector<int> rev(t, 0);
    a.resize(t); b.resize(t);
	for (int i = 1; i < t; i++) rev[i] = (rev[i >> 1] >> 1) | (i & 1) * (t >> 1);
	for (int i = 0; i < t; i++) if (i < rev[i]) swap(a[i], a[rev[i]]), swap(b[i], b[rev[i]]);
	DFT(a), DFT(b);
	for (int i = 0; i < t; i++) a[i] = mul_mod(a[i], b[i]);
	for (int i = 0; i < t; i++) if (i < rev[i]) swap(a[i], a[rev[i]]), swap(b[i], b[rev[i]]);
	IDFT(a);
	const i8 div = fp(t, mod - 2);
	for (int i = 0; i < n + m + 1; i++) {
		a[i] = mul_mod(a[i], div);
		out::print((int) (a[i] % p)); out::pc(' ');
	}
	out::flush();
    return 0;
}
```
