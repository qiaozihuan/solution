出题人题解。

本题解由 @[Forever2025](https://www.luogu.com.cn/user/1413193) 和 @[Mr_RedStone](https://www.luogu.com.cn/user/766436) 共同完成。

## 思路

### Part 1：主要思路

本部分由 @[Mr_RedStone](https://www.luogu.com.cn/user/766436) 完成。

对于 $p\cdot f_{n-1}+n+n^2$ 的处理显然是简单的，考虑如何处理后面根据模数加不同项的情况。

可以假设 $n \equiv 1 \pmod 3$，一种思路是在一个矩阵中包含 $f_n,f_{n+1},f_{n+2}$。可以构造如下转移矩阵：

$$F_n=\begin{bmatrix}f_n\\f_{n+1}\\f_{n+2}\\n\\n^2\\1\\s_{n-1}\end{bmatrix}$$

其中 $s_n=\displaystyle\sum_{i=1}^nf_i$。

现在希望构造矩阵 $base$ 使得 $base\times F_n=F_{n+3}$，即：

$$base \times \begin{bmatrix}f_n\\f_{n+1}\\f_{n+2}\\n\\n^2\\1\\s_{n-1}\end{bmatrix} = \begin{bmatrix}f_{n+3}\\f_{n+4}\\f_{n+5}\\n+3\\(n+3)^2\\1\\s_{n+2}\end{bmatrix}$$

考虑每一项如何转移，由于此时 $n+3,n+4,n+5$ 模 $3$ 的余数已知，可以直接写出转移式：

$$
\begin{aligned}
f_{n+3}&=p\cdot f_{n+2}+(n+3)^2+(n+3)+q\cdot f_n\\
&=q\cdot f_n+p\cdot f_{n+2}+7n+n^2+12\\\\
f_{n+4}&=p\cdot f_{n+3}+(n+4)^2+(n+4)+q\cdot f_{n+2}\\
&=p\cdot(q\cdot f_n+p\cdot f_{n+2}+7n+n^2+12)+(n+4)^2+(n+4)+q\cdot f_{n+2}\\
&=qp\cdot f_n+(p^2+q)\cdot f_{n+2}+(7p+9)n+(p+1)n^2+(12p+20)\\\\
f_{n+5}&=p\cdot f_{n+4}+(n+5)^2+(n+5)+q\cdot f_{n+1}\\
&=qp^2\cdot f_n+q\cdot f_{n+1}+p(p^2+q)\cdot f_{n+2}+[p(7p+9)+11]n+[p(p+1)+1]n^2+[p(12p+20)+30]
\end{aligned}
$$

$f_{n+5}$ 的展开和 $f_{n+4}$ 同理，故直接给出最终每一项的系数。

由此可以构造出 $base$：

$$base=\begin{bmatrix}
q&0&p&7&1&12&0\\
qp&0&p^2+q&7p+9&p+1&12p+20&0\\
qp^2&q&p(p^2+q)&p(7p+9)+11&p(p+1)+1&p(12p+20)+30&0\\
0&0&0&1&0&3&0\\
0&0&0&6&1&9&0\\
0&0&0&0&0&1&0\\
1&1&1&0&0&0&1
\end{bmatrix}$$

最后计算 $base^k\times F_1,k=\lfloor\frac{n-1}{3}\rfloor$，再根据 $n\bmod 3$ 加一下剩余项即可。

:::info[Part 1 代码]

```cpp
//by Mr_RedStone
#include<bits/stdc++.h>
using namespace std;
int T;
long long a,b,c,p,q,n,m;

struct Matrix{
	__int128_t v[7][7];//开int128减少取模
	Matrix(){
		memset(v,0,sizeof(v));
	}
	friend Matrix operator *(const Matrix& a,const Matrix& b){
		Matrix c;
		for(int i=0;i<7;i++){
			for(int j=0;j<7;j++){
                if(a.v[i][j]==0) continue;
				for(int k=0;k<7;k++){
					c.v[i][k]+=a.v[i][j]*b.v[j][k];
    				c.v[i][j]%=m;
				}
			}
		}
		return c;
	}
}base;
Matrix fpow(Matrix a,long long b){
	Matrix ret=a;
	b--;
	while(b){
		if(b&1) ret=ret*a;
		a=a*a;
		b>>=1;
	}
	return ret;
}

void solve(){
	scanf("%lld %lld %lld %lld %lld %lld %lld",&a,&b,&c,&p,&q,&n,&m);
	
	a%=m,b%=m,c%=m,p%=m,q%=m;
	Matrix F;
	F.v[0][0]=a;
	F.v[1][0]=b;
	F.v[2][0]=c;
	F.v[3][0]=1;
	F.v[4][0]=1;
	F.v[5][0]=1;
	F.v[6][0]=0;
	
	long long x=(n-1)/3,y=n%3;
	if(n>3){
		long long t[7][7]={
			{q,0,p,7,1,12,0},
			{q*p%m,0,(p*p%m+q)%m,(7*p+9)%m,(p+1)%m,(12*p+20)%m,0},
			{q*p%m*p%m,q,p*((p*p%m+q)%m)%m,(p*((7*p+9)%m)%m+11)%m,(p*(p+1)%m+1)%m,(p*((12*p+20)%m)%m+30)%m,0},
			{0,0,0,1,0,3,0},
			{0,0,0,6,1,9,0},
			{0,0,0,0,0,1,0},
			{1,1,1,0,0,0,1},
		};
		for(int i=0;i<7;i++){
			for(int j=0;j<7;j++){
				base.v[i][j]=t[i][j];
			}
		}
		base=fpow(base,x);
		F=base*F;
	}
	
	long long ans=F.v[6][0];
	if(y==1||y==2||y==0){
		ans+=F.v[0][0];
		ans%=m;
	}
	if(y==2||y==0){
		ans+=F.v[1][0];
		ans%=m;
	}
	if(y==0){
		ans+=F.v[2][0];
		ans%=m;
	}
	printf("%lld\n",ans);
}
int main(){
	scanf("%d",&T);
	while(T--){
		solve();
	}
	return 0;
}
```

:::

### Part 2：神秘卡常科技

本部分由 @[Forever2025](https://www.luogu.com.cn/user/1413193) 完成。

#### 一、减小矩阵

没啥好说的，矩阵快速幂时间复杂度是 $O(\log{V} \cdot n^3)$ 的，当 $n$ 较小的时候能减少一维都有巨大提升。例如本题，从 $8\times 8$ 的矩阵变成 $7 \times 7$，大概快 $50 \%$。

#### 二、从矩阵乘矩阵转成向量乘矩阵

矩阵乘矩阵复杂度 $O(n^3)$，向量乘矩阵 $O(n^2)$。可以把快速幂时的 $ans$ 矩阵替换成答案向量，能快大概 $30\%$，取决于 $V$ 二进制位中 $1$ 的数量。

#### 三、快速模+减少模运算次数

模运算比乘法运算慢得多。考虑矩阵中使用 `__int128_t`，每次计算完所有位置后再取模，这个对速度提升效果最好。但其实模运算也可以优化，使用 [**Barrett Reduction**](https://www.luogu.com.cn/article/fnl7gmwb) 算法，能让模运算转化成乘法和位运算，使速度继续提升，不过需要略微改动，其本身只支持 `long long`，而且对于每个不同的 $mod$，需要预处理，不过也很快。

这三个方法优化后效果极其显著，几乎快了五倍，然后就过了。

:::info[优化后的代码]
```cpp
//by Forever2025
#include <bits/stdc++.h>
#define INLINE inline __attribute__((always_inline))
using namespace std;
typedef __int128_t i128;
typedef unsigned long long ull;
int T;
long long a, b, c, p, q, n, m;

char buf[1 << 21], *p1 = buf, *p2 = buf;
#define get_char() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
INLINE long long read()//快读
{
    long long x = 0;
    char ch = get_char();
    while (ch < '0' || ch > '9')
        ch = get_char();
    while (ch >= '0' && ch <= '9')
        x = x * 10 + (ch - '0'), ch = get_char();
    return x;
}

namespace FastMod {//快速模 Barrett Reduction
ull m, b, x;
void init(ull M) { m = M, b = ((i128)1 << 64) / m, x = ((i128)1 << 64) % M; }
INLINE ull reduce(ull a)
{
    ull q = (ull)(((i128)a * b) >> 64);
    ull r = a - q * m;
    return r >= m ? r - m : r;
}
INLINE long long MOD(i128 a) {
    return reduce(reduce(a >> 64) * x + (ull)(a));
}
}
using FastMod::MOD;
struct Matrix {//包装矩阵
    i128 v[7][7];
    Matrix() { memset(v, 0, sizeof(v)); }
    friend Matrix operator*(const Matrix& a, const Matrix& b)
    {
        Matrix c;
        for (int i = 0; i < 7; i++)
            for (int j = 0; j < 7; j++) {
                if (!a.v[i][j])
                    continue;
                for (int k = 0; k < 7; k++)
                    c.v[i][k] += a.v[i][j] * b.v[j][k];
            }
        for (int i = 0; i < 7; i++)//由于开了i128，可以延迟取模，减少取模次数
            for (int j = 0; j < 7; j++)
                c.v[i][j] = MOD(c.v[i][j]);
        return c;
    }
} base;
void APPLY(i128* vec, const Matrix& mt)//向量vec乘矩阵mt
{
    i128 res[7] = { 0 };
    for (int i = 0; i < 7; i++) 
        for (int j = 0; j < 7; j++)
            res[i] += mt.v[i][j] * vec[j];
    for (int i = 0; i < 7; i++)
        res[i] = MOD(res[i]);
    memcpy(vec, res, sizeof(res));
}
void solve()
{
    a = read(), b = read(), c = read(), p = read(), q = read(), n = read(), m = read();
    FastMod::init(m);
    a = MOD(a), b = MOD(b), c = MOD(c), p = MOD(p), q = MOD(q);
    i128 vec[7] = { a, b, c, 1, 1, 1, 0 };
    long long x = (n - 1) / 3, y = n % 3;
    if (n > 3) {
        i128 pp = MOD((i128)p * p), qp = MOD((i128)q * p);
        i128 t[7][7] = {
            { q, 0, p, 7, 1, 12, 0 },
            { qp, 0, MOD(pp + q), MOD((i128)7 * p + 9), MOD((i128)p + 1), MOD((i128)12 * p + 20), 0 },
            { MOD(qp * p), q, MOD(p * MOD(pp + q)), MOD(p * MOD((i128)7 * p + 9) + 11), MOD(p * MOD((i128)p + 1) + 1), MOD(p * MOD((i128)12 * p + 20) + 30), 0 },
            { 0, 0, 0, 1, 0, 3, 0 }, { 0, 0, 0, 6, 1, 9, 0 }, { 0, 0, 0, 0, 0, 1, 0 }, { 1, 1, 1, 0, 0, 0, 1 }
        };

        //将原本的快速幂fpow(base,x)转换为枚举x二进制下的每一位，然后乘起来
        //从量级上来看是相同的，都是log2(x)*7^3，但这种实现最优情况下可以快一倍
        //这是因为fpow实现中每次出现x的二进制位为1时执行了两次矩阵乘法，而这里只有一次
        for (int i = 0; i < 7; i++)
            for (int j = 0; j < 7; j++)
                base.v[i][j] = t[i][j];
        while (x) {
            if (x & 1)
                APPLY(vec, base);
            base = base * base;
            x >>= 1;
        }
    } 
    long long ans = (long long)vec[6];
    if (y == 1 || y == 2 || y == 0)
        ans = MOD(ans + vec[0]);
    if (y == 2 || y == 0)
        ans = MOD(ans + vec[1]);
    if (y == 0)
        ans = MOD(ans + vec[2]);
    printf("%lld\n", ans);
}
int main()
{
    int T_cnt = read();
    while (T_cnt--)
        solve();
    return 0;
}
```
:::

## 后记

实测在 `C++17` 下开启 O2 优化，使用 $7\times7$ 矩阵和快速模 $+$ 延迟取模即可通过本题（甚至不需要快读快写）。

:::info[代码]
```cpp
//by Mr_RedStone
#include<bits/stdc++.h>
using namespace std;
int T;
long long a,b,c,p,q,n,m;

namespace FMOD{//快速模
	long long m,b;
	void init(long long M){
		m=M;
		b=((__int128_t)1<<64)/m;
	}
	inline long long MOD(__int128_t a){
		long long q=(a*b)>>64;
		long long r=a-(__int128_t)q*m;
		return r>=m?r-m:r;
	}
}
using FMOD::MOD;

struct Matrix{
	__int128_t v[7][7];//开int128减少取模
	Matrix(){
		memset(v,0,sizeof(v));
	}
	friend Matrix operator *(const Matrix& a,const Matrix& b){
		Matrix c;
		for(int i=0;i<7;i++){
			for(int j=0;j<7;j++){
                if(a.v[i][j]==0) continue;
				for(int k=0;k<7;k++){
					c.v[i][k]+=a.v[i][j]*b.v[j][k];
 				}
			}
		}
		for(int i=0;i<7;i++){//延迟取模
			for(int j=0;j<7;j++){
				c.v[i][j]=MOD(c.v[i][j]);
			}
		}
		return c;
	}
}base;
Matrix fpow(Matrix a,long long b){
	Matrix ret=a;
	b--;
	while(b){
		if(b&1) ret=ret*a;
		a=a*a;
		b>>=1;
	}
	return ret;
}

void solve(){
	scanf("%lld %lld %lld %lld %lld %lld %lld",&a,&b,&c,&p,&q,&n,&m);
	FMOD::init(m);
	
	a=MOD(a),b=MOD(b),c=MOD(c),p=MOD(p),q=MOD(q);
	Matrix F;
	F.v[0][0]=a;
	F.v[1][0]=b;
	F.v[2][0]=c;
	F.v[3][0]=1;
	F.v[4][0]=1;
	F.v[5][0]=1;
	F.v[6][0]=0;
	
	long long x=(n-1)/3,y=n%3;
	if(n>3){
		long long qp=MOD(q*p),p2=MOD(p*p),p3=MOD(7*p+9),p4=MOD(p+1),p5=MOD(12*p+20);
		long long t[7][7]={
			{q,0,p,7,1,12,0},
			{qp,0,MOD(p2+q),p3,p4,p5,0},
			{MOD(qp*p),q,MOD(MOD(p2+q)*p),MOD(MOD(p*p3)+11),MOD(MOD(p*p4)+1),MOD(MOD(p*p5)+30),0},
			{0,0,0,1,0,3,0},
			{0,0,0,6,1,9,0},
			{0,0,0,0,0,1,0},
			{1,1,1,0,0,0,1},
		};
		for(int i=0;i<7;i++){
			for(int j=0;j<7;j++){
				base.v[i][j]=t[i][j];
			}
		}
		base=fpow(base,x);
		F=base*F;
	}
	
	long long ans=F.v[6][0];
	if(y==1||y==2||y==0) ans=MOD(ans+F.v[0][0]);
	if(y==2||y==0) ans=MOD(ans+F.v[1][0]);
	if(y==0) ans=MOD(ans+F.v[2][0]);
	printf("%lld\n",ans);
}
int main(){
	scanf("%d",&T);
	while(T--){
		solve();
	}
	return 0;
}
```
:::
