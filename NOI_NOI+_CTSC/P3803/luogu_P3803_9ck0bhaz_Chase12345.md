# 前置知识
## 复数
[复数](https://baike.baidu.com/item/%E5%A4%8D%E6%95%B0/254365)是形如 $a+bi$ 一类的数，其中 $a,b \in \mathbb{R},i=\sqrt {-1}$。

我们可以抽象地将复数理解为[复平面](https://baike.baidu.com/item/%E5%A4%8D%E6%95%B0%E5%B9%B3%E9%9D%A2/1650195)上的点，或者向量。

对于复数 $z=a+bi$，我们定义它的模长 $|z|$ 就是 $A$ 在复平面上距离原点的距离，也即 $|z|=\sqrt{a^2+b^2}$。

定义一个复数 $z=a+bi$，它的复共轭 $\overline{z}$ 为 $\overline{z}=a-bi$，这一点在后面会用到。

而复数[辐角](https://baike.baidu.com/item/%E8%BE%90%E8%A7%92/3340380)是指复数在复平面上对应的向量与正实轴之间的夹角。

如果你学过[向量](https://baike.baidu.com/item/%E5%90%91%E9%87%8F/1396519)，那么复数的加法、减法都可以使用[平行四边形定则](https://baike.baidu.com/item/%E5%B9%B3%E8%A1%8C%E5%9B%9B%E8%BE%B9%E5%BD%A2%E5%AE%9A%E5%88%99/7534360)或[三角形法则](https://baike.baidu.com/item/%E4%B8%89%E8%A7%92%E5%BD%A2%E6%B3%95%E5%88%99/2054838)写出。

如果你没有学过，可以在我贴心提供的链接中学习。

复数的乘法如果使用代数的话就是 $(a+bi)(c+di)=(ac-bd)+(ad+bc)i$，在几何意义下就是模长相乘，辐角相加，这一点容易证明。

而复数的除法可以类比二次根式的化简，使用复共轭进行分母有理化即可。
## 单位根
我们称满足 $\omega^n=1$ 的复数 $\omega$ 称为 $n$ 次[单位根](https://baike.baidu.com/item/%E5%8D%95%E4%BD%8D%E6%A0%B9/10927387)。在复平面上，它们均匀地分布在[单位圆](https://baike.baidu.com/item/%E5%8D%95%E4%BD%8D%E5%9C%86/2487023)上。

我们定义主 $n$ 次单位根为：$\omega_n=e^{\frac{2\pi i}{n}}$，其它单位根可以表示为 $\omega_n^k$，其中 $k \in [0,n-1]$。

单位根有以下性质：
* $\omega_n^{k+n}=\omega_n^k$
* $\omega_n^{k+\frac{n}{2}}=-\omega_n^k$，当 $n$ 为偶数。
* $\omega_{dn}^{dk}=\omega_n^k$，其中 $d \in \mathbb{N^+}$。
* $\left(\omega_n^k\right)^2=\omega_{\frac{n}{2}}^{k}$，当 $n$ 为偶数。

## 多项式的表示
通常而言，我们使用形如：
$$
A(x)=a_0x^0+a_1x^1+\cdots+a_{n-1}x^{n-1}
$$
来表示一个多项式，这被称为系数表示法。

而我们要用的 FFT 是使用点值表示法的，而点值表示法，具体而言，通过多项式在 $n$ 个不同点的取值来表示多项式。即给出 $n$ 个点对 $(x_0,A(x_0)),(x_1,A(x_1)),\dots,(x_{n-1},A(x_{n-1}))$ 来表示这个多项式。

# DFT

## DFT 的定义
对于多项式 $A(x)$，我们定义它的 DFT 为在 $n$ 个 $n$ 次单位根处的取值：
$$
y_k=A(\omega_n^k)=\sum_{j=0}^{n-1} a_j \omega_n^{kj}
$$
其中 $k \in [0,n-1]$。

我们定义其逆 DFT 为
$$
a_j=\frac{1}{n} \sum_{k=0}^{n-1} y_k \omega_n^{-kj}
$$
其中 $j \in [0,n-1]$。

而 DFT 其实也可以表示为矩阵乘法，$y=F_na$，其中 $F_n$ 为 DFT 矩阵，其元素为 $(F_n)_{j,k}=\omega_n^{jk}$。

关于矩阵的一些内容，可以参考[我的文章](https://www.luogu.com.cn/article/bxgapter)。
## 逆 DFT
逆 DFT 的公式是：
$$
a_j = \frac{1}{n} \sum_{k=0}^{n-1} y_k \omega_n^{-kj}, \quad j = 0, 1, \dots, n-1 
$$
正确性证明在后面，这里不过多赘述。
# 循环卷积
对于两个序列 $a$ 和 $b$，定义它们的循环卷积 $c$ 为 $c_k=\sum_{j=0}^{k} a_j b_{k-j}$。

而[卷积定理](https://baike.baidu.com/item/%E5%8D%B7%E7%A7%AF%E5%AE%9A%E7%90%86/10440902)说明的是时域卷积定理即时域内的卷积对应频域内的乘积，即 $\mathcal{F}(a*b)=\mathcal{F}(a) \cdot \mathcal{F}(b)$。这也是 FFT 里面最重要的一个定义。通过矩阵表示法即可证明。

而容易知道的一点是：两个多项式的乘积的系数就是它们的系数的卷积。这个是 FFT 里面需要用到的性质。
# 本题的算法介绍（FFT）
讲完以上内容，终于来到了 FFT 了。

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

# 逆 FFT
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

# 正确性证明
## 证明 DFT 的正交性

定义 DFT 的矩阵 $F_n$ 的元素为 $(F_n)_{j,k}=\omega_n^{jk}$，要证明：
$$
\sum_{k=0}^{n-1} \omega_n^{pk} \overline{\omega_n^{qk}}=n \delta_{pq}
$$
证明如下：
* 当 $p=q$ 时，$\omega_n^{(p-q)k}=1$，则结果为 $1$。
* 当 $p \neq q$ 时，可以用等比数列求和，由于 $\omega_n^n=1$，所以可以得到：

$$
\sum_{k=0}^{n-1} \omega_n^{(p-q)k}=\frac{1-\omega_n^{(p-q)n}}{1-\omega_n^{p-q}}=0
$$
证毕。

## IDFT 正确性证明
IDFT 的公式是：
$$
a_j = \frac{1}{n} \sum_{k=0}^{n-1} y_k \omega_n^{-kj}, \quad j = 0, 1, \dots, n-1 
$$
我们需要证明它的还原性。

将 DFT 的表达式代入 IDFT，可以得到：
$$
a_j^{'}=\frac{1}{n} \sum_{k=0}^{n-1} \left(\sum_{p=0}^{n-1} a_p \omega_n^{kp}\right) \omega_n^{-kj}
$$
显然可以交换求和顺序，之后利用正交性：
$$
a_j'=\sum_{p=0}^{n-1} a_p \left(\frac{1}{n} \sum_{k=0}^{n-1} \omega_n^{k(p-j)}\right)=a_j
$$
当 $p=j$ 时非 $0$。

证毕。

## IFFT 的共轭对称性的证明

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
# 合并部分的图例
上面如果讲得不太详细，这里给出图例：
```
Stage 1（分组 = 2）：
x0──┬──(+)──→ A0  
    │   (-)──→ A1  
x4──┘  
 
x2──┬──(+)──→ B0  
    │   (-)──→ B1  
x6──┘  
 
x1──┬──(+)──→ C0  
    │   (-)──→ C1  
x5──┘  
 
x3──┬──(+)──→ D0  
    │   (-)──→ D1  
x7──┘

Stage 2（分组 = 4）：
A0──┬──(+)───────→ E0  
    │   (-)─W4^0─→ E2  
B0──┘  
 
A1──┬──(+)───────→ E1  
    │   (-)─W4^1─→ E3  
B1──┘  
 
C0──┬──(+)───────→ F0  
    │   (-)─W4^0─→ F2  
D0──┘  
 
C1──┬──(+)───────→ F1  
    │   (-)─W4^1─→ F3  
D1──┘

Stage 3（分组 = 8）：
E0──┬──(+)──────────→ X[0]  
    │   (-)─W8^0────→ X[4]  
F0──┘  
 
E1──┬──(+)─W8^1────→ X[1]  
    │   (-)─W8^3────→ X[5]  
F1──┘  
 
E2──┬──(+)─W8^2────→ X[2]  
    │   (-)─W8^6────→ X[6]  
F2──┘  
 
E3──┬──(+)─W8^3────→ X[3]  
    │   (-)─W8^7────→ X[7]  
F3──┘  
```

# 代码实现
大概步骤是：先使用 FFT 将多项式 $A$ 和 $B$ 化为点值表示，之后将点值相乘得到乘积多项式 $C$ 的点值表示，最后对 $C$ 进行逆 FFT 即可得到 $C$ 的系数表示法。

代码虽然长，但是不难理解。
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
    for (int i = 0; i < (1 << bit); i++) {
        rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << (bit - 1));
    }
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
    int n, m;
    scanf("%d%d", &n, &m);
    for (int i = 0; i <= n; i++) {
        double x;
        scanf("%lf", &x);
        A[i].x = x;
    }
    for (int i = 0; i <= m; i++) {
        double x;
        scanf("%lf", &x);
        B[i].x = x;
    }
    int len = 1, bit = 0;
    while (len <= n + m) {
        len <<= 1;
        bit++;
    }
    init(bit);
    fft(A, len, 1);
    fft(B, len, 1);
    for (int i = 0; i < len; i++)
        A[i] = A[i] * B[i];
    fft(A, len, -1); 
    for (int i = 0; i <= n + m; i++)
        printf("%d ", (int)(A[i].x + 0.5)); 
    return 0;
}
```
# 扩展到复数域
其实代码中我加了复数的运算，除了 FFT 中的运算，更多的是想要加入到复数 FFT。主要是由于你 FFT 中有运算了，你还不如再写一点东西扩展到复数域岂不美哉？
# 应用
FFT 的应用有许多的内容。

举个例子，[P1919](https://www.luogu.com.cn/problem/P1919) 高精度乘法。

回顾以前的高精乘，确实是

参考代码：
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

# Update:
原本 FFT 的篇幅过于小，现在增加了 FFT 和 IFFT 的运行过程和示例，并增加了 DFT、IDFT、FFT、IFFT 的正确性证明。
