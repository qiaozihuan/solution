# P16157 [ICPC 2016 NAIPC] K-Inversions

### 前言：
第一次写题解，如有疏漏欢迎大家指出。

### 题意：
给出一个仅包含 $A$ 和 $B$ 的字符串，对于每个 $s[i]=A, s[j]=B$（$1 \le j < i \le n$）的组合，定义为 $k$-逆序对（$k=i-j$），让你求对于每个 $k$（$1 \le k < n$），$k$-逆序对的个数。

### 前置知识：
FFT：[FFT 的 oiwiki 介绍](https://oi-wiki.org/math/poly/fft/)。
FFT 模板题：[P3803 【模板】多项式乘法（FFT）](https://www.luogu.com.cn/problem/solution/P3803)。
  
卷积：
类似于
$$ \sum^{1\le i,j\le n}_{i+j=k}{a[i] \times b[j]}$$ 
的东西，这个东西可以方便我们在多项式中进行一些操作（在这道题我们可以用它找到多项式中代表答案的系数）。

### 思路：
我们将文中的 $n$ 定义为字符串 $s$ 的长度（也就是代码中的 $N$）。

我们设两个多项式 $f(x)$ 和 $q(x)$，对于 $f(x)$ 的构造为：
$$f(x)=  \sum_{s[i]=A, i=0}^{i<n} x^i$$
也就是如果当前字符串下标 $i$ 代表的值为 $A$ 的话，则代表 $f(x)$ 有第 $i$ 次项。

而对于 $q(x)$，则要翻转一下再存储：
$$q(x)=  \sum_{s[j]=B, j=0}^{j<n} x^{(n-j-1)}$$

因为由题意可以得出对于每个 $k$ 的 $k$-逆序对，$k=i-j$。将 $f(x)$ 与 $q(x)$ 相乘，则有：
$$\sum_{i=0}^{i\le n} \sum_{j=0}^{j\le n}  x^{n+(i-j)-1}$$
也就是 $x^{n+k-1}$，于是距离为 $k$ 的逆序对的数量，为多项式 $f(x)$ 与 $q(x)$ 相乘之后次数为 $n+k-1$ 的系数。
所以我们只要 FFT 后遍历 $k$ 即可。

以下是我的代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define double long double
const int maxn = 4e6 + 7;
string s;
int n, N;
const double pi = acos(-1);
struct CP {
    double x, y;
    CP(double xx = 0, double yy = 0){x = xx, y = yy;}
    CP operator + (CP const & B ) const{
        return {x + B.x, y + B.y};
    }
    CP operator - (CP const & B) const{
        return {x - B.x, y - B.y};
    }
    CP operator * (CP const & B) const{
        return {x * B.x - y * B.y, B.x * y + B.y * x};
    }
} f[maxn],q[maxn];
int ls = 0, rs = 0;
int Q[maxn], tr[maxn];
void fft(CP f[], bool flag){
    for (int i = 0; i < n; i++){
        if (i < tr[i]) swap(f[i], f[tr[i]]);
    }
    for (int p = 2; p <= n; p <<= 1){
        int len = p >> 1;
        CP tG(cos(2 * pi / p), sin(2 * pi / p));
        if (!flag) tG.y *=-1;
        for (int k = 0; k < n; k += p){
            CP buf(1, 0);
            for (int l = k; l < k + len; l++){
                CP tt = buf * f[len + l];
                f[len + l] = f[l] - tt;
                f[l] = f[l] + tt;
                buf = buf * tG;
            }
        }
    }
}
int main(){
    cin >> s;
    N = s.size();
    for (int i = 0; i < N; i++){
        if (s[i] ==  'A') f[i].x = 1;
        if (s[i] ==  'B') Q[i] = 1;
    }
    for (int i = 0; i < N; i++){
        q[N - i - 1].x = Q[i];
    }
    for (n = 1; n <= 2 * N; n <<= 1);

    for (int i = 0; i < n; i++) tr[i] = (tr[i >> 1] >> 1) | ((i & 1) ? n >> 1 : 0);
    fft(f, 1); fft(q, 1);
    for (int i = 0; i < n; i++) f[i] = f[i] * q[i];
    fft(f, 0);
    for (int i = 1; i < N; i++){
        cout << (int)(f[N + i - 1].x / n + 0.5) <<  "\n";
    }

    return 0;
}

```

给道和这道题差不多的题供大家练习：[P3338 [ZJOI2014] 力](https://www.luogu.com.cn/problem/P3338)。
