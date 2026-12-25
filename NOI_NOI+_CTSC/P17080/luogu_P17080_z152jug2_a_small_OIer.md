[P17080 「Miku × Nene」共鸣序列](https://www.luogu.com.cn/problem/P17080)

也是顺利地卡常失败了，赛时只拿下了 $70$ 分。

## 题意简述
给定序列 $f$，满足 $f_0=a,\ f_1=b$，且对于 $i\ge2$，$f_i=p f_{i-1}+q f_{i-2}$。求 $pq\sum_{i=0}^n\sum_{j=0}^{n-i}f_i f_j$。

## 思路

我们要计算 $ans=pq\sum_{i=0}^n\sum_{j=0}^{n-i}f_i f_j$。

其中的序列 $f$ 满足：
$$
f_0=a,\ f_1=b,\ f_i = p f_{i-1}+q f_{i-2}\ (i\ge 2)
$$

令前缀和 $S_k=\sum\limits_{j=0}^k f_j$，那么上述求和可以写成
$$
U_n = \sum_{i=0}^n f_i S_{n-i}
$$

直接按照定义计算 $f_i$ 与 $S_i$ 直到 $n$，然后双重循环累加 $f_i S_{n-i}$，时间复杂度 $O(Tn)$，成功拿下 $40$ 分。

考虑优化，我们需要将 $U_n$ 的递推线性化，使得状态向量只包含与 $n$ 相关的少量信息，并能用矩阵乘法从 $n$ 步推出 $n+1$ 步。

我们维护一个五维向量：

$$V_n = \begin{bmatrix}
f_n \\
f_{n-1} \\
S_n \\
U_n \\
U_{n-1}
\end{bmatrix}$$

其中 $S_n = \sum\limits_{i=0}^n f_i$，$U_n = \sum\limits_{i=0}^n f_i S_{n-i}$。

### 转移推导

我们要构造转移矩阵 $T$，使得 $V_{n+1} = T\cdot V_n$。

前两个分量直接由递推式看出：$f_{n+1} = p f_n + q f_{n-1}$ 和 $f_n = f_n$（旧$f_n$变为新的$f_{(n+1)-1}$）。

第三个分量前缀和：$S_{n+1} = S_n + f_{n+1} = p f_n + q f_{n-1} + S_n.$

第四、五个分量 $U_n$ 的递推，经过整理可以得到：
  $$
  U_{n+1} = p U_n + q U_{n-1} + a p f_n + a q f_{n-1} + (a+b-p a) S_n
  $$
  该式的推导可以利用 $f$ 的线性递推对 $U_n$ 的定义进行拆项，这里直接给出结论：在模意义下左右展开相等。

因此 $5\times 5$ 的转移矩阵 $T$ 为：
$$
T = 
\begin{bmatrix}
p & q & 0 & 0 & 0 \\
1 & 0 & 0 & 0 & 0 \\
p & q & 1 & 0 & 0 \\
a p & a q & a+b-p a & p & q \\
0 & 0 & 0 & 1 & 0
\end{bmatrix}
$$

### 特判

当 $n=1$ 时，可以手动写出：
$$
V_1 = 
\begin{bmatrix}
f_1 \\
f_0 \\
S_1 \\
U_1 \\
U_0
\end{bmatrix}
=
\begin{bmatrix}
b \\
a \\
a+b \\
a^2 + 2ab \\
a^2
\end{bmatrix}
$$

（其中 $U_0 = f_0 S_0 = a\cdot a = a^2$，$U_1 = f_0 S_1 + f_1 S_0 = a(a+b) + b\cdot a = a^2+2ab$。）

对于 $n\ge 2$ 的询问：使用矩阵快速幂计算 $T^{n-1}$，答案即为 $V_n = T^{n-1} \cdot V_1$。

## 复杂度分析

单次询问矩阵快速幂需要进行 $O(\log n)$ 次 $5\times5$ 矩阵乘法，常数很小。  

总时间复杂度 $O(T\cdot 5^3 \log n) \approx O(T \log n)$。

空间复杂度 $O(1)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define P 998244353
#define N 6
using namespace std;
typedef long long LL;
//十年OI一场空，不开long long见祖宗
int T;
LL a , b , p , q , n;
struct Matrix{
	int n;
	LL a[N][N];
	inline void clean(){
		memset(a , 0 , sizeof(a));
	}
	inline void build(){
		clean();
		for(int i = 1 ; i <= n ; ++i)
			a[i][i] = 1;
	}
};
Matrix operator *(const Matrix &x , const Matrix &y) {
    Matrix res;
    res.n = x.n;
    for(int i = 1 ; i <= x.n ; ++i) {
        for(int j = 1 ; j <= x.n ; ++j) {
            LL sum = 0;
            for(int k = 1 ; k <= x.n ; ++k)
                sum += x.a[i][k] * y.a[k][j];
            res.a[i][j] = sum % P;
        }
    }
    return res;
}
Matrix qp(Matrix a , LL k){
	Matrix res;
	res.n = a.n;
	res.build();
	for(; k ; k >>= 1){
		if(k & 1)
			res = res * a;
		a = a * a;
	}
	return res;
}
int main(){
	//ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	scanf("%d" , &T);
	while(T--){
		scanf("%lld%lld%lld%lld%lld" , &a , &b , &p , &q , &n);
		if(n == 0){
			LL ans = p * q % P * a % P * a % P;
			printf("%lld\n" , ans);
			//cout << ans << '\n';
			continue;
		}
		if(n == 1){
			LL U1 = (a * a + 2LL * a % P * b) % P;
			LL ans = p * q % P * U1 % P;
			printf("%lld\n" , ans);
			//cout << ans << '\n';
			continue;
		}
		Matrix num;
		num.n = 5;
		num.clean();
		num.a[1][1] = p;   num.a[1][2] = q;
		num.a[2][1] = 1;
		num.a[3][1] = p;   num.a[3][2] = q;   num.a[3][3] = 1;
		num.a[4][1] = a * p % P;
		num.a[4][2] = a * q % P;
		num.a[4][3] = ((a + b - p * a) % P + P) % P;
		num.a[4][4] = p;   num.a[4][5] = q;
		num.a[5][4] = 1;
		Matrix v1;
		v1.n = 5;
		v1.clean();
		v1.a[1][1] = b;
		v1.a[2][1] = a;
		v1.a[3][1] = (a + b) % P;
		v1.a[4][1] = (a * a + 2LL * a % P * b) % P;
		v1.a[5][1] = a * a % P;
		Matrix power = qp(num , n - 1);
		Matrix res = power * v1;
		LL Un = res.a[4][1];
		LL ans = p * q % P * Un % P;
		printf("%lld\n" , ans);
		//cout << ans << '\n';
	}
	return 0;
}

/*此处省略一些赛时注释*/
```


## 关于卡常

是的，这道题卡常。

作者成功在场上被卡掉了 $30$ 分。

::::info[这才是最绝望的死法]
[![](https://cdn.luogu.com.cn/upload/image_hosting/vhyyjplx.png)](https://www.luogu.com.cn/record/285077595)
::::

热知识：取模运算是非常慢的，同等情况下取模运算的耗时是加减法的 $30 \sim 80$ 倍，乘法的 $10 \sim 20 $ 倍。

比如如下两种矩阵乘法：

```cpp
Matrix operator *(const Matrix &x , const Matrix &y) {
    Matrix res;
    res.n = x.n;
    for(int i = 1 ; i <= x.n ; ++i) {
        for(int j = 1 ; j <= x.n ; ++j) {
            LL sum = 0;
            for(int k = 1 ; k <= x.n ; ++k)
                sum += x.a[i][k] * y.a[k][j];
            res.a[i][j] = sum % P;
        }
    }
    return res;
}
```

```cpp
Matrix operator *(const Matrix &x , const Matrix &y){
	Matrix res;
	res.n = x.n;
	res.clean();
	for(int i = 1 ; i <= x.n ; ++i)
		for(int k = 1 ; k <= x.n ; ++k)
			if(x.a[i][k])
				for(int j = 1 ; j <= x.n ; ++j)
					res.a[i][j] = (res.a[i][j] + x.a[i][k] * y.a[k][j]) % P;
	return res;
}
```

第一种会显著地比第二种快，因为取模运算更少，体现在本题就是 Subtask #4 可以从 [$1.05$ s](https://www.luogu.com.cn/record/285077595) 提升至到 [$800$ ms](https://www.luogu.com.cn/record/285082561)。

**取模非常非常慢！取模非常非常慢！取模非常非常慢！**

重要的事情说三遍。

这题给紫何意味。
