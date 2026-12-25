**紫题买一赠一**  **[SP22343 Norma](https://www.luogu.com.cn/problem/SP22343)**

##

## 题意翻译

在给定的序列 $T$ 中**任取两点**，记两点区间内 **最大值，最小值，区间长度** 的 **积** 为 $S$，求**所有**可能的 $S$ 的 **和**。

## 题目分析

先来分析要求的**时间复杂度**，本题中 $N= 5\times 10^5$，可以推断时间复杂度应当在 $O(N\log N)$ 以内。

于是我们充分发扬人类智慧，在这个时间复杂度基础上，可以想到分治的算法。

采用**二分**处理完两点**均在** 左半 或 右半 的情况，**剩余的情况**中必然一点选在左半区间，一点选在右半区间，**单次复杂度**在 $O(N)$ 级别。

仅需考虑剩余情况，

若是暴力选取，即**分别在左右区间枚举**选点，则**单次复杂度**为 $O(N^2)$，不合要求。

故想到须**预处理**右半内容，使得在**左半区间**内枚举时可以 $O(1)$ 得到**右半区间**的**贡献**。

（~~主要是我写的预处理右边，实际上处理左边似乎也行...？~~

## 具体实现

（~~万恶的表达式推导！~~

给定序列 $T[N]$，在左区间选点 $Lp$，右区间选点 $Rp$。

($S=\min \{ T_{Lp} \cdots T_{Rp} \}\times \max \{ T_{Lp} \cdots  T_{Rp} \}\times (Rp-Lp+1)$

定义**当前区间** 左边界 $L$，右边界 $R$，中项 $M=(L+R)/2$。

在左区间 $[L, M]$ 内**倒序**枚举 $Lp$，同时更新 $[T_{Lp}, T_{M}]$ 内最小值 $Mi$，最大值 $Mx$。

在右区间 $[M+1, R]$ 中找到**最小的** $k$ 使得 $T_{k}<Mi$，同时找到**最小的** $l$ 使得 $T_{l}>Mx$。

易证随着 $Lp$ **递减**，$k, l$ 均成**单调递增**趋势，故**一次完整枚举**时间复杂度为 $O(N)$。


------------


**不妨设** $k \ge l$，于是显然**右区间**被分成 $[M+1, l), [l, k), [k, R]$ **三段**：

- 当 $Rp$ 落在 $[M+1, l)$ 中时，$[T_{Lp},T_{Rp}]$ 区间内**极值**即是 $Mi, Mx$。

  $$
  \because  \min \{ T_{Lp}\cdots T_{Rp} \}=Mi，\max \{ T_{Lp} \cdots T_{Rp} \}=Mx \\
  $$
  $$
  \therefore S=Mi\cdot Mx\cdot (Rp-Lp+1)\\
  $$
  $$
  \text 又\because Rp\in[M+1,l)\\
  $$
  $$
  \therefore \sum S=(Mi\cdot Mx)\cdot(\sum_{i=M+1}^{l-1}i-Lp+1)\\\\
  $$
  $$
  =(Mi\cdot Mx)\cdot [(M+1-Lp+1)+(l-1-Lp+1)]*(l-1-M-1+1) /2\\
  $$
  $$
  =(Mi\cdot Mx)\cdot (M+l-2\cdot Lp+2)\cdot (l-M-1)/2\\
  $$
  对于每次枚举，$M，Lp，l$ 均为定值，故可 $O(1)$ 求解贡献。

- 当 $Rp$ 落在 $[l, k)$ 中时，$[T_{Lp},T_{Rp}]$ 区间内最小值为 $Mi$，最大值在 $[l, Rp]$ 中。
  $$
  \because \min \{ T_{Lp}\cdots T_{Rp} \}=Mi，\max \{ T_{Lp}\cdots  T_{Rp} \}\in[l, Rp] \\
  $$
  $$
  \therefore S=Mi\cdot \max \{T_{l} \cdots  T_{Rp} \}\cdot (Rp-Lp+1)\\
  $$
  $$
  \text 记 \max \{T_{l} \cdots  T_{Rp} \}=MAX_{Rp}\\
  $$
  $$
  \because Rp\in[l, k)\\
  $$
  $$
  \therefore \sum S=Mi\cdot\sum_{i=l}^{k-1} [MAX_{i}\cdot (i-Lp+1)]\\
  $$
  $$
  =Mi\cdot\{\sum_{i=l}^{k-1} [MAX_{i}\cdot (i+1)]-\sum_{i=l}^{k-1} (MAX_{i}\cdot Lp)\}\\
  $$
  对于每次枚举，$Lp，l，k$ 为定值，且 $l，k\in[M+1, R]$

  故只需在枚举前维护两个前缀和，$\sum MAX_{i}$，$\sum MAX_{i}\cdot(i+1)$ 

  $i\in [M+1,R]$

  枚举时对应项代入式子即可 $O(1)$ 求解贡献。

  (当 $k \le l$ 时，上述 $\max$ 与 $\min$ 取反即可，并还需维护两个 $MIN$ 前缀和)

  

- 当 $Rp$ 落在 $[k, R]$ 中时，$[T_{Lp},T_{Rp}]$ 区间内最小值在 $[k, Rp]$ 中，最大值在 $[l, Rp]$ 中。

  $$
  \because \min \{ T_{Lp}\cdots  T_{Rp} \}\in[k, Rp]， max \{ T_{Lp} \cdots T_{Rp} \}\in[l, Rp] \\
  $$
  $$
  \therefore S=\min \{T_{k} \cdots  T_{Rp}\}\cdot \max \{T_{l} \cdots  T_{Rp} \}\cdot (Rp-Lp+1)\\
  $$
  $$
  \text 记 \max \{T_{l} \cdots  T_{Rp} \}=MAX_{Rp}，\min \{ T_{k} \cdots  T_{Rp} \}=MIN_{Rp}\\
  $$
  $$
  \because Rp\in[k, R]\\
  $$
  $$
  \therefore \sum S=\sum_{i=k}^{R} [MAX_{i}\cdot MIN_{i}\cdot(i-Lp+1)]\\
  $$
  $$
  =\sum_{i=k}^{R} [MAX_{i}\cdot MIN_{i}\cdot(i+1)]-\sum_{i=k}^{R} (MAX_{i}\cdot MIN_{i}\cdot Lp)\\
  $$
  对于每次枚举，$Lp，k，R$ 为定值，且 $k\in [M+1, R]$

  同理维护前缀和，$\sum MAX_{i}\cdot MIN_{i}\cdot (i+1)$，$\sum MAX_{i}\cdot MIN_{i}$

  枚举时对应项代入式子即可 $O(1)$ 求解贡献。


------------

将三段所得贡献**累加**，即得到确定 $Lp$ 且 $Rp \in [M+1, R]$ 时的贡献和，时间复杂度 $O(1)$。

枚举 $Lp \in [L, M]$ 并累加贡献即得答案。



## 玄学优化

- 递归到段长 $R-L \le 2$ 时可直接返回此段贡献。

  ```c++
  if (R==L) return T[L]*T[L];
  if (R==L+1) return T[L]*T[L]+T[R]*T[R]+T[L]*T[R]*2;
  ```


- 取模爆炸？难以调试？来试试 ```__int128``` 吧！

  将代码中**所有**使用的**计算数组**改为 ```__int128``` 类型，只需最后**输出答案**时取模即可！

    （空间可过，需要自己写输入输出函数。

## 代码

```cpp
#include <bits/stdc++.h>
#define MOD 1000000000
using namespace std;
__int128 a[500005];
__int128 sum1[500005], sum2[500005], sum3[500005], sum4[500005];
__int128 sum5[500005], sum6[500005];
__int128 ans=0;
int N;

inline __int128 read(){
    __int128 x = 0, f = 1;
    char ch = getchar();
    while(ch < '0' || ch > '9'){
        if(ch == '-')
            f = -1;
        ch = getchar();
    }
    while(ch >= '0' && ch <= '9'){
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}
inline void print(__int128 x){
    if(x < 0){
        putchar('-');
        x = -x;
    }
    if(x > 9)
        print(x / 10);
    putchar(x % 10 + '0');
}
//使用__int128减少不必要的取模
__int128 TF (int L, int R) {
	__int128 temp=0;
	__int128 M, mi=1<<30, mx=0, k, l, w1, w2; 
	//mi -> min[a[L]...a[M]], mx -> max[a[L]...a[M]]
	//w1 -> min(k, l), w2 -> max(k, l)
	if (L==R) return a[L]*a[L]; //段长小于等于 2 时直接返回
	if (L+1==R) return (a[L]*a[R]*2+a[L]*a[L]+a[R]*a[R])%MOD;
	else M=(L+R)>>1, temp+=TF(L, M), temp+=TF(M+1, R); 
   //否则二分求解两点都取在左半、右半的贡献
	temp=temp%MOD, k=M+1, l=M+1;
   //预处理前缀和 MIN[i]，(M+1 <= i <= R)
	sum1[M+1]=a[M+1], sum1[M]=0;
	for (int p=M+2; p<=R; ++p)
		sum1[p]=min(sum1[p-1]-sum1[p-2], a[p])+sum1[p-1];
   //预处理前缀和 MIN[i]*(i+1)，(M+1 <= i <= R)
	sum2[M+1]=sum1[M+1]*(M+2), sum2[M]=0;
	for (int p=M+2; p<=R; ++p)
		sum2[p]=(sum1[p]-sum1[p-1])*(p+1)+sum2[p-1];
	//预处理前缀和 MAX[i]，(M+1 <= i <= R)
   sum3[M+1]=a[M+1], sum3[M]=0;
	for (int p=M+2; p<=R; ++p)
		sum3[p]=max(sum3[p-1]-sum3[p-2], a[p])+sum3[p-1];
   //预处理前缀和 MAX[i]*(i+1)，(M+1 <= i <= R)
   sum4[M+1]=sum3[M+1]*(M+2), sum4[M]=0;
	for (int p=M+2; p<=R; ++p)
		sum4[p]=(sum3[p]-sum3[p-1])*(p+1)+sum4[p-1];
   //预处理前缀和 MIN[i]*MAX[i]，(M+1 <= i <= R)
   sum5[M+1]=sum1[M+1]*sum3[M+1], sum5[M]=0;
	for (int p=M+2; p<=R; ++p)
		sum5[p]=(sum1[p]-sum1[p-1])*(sum3[p]-sum3[p-1])+sum5[p-1];
   //预处理前缀和 MIN[i]*MAX[i]*(i+1)，(M+1 <= i <= R)
   sum6[M+1]=sum1[M+1]*sum3[M+1]*(M+2), sum6[M]=0;
	for (int p=M+2; p<=R; ++p)
		sum6[p]=(sum1[p]-sum1[p-1])*(sum3[p]-sum3[p-1])*(p+1)+sum6[p-1];
	//开始枚举 Lp（下文中使用 p）
	for (int p=M; p>=L; --p) {
		//更新 Mi，Mx
		mi=min(mi, a[p]), mx=max(mx, a[p]);
		//递增查找 k，l
		while (k<=R&&a[k]>=mi) ++k;
		while (l<=R&&a[l]<=mx) ++l;
		w1=min(k, l), w2=max(k, l);
		//M+1 <= Rp < l 时的贡献
		temp+=((M-p+2)+(w1-p))*(w1-M-1)*mi*mx/2, temp=temp%MOD;
		//l <= Rp < k 或 k <= Rp < l 时的贡献
		if (k<l) temp+=((sum2[w2-1]-sum2[w1-1])-(sum1[w2-1]-sum1[w1-1])*p)*mx, temp=temp%MOD;
		else temp+=((sum4[w2-1]-sum4[w1-1])-(sum3[w2-1]-sum3[w1-1])*p)*mi, temp=temp%MOD;
		//k <= Rp <= R 时的贡献
		temp+=(sum6[R]-sum6[w2-1])-(sum5[R]-sum5[w2-1])*p, temp=temp%MOD;

	}
	return temp;
}
int main () {
	N=read();
	for (int i=1; i<=N; ++i)
		a[i]=read();
	print(TF(1, N))%MOD;
}
```
