# P17080 「Miku × Nene」共鸣序列 题解

~~矩阵快速幂照样能跑到飞起的好吗~~


## 形式化题意
题目给出线性递推关系 $f_i = p \times f_{i - 1} + q \times f_{i - 2}$，要求
$$S_n = p \times q \times \sum_{i = 0}^{n}\sum_{j = 0}^{n - i}f_if_j$$

## 转化式子
线性递推，再看一眼数据范围，一眼矩阵快速幂啊。 ~~因为我们好像只会矩阵快速幂。~~ 所以现在 $f_i$ 能 $O(\log n)$ 求出了，可是题目要求的是一个双重求和。

令
$$D_n = \sum_{i = 0}^{n}f_{n - i}f_i$$
所以
$$S_n = pq\sum_{i = 0}^{n}D_{i}$$

如果能线性递推 $D_i$ 此问题即可解决。

现在展开 $D_n$，注意 $f_1$ 与 $f_0$ 不能展开，得直接用。
$$
\begin{aligned}
D_n &= \sum_{i = 0}^{n - 2}f_{n - i}f_i + f_1f_{n - 1} + f_0f_n \\
&= \sum_{i = 0}^{n - 2}f_i(pf_{n - i - 1} + qf_{n - i - 2}) + f_1f_{n - 1} + f_0f_n \\
&= p\sum_{i = 0}^{n - 1}f_if_{n - i - 1} - pf_{n - 1}f_0 + q\sum_{i = 0}^{n - 2}f_if_{n - i - 2} + f_1f_{n - 1} + f_0f_n \\
&= pD_{n - 1} + qD_{n - 2} + f_1f_{n - 1} - pf_0f_{n - 1} + f_0(pf_{n - 1} + qf_{n - 2}) \\
&= pD_{n - 1} + qD_{n - 2} + f_1f_{n - 1} + qf_0f_{n - 2}
\end{aligned}
$$
## 设计状态向量
先把需要递推的列出来 $S_n = S_{n - 1} + D_n$，$D_n = pD_{n - 1} + qD_{n - 2} + f_1f_{n - 1} + qf_0f_{n - 2}$，$f_n = pf_{n - 1} + qf_{n - 2}$。

设计状态向量
$$V_n = 
\begin{bmatrix}
S_n \\
D_n \\
D_{n - 1} \\
f_n \\
f_{n - 1}
\end{bmatrix}$$
根据递推式得到转移矩阵
$$W = 
\begin{bmatrix}
1 & p & q & f_1 & qf_0 \\
0 & p & q & f_1 & qf_0 \\
0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & p & q \\
0 & 0 & 1 & 0 & 0
\end{bmatrix}$$
确定初始状态
$$V_1 = 
\begin{bmatrix}
f^2_0 + 2f_0f_1 \\
2f_0f_1 \\
f^2_0 \\
f_1 \\
f_0
\end{bmatrix}$$
矩阵快速幂
$$V_n = W^{n - 1} \cdot V_1$$

## 卡常 + 玄学
最明显的，一次矩阵乘法取模次数可以降到 `36` 次，可以加快读快输，仅在必要时使用 `long long`，写一个原地矩阵乘的函数。

现在已经能够通过了，不吸氧最慢点 `970ms` 左右。

考虑让编译器发力，现在瓶颈在于矩阵乘法的取模。

原本不是要多开一个数组记录答案吗，现在先记录，记录进去时不取模，算完后统一取模，详见代码。
```cpp
#include <bits/stdc++.h>
#define ll long long
#define inf (int)1e9
#define ios ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
using namespace std;
const int mod = 998244353;
struct mat{
	int a[5][5] = {};
	mat(bool flag = false){ // flag = true 为构造单位矩阵
		if(flag)for(int i = 0;i < 5;i ++)a[i][i] = 1;
	}
	void init(int *b){ // 通过数组构造矩阵
		for(int i = 0;i < 5;i ++)for(int j = 0;j < 5;j ++){
			a[i][j] = b[i * 5 + j];
		}
	}
	mat operator * (const mat &other) const { // 重载运算符
        mat res;
        ll tmp[5][5] = {};
        for(int i = 0;i < 5;i ++){
            for(int j = 0;j < 5;j ++){
                ll now = 0;
                for(int k = 0;k < 5;k ++)now += (ll)a[i][k] * other.a[k][j];
                tmp[i][j] = now; // 注意这里不做取模
            }
        }
        
        for(int i = 0;i < 5;i ++){
            for(int j = 0;j < 5;j ++){
                res.a[i][j] = tmp[i][j] % mod; // 这里取模
            }
        }
        return res;
    }
    void _mul(const mat &other){ // 原地乘法
        ll tmp[5][5] = {};
        for(int i = 0;i < 5;i ++){
            for(int j = 0;j < 5;j ++){
                ll now = 0;
                for(int k = 0;k < 5;k ++)now += (ll)a[i][k] * other.a[k][j];
                tmp[i][j] = now; // 同上
            }
        }
        
        for(int i = 0;i < 5;i ++){
            for(int j = 0;j < 5;j ++){
                a[i][j] = tmp[i][j] % mod;
            }
        }
    }
};
mat qpow(mat a, ll k){
	mat res(true);
	while(k){
		if(k & 1)res._mul(a);
		a._mul(a);
		k >>= 1;
	}
	return res;
}
namespace IO{
    const int BUFFER_SIZE = 1 << 20;
    char ibuf[BUFFER_SIZE], *iS = ibuf, *iT = ibuf;
    #define getchar() (iS == iT ? (iT = (iS = ibuf) + fread(ibuf, 1, BUFFER_SIZE, stdin), (iS == iT ? EOF : *iS ++)) : *iS ++)
    char obuf[BUFFER_SIZE], *oS = obuf, *oT = oS + BUFFER_SIZE;
    #define putchar(c) (oS == oT ? (fwrite(obuf, 1, BUFFER_SIZE, stdout), oS = obuf, *oS ++ = (c)) : *oS ++ = (c))
    template<typename T>
    T read(){
        T x = 0, f = 1;
        char c = getchar();
        while(c < '0' || c > '9'){
            if(c == '-')f = -1;
            c = getchar();
        }
        while(c >= '0' && c <= '9'){
            x = (x << 1) + (x << 3) + (c ^ 48);
            c = getchar();
        }
        return x * f;
    }
    void readString(string &s){
	    s.clear(); s.reserve(1 << 20);
	    char c = getchar();
	    while(c == ' ' || c == '\n' || c == '\r' || c == '\t')c = getchar();
	    while(c != ' ' && c != '\n' && c != '\r' && c != '\t' && c != EOF){
	        s.push_back(c);
	        c = getchar();
	    }
	}
    void readLine(string &s){
    	s.clear(); s.reserve(1 << 20);
        char c = getchar();
        while(c == '\n' || c == '\r')c = getchar();
        while(c != '\n' && c != '\r' && c != EOF){
            s.push_back(c);
            c = getchar();
        }
    }
    template<typename T>
    void write(T x){
        if(x < 0){
            putchar('-');
            x = -x;
        }
        if(x > 9)write(x / 10);
        putchar(x % 10 + '0');
    }
    void writeString(const string &s){
        for(char c : s)putchar(c);
    }
    void flush(){
        fwrite(obuf, 1, oS - obuf, stdout);
        oS = obuf;
    }
}
/*
用法：
int n; long long m;
int k = IO::read<int>(); long long q = IO::read<long long>();
输出完成后要 flush();
*/
using namespace IO;
signed main(){
    int T = read<int>();
    while(T --){
    	ll a, b, p, q, n;
    	a = read<ll>(); b = read<ll>(); p = read<ll>(); q = read<ll>(); n = read<ll>();
    	int _W[] = {
    		1, p, q, b, a * q % mod,
    		0, p, q, b, a * q % mod,
    		0, 1, 0, 0, 0,
    		0, 0, 0, p, q,
    		0, 0, 0, 1, 0,
    	};
    	mat W; W.init(_W);
    	int _Vstart[] = {
    		(a * a + 2 * a * b) % mod, 0, 0, 0, 0,
    		2 * a * b % mod, 0, 0, 0, 0,
    		a * a % mod, 0, 0, 0, 0,
    		b, 0, 0, 0, 0,
    		a, 0, 0, 0, 0,
    	};
    	mat Vstart; Vstart.init(_Vstart);
    	mat res = qpow(W, n - 1) * Vstart;
    	write(res.a[0][0] * p % mod * q % mod);
    	putchar('\n');
    }
    flush();
    return 0;
}
```
不吸氧最慢点来到 `600ms` 左右，据我们老师所说大概是因为什么 `cpu` 有多余的核并行计算之类的。~我还是不太理解为啥。~
