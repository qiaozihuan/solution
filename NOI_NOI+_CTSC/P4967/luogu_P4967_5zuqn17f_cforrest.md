提供一个好写且不费脑的能过的卡常做法。当然还是建议学习一下正解。

简单地分析题例给的图可以得到
$$\begin{aligned}
x_n&=2x_{n-1}+2y_{n-1}+3(2^{n-1}-1)+1,\\
y_n&=x_{n-1}+2y_{n-1}+(2^{n-1}-1).
\end{aligned}$$
故而设 
$$z_n=2^n-1$$
则有
$$
\left(\begin{matrix}x_n\\y_n\\z_n\end{matrix}\right)=\left(\begin{matrix}2&2&3\\1&2&1\\0&0&2\end{matrix}\right)\left(\begin{matrix}x_{n-1}\\y_{n-1}\\z_{n-1}\end{matrix}\right)+\left(\begin{matrix}1\\0\\1\end{matrix}\right).
$$
初始条件为
$$
\left(\begin{matrix}x_0\\y_0\\z_0\end{matrix}\right)=\left(\begin{matrix}0\\0\\0\end{matrix}\right).
$$
记这个线性变换为 
$$
T:\mathbb F_p^3\rightarrow\mathbb F_p^3,
$$
问题即求
$$
T^n({\bf 0})
$$
的第一个分量。这直接用快速幂求就好。观察到 $n$ 很大，写个大数类，能够完成判零、判奇偶性、减半，即可支持快速幂。

卡常： ```__int128_t``` + 循环展开。再吸口氧，就过了。（其实并没有卡，我本来就打算这么写）

```cpp
#include <iostream>
#include <fstream>
#include <algorithm>
#include <climits>
#include <cmath>
#include <cstdlib>
#include <cstring>
#include <utility>
#include <array>
#include <vector>
#include <deque>
#include <list>
#include <stack>
#include <queue>
#include <set>
#include <unordered_set>
#include <map>
#include <unordered_map>
#include <tuple>
#include <bitset>
#include <functional>
#include <numeric>
#include <stdio.h>
#include <random>
using namespace std;
#define fast_io ios::sync_with_stdio(false), cin.tie(nullptr)

constexpr unsigned long long M = 9223372036854775783;

struct Vector {
    unsigned long long vec[3];
    Vector operator+(const Vector& rhs) const {
        return {
            (vec[0]+rhs.vec[0])%M,
            (vec[1]+rhs.vec[1])%M,
            (vec[2]+rhs.vec[2])%M
        };
    }
};

struct Matrix {
    unsigned long long mat[9];
    Matrix operator*(const Matrix& rhs) const {
        return {
            (unsigned long long)(((__uint128_t)mat[0]*rhs.mat[0]+(__uint128_t)mat[1]*rhs.mat[3]+(__uint128_t)mat[2]*rhs.mat[6])%M),
            (unsigned long long)(((__uint128_t)mat[0]*rhs.mat[1]+(__uint128_t)mat[1]*rhs.mat[4]+(__uint128_t)mat[2]*rhs.mat[7])%M),
            (unsigned long long)(((__uint128_t)mat[0]*rhs.mat[2]+(__uint128_t)mat[1]*rhs.mat[5]+(__uint128_t)mat[2]*rhs.mat[8])%M),
            (unsigned long long)(((__uint128_t)mat[3]*rhs.mat[0]+(__uint128_t)mat[4]*rhs.mat[3]+(__uint128_t)mat[5]*rhs.mat[6])%M),
            (unsigned long long)(((__uint128_t)mat[3]*rhs.mat[1]+(__uint128_t)mat[4]*rhs.mat[4]+(__uint128_t)mat[5]*rhs.mat[7])%M),
            (unsigned long long)(((__uint128_t)mat[3]*rhs.mat[2]+(__uint128_t)mat[4]*rhs.mat[5]+(__uint128_t)mat[5]*rhs.mat[8])%M),
            (unsigned long long)(((__uint128_t)mat[6]*rhs.mat[0]+(__uint128_t)mat[7]*rhs.mat[3]+(__uint128_t)mat[8]*rhs.mat[6])%M),
            (unsigned long long)(((__uint128_t)mat[6]*rhs.mat[1]+(__uint128_t)mat[7]*rhs.mat[4]+(__uint128_t)mat[8]*rhs.mat[7])%M),
            (unsigned long long)(((__uint128_t)mat[6]*rhs.mat[2]+(__uint128_t)mat[7]*rhs.mat[5]+(__uint128_t)mat[8]*rhs.mat[8])%M)
        };  
    }
    Vector operator*(const Vector& rhs) const {
        return {
            (unsigned long long)(((__uint128_t)mat[0]*rhs.vec[0]+(__uint128_t)mat[1]*rhs.vec[1]+(__uint128_t)mat[2]*rhs.vec[2])%M),
            (unsigned long long)(((__uint128_t)mat[3]*rhs.vec[0]+(__uint128_t)mat[4]*rhs.vec[1]+(__uint128_t)mat[5]*rhs.vec[2])%M),
            (unsigned long long)(((__uint128_t)mat[6]*rhs.vec[0]+(__uint128_t)mat[7]*rhs.vec[1]+(__uint128_t)mat[8]*rhs.vec[2])%M)
        };
    }
};

struct Operator {
    Matrix A;
    Vector b;
    Operator operator*(const Operator& rhs) const {
        return { A*rhs.A, A*rhs.b+b };
    }
    unsigned long long eval() const {
        return b.vec[0];
    }
};

struct BigNum {
    int m, num[2510];
    BigNum(const string& s): m((s.size()-1)/4+1), num{} {
        int n = s.size();
        for (int i = 0; i<n; ++i) {
            num[(n-i-1)/4] *= 10;
            num[(n-i-1)/4] += s[i]-'0';
        }
    } 
    operator bool() const {
        return m;
    }
    bool is_odd() const {
        return num[0]&1;
    }
    void half() {
        for (int i = m-1, cr = 0; i>=0; --i) {
            num[i] += cr*10000;
            cr = num[i]&1;
            num[i] >>= 1;
        }
        if (!num[m-1]) --m;
    }
};

int main() {
#ifndef ONLINE_JUDGE
    freopen("data.in", "r", stdin);
#endif
    fast_io;
    string s; cin >> s;
    BigNum n(s);
    Operator res{
        (Matrix){ 1, 0, 0, 0, 1, 0, 0, 0, 1 },
        (Vector){ 0, 0, 0 }
    };
    Operator po{
        (Matrix){ 2, 2, 3, 1, 2, 1, 0, 0, 2 },
        (Vector){ 1, 0, 1 }
    };
    while (n) {
        if (n.is_odd()) res = res*po;
        po = po*po;
        n.half();
    }
    printf("%llu", res.eval());
    return 0;
}
```

最大点 70ms 擦线过。
