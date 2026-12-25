upd:修正了由 @turn 指出的笔误。

---

题目链接：[P13939 [EC Final 2019] Black and White](https://www.luogu.com.cn/problem/P13939)   

简要题意：  
把黑白染色的棋盘划分为两个区域，求左侧区域中黑白格子之差恰为 $k$ 的划分方案数。

以下思路来源于集训期间课上讲解。

### 1. 贡献转化   

题目的贡献计算方式等价于黑色贡献 $-1$，白色贡献 $1$。  
这个染色方式 $i \equiv j \pmod{2}$ 就是棋盘染色，我们找一个方便的刻画，每个块的贡献即为 $(-1)^{i + j}$。  
  
### 2. 模型转化    

现在列出操作序列，如果我们可以把路径计数转化为某种带限制的操作序列计数，问题就得到更清晰的刻画了。

定义 $U$ 表示向上，$R$ 表示向右。 

::::info[提示：特殊情况]
  
我们考虑最简单的路径：   
$$\dots UUUURRRR\dots$$  
现在从图像的角度考虑贡献：   
假设交换边界处的 $U,R$。    
这就相当于在左上角空出了一格。   
考虑此时的坐标，容易看出纵坐标即为前缀 $U$ 操作数 $-1$ 横坐标同理，则此时坐标 $i = \mathrm{cnt}_R - 1,j = \mathrm{cnt}_U - 1$  其贡献为 $(-1)^{\mathrm{cnt}_U - 1 + \mathrm{cnt}_R - 1} = (-1)^{\mathrm{cnt}_U + \mathrm{cnt}_R}$。     
此时我们发现这个计算方式与单格贡献的计算非常相似，这是否意味着 $k$ 与 $U$ 的分布存在某种联系？   

:::: 

我们试着拓展一下提示：   

首先，任何被圈出的区域都可以通过多次交换 $U,R$ 操作位置构造出，我们观察交换过程中 $k$ 与操作序列的变化即可。    
设此时交换的操作中较靠前的操作在序列中的第 $p$ 位。   

注：上文说的是交换 $U,R$ 因此此操作为 $U$。 

**$\Delta k$ 的变化：**   

同理，此时相当于多圈了一格，横纵坐标同理为 $\mathrm{cnt}_U - 1,\mathrm{cnt}_R - 1$，贡献为 $(-1)^{\mathrm{cnt}_U + \mathrm{cnt}_R}$ 即为 $(-1)^{p - 1}$。   

观察此时序列的变化，唯有交换的 $U$ 或 $R$ 的位置的奇偶，我们以 $U$ 为例（用哪一个推导没有区别）。  

记偶数位上操作 $U$ 的个数为 $\mathrm{even}$。  

**$\Delta \mathrm{even}$ 的变化：**   

若原先 $U$ 的位置为偶数，则偶数位上的 $U$ 减少一个，反之亦然。因此 $$\Delta \mathrm{even}$$ 为 $(-1)^{p - 1}$  

**结论：**    

$\Delta \mathrm{even} = \Delta k$   

即 $ \mathrm{even}- k$ 是定值。

我们已经确定了该结论对任意情况均成立，则任意特殊情况均可以确定此差值。  
可以求出 $ \mathrm{even}- k = \left\lfloor \frac{n}{2} \right\rfloor$。

现在问题转换为：  
共 $n$ 个 $U$，$m$ 个 $R$，求出恰有 $k + \left\lfloor \frac{n}{2} \right\rfloor$ 个 $U$ 在偶数位置上的排列方案数。

### 3. 求解   

这种程度的组合数问题就很好解决了，无非是在所有偶数位中放 $k + \left\lfloor \frac{n}{2} \right\rfloor$ 个，所有奇数位放 $n - (k + \left\lfloor \frac{n}{2} \right\rfloor)$，方案数之积。   

答案：   
$$\binom{\left\lfloor \frac{n + m}{2} \right\rfloor}{k + \left\lfloor \frac{n}{2} \right\rfloor} \binom{n + m - \left\lfloor \frac{n + m}{2} \right\rfloor}{n - k - \left\lfloor \frac{n}{2} \right\rfloor}$$

::::success[Code]
```cpp line-numbers
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5 + 10,mod = 998244353;
int n,m,k;
int fac[N],inv[N];
int C(int n,int m){
	if(n < 0 || m < 0 || n < m) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
int qpow(int a,int p){
	int res = 1;
	while(p){
		if(p & 1) res = (res * a) % mod;
		a = a * a % mod;
		p >>= 1;
	}
	return res;
}
void solve(){
	cin >> n >> m >> k;
	int even = (n + m) >> 1;
	int odd = n + m - even;
	int nid = k + n / 2;
	cout << C(even,nid) * C(odd,n - nid) % mod << '\n';
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	fac[0] = 1;
	for(int i = 1;i <= 1e5;i ++){
		fac[i] = fac[i - 1] * i % mod;
	}
	inv[(int)1e5] = qpow(fac[(int)1e5],mod - 2);
	for(int i = 1e5 - 1;i >= 0;i --){
		inv[i] = inv[i + 1] * (i + 1) % mod;
	}
	int T;
	cin >> T;
	while(T--){
		solve();
	}
	return 0;
}
```
::::
