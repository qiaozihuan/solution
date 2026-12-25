# 算法介绍
以下内容摘自[我的文章](https://www.luogu.com.cn/article/9ck0bhaz/)。

FFT 是一种优化多项式乘法的一种算法，通常运用于高精乘、信号处理、图像处理、通信系统、音频处理还有医学上都会用到（其实还有很多运用的场景，这里没有完整列出。）

FFT 是使用分治的方法将卷积的复杂度从 $O(n^2)$ 优化到 $O(n \log n)$。

主要用到的核心思想就是：
> 多项式乘积 $C(x)=A(x) \cdot B(x)$，在点值表示下对应于逐点相乘，即 $C(\omega_n^k)=A(\omega_n^k) \cdot B(\omega_n^k)$。

这样，我们可以考虑分治，每次递归处理，最后合并得到答案。这样就是 FFT 的运算过程。

复杂度就是 $T(n)=2T(\frac{n}{2}) + O(n)=O(n \log n)$。

分治策略，具体而言：对于 $n$ 次多项式 $A(x)$，假设 $n$ 为 $2$ 的幂次（如果不足可以补 $0$），我们可以将其使用分治思想分成两部分：
* 奇数项：$A_0(x)=a_0+a_2x+a_4x^2+\dots$
* 偶数项：$A_1(x)=a_1+a_3x+a_5x^2+\dots$

那么我们可以得到 $A(x)=A_0(x^2)+x \cdot A_1(x^2)$。

在 $n$ 个单位根处求值时，使用单位根的折半定理和消去定理，即可得到我们只需要计算前 $\frac{n}{2}$ 个单位根处的值：$A(\omega_n^k)=A_0(\omega_{\frac{n}{2}}^k)+\omega_n^k \cdot A_1(\omega_{\frac{n}{2}}^k)A(\omega_n^{k+\frac{n}{2}})=A_0(\omega_{\frac{n}{2}}^k)-\omega_n^k \cdot A_1(\omega_{\frac{n}{2}}^k)$。

最终的合并我们称为蝶形运算。

具体的运算过程，举个例子，如 $8$ 点 FFT。
```
Stage 1（分组 = 2）:
x0─────(+)──→ A0  
 │      (-)──→ A1  
x4─────┘ 
 
x2─────(+)──→ B0  
 │      (-)──→ B1  
x6─────┘ 
 
x1─────(+)──→ C0  
 │      (-)──→ C1  
x5─────┘ 
 
x3─────(+)──→ D0  
 │      (-)──→ D1  
x7─────┘ 
 
Stage 2（分组 = 4）:
A0─────(+)───────→ E0  
 │      (-)─W4^0─→ E2  
B0─────┘ 
 
A1─────(+)───────→ E1  
 │      (-)─W4^1─→ E3  
B1─────┘ 
 
C0─────(+)───────→ F0  
 │      (-)─W4^0─→ F2  
D0─────┘ 
 
C1─────(+)───────→ F1  
 │      (-)─W4^1─→ F3  
D1─────┘ 
 
Stage 3（分组 = 8）:
E0─────(+)───────→ X[0]  
 │      (-)─W8^0─→ X[4]  
F0─────┘ 
 
E1─────(+)─W8^1─→ X[1]  
 │      (-)─W8^3─→ X[5]  
F1─────┘ 
 
E2─────(+)─W8^2─→ X[2]  
 │      (-)─W8^6─→ X[6]  
F2─────┘ 
 
E3─────(+)─W8^3─→ X[3]  
 │      (-)─W8^7─→ X[7]  
F3─────┘
```
# IFFT
这是将点值表示转换回系数表示的过程，与 FFT 过程类似，只需将单位根取共轭，并在最后除以 $n$。

举个例子：$8$ 点 IFFT：
```
Stage 1（分组 = 2）:
X0─────(+)──→ A0  
 │      (-)──→ A1  
X4─────┘ 
 
X2─────(+)──→ B0  
 │      (-)──→ B1  
X6─────┘ 
 
X1─────(+)──→ C0  
 │      (-)──→ C1  
X5─────┘ 
 
X3─────(+)──→ D0  
 │      (-)──→ D1  
X7─────┘ 
 
Stage 2（分组 = 4）:
A0─────(+)───────→ E0  
 │      (-)─W4^0─→ E2  
B0─────┘ 
 
A1─────(+)───────→ E1  
 │      (-)─W4^1─→ E3  
B1─────┘ 
 
C0─────(+)───────→ F0  
 │      (-)─W4^0─→ F2  
D0─────┘ 
 
C1─────(+)───────→ F1  
 │      (-)─W4^1─→ F3  
D1─────┘ 
 
Stage 3（分组 = 8）:
E0─────(+)───────→ x0 = (E0 + F0) / 8  
 │      (-)─W8^0─→ x4 = (E0 - F0) * 1 / 8  
F0─────┘ 
 
E1─────(+)─W8^-1─→ x1 = (E1 + F1 * (1+i)/√2) / 8  
 │      (-)─W8^-3─→ x5 = (E1 - F1 * (1+i)/√2) * (-1+i)/√2 / 8  
F1─────┘ 
 
E2─────(+)─W8^-2─→ x2 = (E2 + F2 * i) / 8  
 │      (-)─W8^-6─→ x6 = (E2 - F2 * i) * (-i) / 8  
F2─────┘ 
 
E3─────(+)─W8^-3─→ x3 = (E3 + F3 * (-1+i)/√2) / 8  
 │      (-)─W8^-7─→ x7 = (E3 - F3 * (-1+i)/√2) * (1-i)/√2 / 8  
F3─────┘
```
我们需要证明 IFFT 不用额外多写一份代码，也即证明：
$$
\text{IFFT}(X) = \frac{1}{n} \text{conj}(\text{FFT}(\text{conj}(X)))
$$
由 IDFT 定义（如上），两边取共轭并除以 $n$，可以得到：
$$
\frac{1}{n} \text{conj}(\text{FFT}(\text{conj}(X)))_k = x_k
$$
 欸，是不是 IDFT 就可以表示为：
$$
\text{IFFT}(X) = \frac{1}{N} \text{conj}(\text{FFT}(\text{conj}(X)))
$$
这说明~~我们不用多写一份代码了~~能省略一点代码量。
# 与 FFT 的关系
这道题和 FFT 有何关系呢？我们首先知道，FFT 能优化多项式乘法。这里如何运用呢？欸，是否可以考虑将两个数变为多项式呢？答案是肯定的。注意到对于十进制正整数 $a$，设位数从低位到高位分别为 $a_0\sim a_{n-1}$，根据位值原理，容易得到：
$$
A(x)=a_0 10^0+a_110^1+\dots
$$
这不就是多项式吗？两个数乘法不就变成了多项式乘法吗？也就是可以用 FFT 优化了啊。

如果讲得不够清晰，详见此图的示例：
```text
Stage 1（分组=2）:
A偶[4,2,0,0] → [4,4], [2,2]
A奇[3,1,0,0] → [3,3], [1,1]
 
Stage 2（分组=4）:
[4,2] + [3,1] → [6,2,4,2]
[4,2] + [3,1] → [6,2,4,2]
 
Stage 3（分组=8）:
[6,6] + [4,4] → [12,0, (4+W8·4), (4-W8·4)]
[2,2] + [2,2] → [4,0, (2+W8·2), (2-W8·2)]
```
# 正确性证明
关于 FFT 的证明，见[此文](https://www.luogu.com.cn/article/9ck0bhaz)。高精乘转换成多项式乘法的正确性相对显然。
# 代码实现
```cpp
#include <bits/stdc++.h>
using namespace std;
 
const int MAXN = 1 << 21;
const double PI = acos(-1.0);
 
struct Complex {
    double x, y;
    Complex (double _x = 0.0, double _y = 0.0) : x(_x), y(_y) {}
    Complex operator + (const Complex& b) const {
        return Complex(x + b.x, y + b.y);
    }
    Complex operator - (const Complex& b) const {
        return Complex(x - b.x, y - b.y);
    }
    Complex operator * (const Complex& b) const {
        return Complex(x * b.x - y * b.y, x * b.y + y * b.x);
    }
};
 
int rev[MAXN];
 
void init(int bit) {
    for (int i = 0; i < (1 << bit); i++)
        rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << (bit - 1));
}
 
void fft(Complex* a, int n, int inv) {
    int bit = 0;
    while ((1 << bit) < n) bit++;
    for (int i = 0; i < n; i++)
        if (i < rev[i])
            swap(a[i], a[rev[i]]);
    for (int mid = 1; mid < n; mid <<= 1) {
        Complex wn(cos(PI / mid), inv * sin(PI / mid));
        for (int i = 0; i < n; i += mid * 2) {
            Complex w(1, 0);
            for (int j = 0; j < mid; j++, w = w * wn) {
                Complex x = a[i + j], y = w * a[i + j + mid];
                a[i + j] = x + y;
                a[i + j + mid] = x - y;
            }
        }
    }
    if (inv == -1)
        for (int i = 0; i < n; i++)
            a[i].x /= n;
}
 
Complex A[MAXN], B[MAXN];
int output[MAXN];
 
int main() {
    string a, b;
    cin >> a >> b;
    int n = a.size(),  m = b.size(); 
    if (a == "0" || b == "0") {
        cout << "0" << endl;
        return 0;
    }
    for (int i = 0; i < n; i++)
        A[n - 1 - i].x = a[i] - '0';
    for (int i = 0; i < m; i++)
        B[m - 1 - i].x = b[i] - '0';
    int len = 1, bit = 0;
    while (len < n + m) {
        len <<= 1;
        bit++;
    }
    init(bit);
    fft(A, len, 1);
    fft(B, len, 1);
    for (int i = 0; i < len; i++)
        A[i] = A[i] * B[i];
    fft(A, len, -1);
    for (int i = 0; i < len; i++)
        output[i] = (int)(A[i].x + 0.5);
    for (int i = 0; i < len; i++)
        if (output[i] >= 10) {
            output[i + 1] += output[i] / 10;
            output[i] %= 10;
        }
    int high = len - 1;
    while (high >= 0 && output[high] == 0)
        high--;
    if (high < 0)
        cout << "0";
    else
        for (int i = high; i >= 0; i--)
            cout << output[i];
    cout << endl;
    return 0;
}
```
