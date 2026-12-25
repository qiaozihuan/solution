**声明**：本算法参考了这两篇 Blog：[Index Calculus 算法](https://www.luogu.com.cn/blog/Leasier/Index-Calculus)，[P7890题解](https://www.luogu.com.cn/blog/wky/p7890-ti-xie)。

------------

**题目链接**：[P11175 【模板】基于值域预处理的快速离散对数
](https://www.luogu.com.cn/problem/P11175)

**题目描述**：给定质数 $p$ 及其原根 $g$，设 $\log k$ 是方程 $g^{x}\equiv k\pmod p$ 的最小自然数解，请对 $q$ 组询问分别给出其 $\log$ 值。

**数据范围**：$p\le 10^9+7,q\le 5\times 10^5$。


------------

### 〇、算法综述

这个算法结合了 BSGS 算法和 index calculus 算法，在预处理阶段求出了 $\log 1,\cdots,\log n$ 的值，并在询问阶段通过递推式在期望 $\mathcal O(\log (x/n))$ 的时间内给出答案。总体效率优于 BSGS 算法，但实现较为复杂。

---



### 一、算法流程简述

0. 记 $S=\lfloor \sqrt p\rfloor$，选定阈值 $m,n$；

1. 线性筛出 $1\sim n$ 的所有质数；

2. 利用 BSGS 求出 $1\sim m$ 内所有质数的 $\log$ 值；

3. 利用 index calculus 求出 $m+1\sim S$ 内的所有质数的 $\log$ 值；

4. 线性筛出 $1\sim S$ 内所有整数的 $\log$ 值；

5. 从小到大枚举 $S+1\sim n$ 的所有整数，用递推式求其 $\log$ 值。预处理阶段结束；

6. 在询问阶段，对于每个 $x$，我们通过递推式递归求解 $\log x$。

------------

### 二、各个流程详解

+ **Step 2. BSGS 详解**：

若 BSGS 初始化的时间复杂度为 $\mathcal O(B)$，则每次询问的时间复杂度是 $\mathcal O(\frac pB)$，共有 $\mathcal O(\frac m{\ln m})$ 次询问。那么总复杂度为 $\mathcal O(B+\frac{pm}{B\ln m})$，取 $B$ 等于 $\mathcal O(\sqrt \frac {pm}{\ln m})$，最终复杂度为 $\mathcal O(\sqrt \frac{pm}{\ln m})$。

+ **Step 3. index calculus 详解**：

记需要求 $\log$ 值的那个质数为 $x$，从小到大枚举（或随机化）正整数 $\alpha$，判断 $(xg^\alpha)\bmod p$ 的最大质因数是否小于等于 $m$。若是，记 $y=(xg^\alpha)\bmod p$，求出 $y$ 的标准分解式，那么 $\log x+\alpha\equiv \log y\equiv \sum_{p^k||y}k\log p\pmod {\varphi(p)}$。若否，继续枚举 $\alpha$。

+ **Step 4. 线性筛详解**：

因为 $\log$ 是完全加性函数，所以可用 $\log (ab)=\log a+
\log b$ 计算。

+ **Step 5. 递推式求法详解**：

对等式 $x\lfloor\frac px\rfloor=p-p\bmod x$ 两边加上 $x$ 后在模意义下取对数即得：$\log x\equiv \log (x-p\bmod x)-\log(\lfloor\frac px\rfloor+1)\pmod {\varphi(p)}$，直接用这条公式 $O(1)$ 递推即可。

+ **Step 6. 递归详解**：

依据 $\log x\equiv \log (x-p\bmod x)-\log(\lfloor\frac px\rfloor+1)\pmod {\varphi(p)}$ 递归计算即可，当 $x\le n$ 时返回预处理的值。

+ **Step 0. $m$ 的选择及时间复杂度分析**：

阈值 $m,n$ 的选择与个人各部分实现的常数有关。当 $n=10^6$ 时，我选择 $m\approx 800$。

总时间复杂度我不会算（主要是 Step 3）。根据 esquigybcu 的评论，预处理阶段的时间复杂度为 $\mathcal O(n+\pi(m) \sqrt p \exp((1+o(1)) u \log u))$，其中 $u=\log_mp$（在此感谢 ta 的结论）。而在询问阶段，每次递归 $x$ 的期望减半，直至 $x\le n$，故期望时间复杂度为 $\mathcal O(q\log(p/n) )$。

------------

### 三、算法优劣分析

相较于完整的 index calculus 算法，本算法将高斯消元换成了 BSGS，让代码好写的同时却降低了效率。相较于另一个求离散对数的方法，本算法通过 Step 3 减少了 BSGS 询问次数，牺牲了原本简短的代码，换来了效率。**无论从效率还是从实现难易度上看，本算法都位于两者之间。**

------------

### 四、部分可能的优化

+ Step 3 可视情况决定是否用光速幂加速；

+ Step 3 枚举 $\alpha$ 时可以每次自增 $4$ 或大于 $4$；

+ Step 5 可对质数用递推式，对合数用 $\log$ 完全加性函数性质计算；

+ 根据实际情况，Step 5 也许可以去掉，即令 $n=S$；

+ 如果有人想从 Step 6 的递归来卡掉期望复杂度的话，可以尝试记忆化，这样就卡不掉了；

+ 这个算法对于过小的 $p$ 值可能会有死循环等预料之外的情况，此时暴力计算即可。

------------

### 五、代码实现


```cpp
#include <ext/pb_ds/assoc_container.hpp>
#include <algorithm>
#include <iostream>
#include <cstring>
#include <bitset>
#include <random>
#include <cstdio>
#include <cmath>
#include <ctime>
#define ll long long
#define uint unsigned int
using namespace std;
using namespace __gnu_pbds;

inline int Read(){
    int res = 0; char c = getchar();
    while(c < '0' || c > '9') c = getchar();
    while(c >= '0' && c <= '9') res = res * 10 + (c ^ 48), c = getchar();
    return res;
}
inline void Write(int x){ if(x > 9) Write(x / 10); putchar(48 ^ (x % 10));}

const int Mx = 1e6 + 1, Nx = 13970040;
const double K = 0.35;
const int M = 750; int P;
int Mod, Nod, Prt; // Prt 是原根 
int SM, PM;

inline int FastPow(ll a, int b){
	int res = 1;
	while(b){
		if(b & 1) res = res * a % Mod;
		b >>= 1, a = a * a % Mod;
	}
	return res;
}

inline uint Reduce(int x){ return x < 0 ? x + Nod : x;} // 负转正 
inline uint Adduce(uint x, uint y){ x += y; return x < Nod ? x : x - Nod;} // 加法取模优化 

int Prime[78500], tot, Miu[Mx];
uint LOG[Mx];

gp_hash_table<int, int> Rec;

inline void BSGS(){
	/* PART 1 */ 
	int A = ceil(K * sqrt(1ll * P * Mod));
	int B = ceil(1.0 * Mod / A); A *= B;
	int tmp = FastPow(Prt, B), prod = 1;
	/* PART 2 BSGS 预处理 */ 
	Rec.clear();
	for(int i = 0; i <= A; ) Rec[prod = 1ll * prod * tmp % Mod] = (i += B);
	/* PART 3 求小于等于 M 的质数的离散对数 */ 
	for(int i(1); i <= P; ++i){
		prod = Prime[i];
		for(int j(0); j < B; ++j){
			if(Rec.find(prod) != Rec.end()){
				LOG[Prime[i]] = (Rec[prod] - j) % Nod;
				break;
			}
			prod = 1ll * prod * Prt % Mod;
		}
	}
}

int POW1[44750], POW2[44750];
void LightPow_Init(){ // 原根的光速幂预处理 
	POW1[0] = POW2[0] = 1;
	int sp1 = Prt, sp2 = FastPow(Prt, SM);
	for(int i = 1; i < SM; ++i) POW1[i] = 1ll * POW1[i - 1] * sp1 % Mod, POW2[i] = 1ll * POW2[i - 1] * sp2 % Mod;
}
inline int LightPow(int k){ return 1ll * POW1[k % SM] * POW2[k / SM] % Mod;}

mt19937 rnd(time(NULL));

int Tim[432]; // 50 > P
inline int Incalus(int n){ // Solve Prt ^ x = n (mod Mod), return x 
	int x = (rnd() & 127) + 4, Px = 1ll * n * LightPow(x) % Mod, top;
	while(1){
		int tmp = Px; top = 0;
		for(int i = 1; i <= P && tmp > 1; ++i){
			Tim[i] = 0, ++top;
			while(tmp % Prime[i] == 0) ++Tim[i], tmp /= Prime[i];
		}
		if(tmp == 1) break;
		++x, Px = 1ll * Px * Prt % Mod;
	}
	int Res = -x;
	for(int i = 1; i <= top; ++i) Res = (Res + 1ll * Tim[i] * LOG[Prime[i]]) % Nod;
	return Reduce(Res);
}

inline ll GetLog(int x){ return x > SM ? GetLog(x - Mod % x) - LOG[Mod / x + 1] : LOG[x];}
void Discrete_Logarithm_Init(){
	/* PART 1 线性筛，筛质数和 miu 值 */
	bitset <1000001> Vis;
	Miu[1] = 1;
	for(int i(2); i < Mx; ++i){
		if(!Vis[i]) Prime[++tot] = i, Miu[i] = -1;
		for(int j(1); j <= tot && Prime[j] * i < Mx; ++j){
			Vis[i * Prime[j]] = true;
			if(i % Prime[j] == 0) break;
			Miu[i * Prime[j]] = -Miu[i];
		}
	}
	/* PART 2 求出小于等于 M 的质数的离散对数 */
	SM = ceil(sqrt(Mod));
	PM = (upper_bound(Prime + 1, Prime + tot + 1, SM) - Prime) - 1;
	P = (upper_bound(Prime + 1, Prime + 1 + tot, M) - Prime) - 1;
	LightPow_Init();
	BSGS();
	/* PART 3 求出大于 M 且小于等于 N 的质数的离散对数 */
	for(int i = P + 1; i <= PM; ++i) LOG[Prime[i]] = Incalus(Prime[i]);
	/* PART 4 求出最大质因数小于等于 sqrt(Mod) 的合数的离散对数 */
	Vis.reset(); int SMX = Mx >> 1;
	for(int i(2); i <= SMX; ++i) for(int j(1); i * Prime[j] < Mx && j <= PM; ++j){
		LOG[i * Prime[j]] = Adduce(LOG[i], LOG[Prime[j]]);
		if(i % Prime[j] == 0) break;
	}
	/* PART 5 求出大于 sqrt(Mod) 的质数的离散对数 和 最大质因数大于 sqrt(Mod) 的合数的离散对数 */
	for(int i = PM + 1, p; i <= tot; ++i){
		p = Prime[i], LOG[p] = Reduce(GetLog(p) % Nod);
		for(int j = 2, k = p << 1; k < Mx; ++j, k += p) LOG[k] = Adduce(LOG[j], LOG[p]);
	}
}

int Query(int x){
	if(x < Mx) return LOG[x];
	return Adduce(Query(x - Mod % x), Nod - LOG[Mod / x + 1]);
}

int main(){
	Nod = (Mod = Read()) - 1, Prt = Read(); 
	if(Mod < Mx){
		int prd = 1;
		for(int i = 0; i < Nod; ++i){
			LOG[prd] = i;
			prd = 1ll * prd * Prt % Mod;
		}
	}
	else Discrete_Logarithm_Init();
	int T = Read(); 
	while(T--){
		int k = Read();
		Write(Query(k));
		puts("");
	}
	return 0;
}
```
