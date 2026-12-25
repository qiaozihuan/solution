费马小定理，你跑哪儿去了？
## 题意
需要在 $n\times m$ 的表格中填入 $1\sim k$，$k$ 个数，且每一行的排列方式都不一样，问填数方案有多少种（答案对 $p$ 取模）？
## 解法
对于每一行，相当于从可重复选的 $k$ 个数中选 $m$ 个数。考虑插板法：可以想象成把 $m$ 个小球装入 $k$ 个盒子，盒子可为空。

但是不能做到在同一个间隔中插两块板。采用的方法是放入 $k$ 个虚空小球，这样如果两块板之间仅有一个小球，便可视为这个盒子为空。
![](https://cdn.luogu.com.cn/upload/image_hosting/zpxve9xn.png)

公式即为：$\Large C_{m+k-1}^{k-1}$（在 $m+k-1$ 个间隔中插入 $k-1$ 块板）。

根据组合数的对称性质（$C_n^m=C_n^{n-m}$），公式可改变为 $\Large C_{m+k-1}^m$。

对于 $n$ 行，只要有一行的方案不同，都可视为另一种方案，所以总方案数为 $\Large A_{C_{m+k-1}^{m}}^n$。

解决紫题当然没那么轻松。很明显，题目中并没有说明模数为质数，不能使用费马小定理求逆元，遇到除法只能用最古董的方法：分解质因数。

设 $s=C_{m+k-1}^m$，则总方案数为 $A_s^n$。这个公式只要循环 $n$ 遍即可求出，所以重点就在求 $s$ 上。

先将 $C_{m+k-1}^m$ 列成式子，即：
$$\begin{aligned} s&=\frac{A_{m+k-1}^m}{m!}\\&=\frac{(m+k-1)\times(m+k-2)\times\dots\times(k+1)\times k}{m\times(m-1)\times(m-2)\times\dots\times2\times1}\end{aligned}$$
预处理分子的质因数肯定是不可能的，~~第一重循环就超时~~。只能先预处理分母的质因数（数量级仍在 $10^5$ 范围内）。

采用欧拉筛拓展求最小质因数，主函数内仅需 $O(\log m)$ 即可分解质因数。

求最小质因数 $mind$：
```cpp
void oula(){
	is_p[1]=1;
	for(int i=2;i<=m;i++){
		if(!is_p[i]){
			P[++tot]=i;
			mind[i]=i;
		}
		for(int j=1;j<=tot&&i*P[j]<=m;j++){
			is_p[i*P[j]]=1;
			mind[i*P[j]]=P[j];
			if(i%P[j]==0) break;
		}
	}
}
```
分解质因数（$cnt_i$ 表示 $m!$ 质因数 $i$ 的个数）：
```cpp
for(int i=1;i<=m;i++){
		int x=i;
		while(x!=1){
			cnt[mind[x]]++;
			x/=mind[x];
		}
	}
```
在执行下一步之前，我们先回顾以前学的一个知识：如何求从 $k$ 开始第一个能整除 $i$ 的数？若 $k$ 的编号为 $1$，$k+1$ 的编号为 $2$，那么这个数的编号是多少？

容易想到向上取整。与四舍五入的做法相似，这个数就等于 $\lfloor (k+i-1)\div i\rfloor \times i$，这个数的编号就是 $\lfloor (k+i-1)\div i\rfloor \times i-k+1$。

把每一个能整除分母的质因数的分子项都拎出来，带回原题，即找到大于等于 $k$ （分子中最小的项）的第一个能整除 $i$（$2\le i\le 10^5$ 且 $i$ 为质数，这在欧拉筛中已经判好）的数，之后每次加 $i$ 即可保证之后选的数都能整除 $i$。

第一重循环找质数，第二重循环每次加这个质数，这是什么？埃氏筛！

$num_i$ 存储分子的每一项（最好从小到大），埃式筛的第二重循坏内再加个 while 循环，让 $num_j\div i^x$（显然，$x$ 取满足 $num_j\mod i^x=0$），相应 $cnt_i\gets cnt_i-x$。

循环中需保证 $cnt_i>0$ 才能继续操作！

答案：$s=(\prod_{i=1}^n num_i)\bmod p$（乘最后剩余的 $num_i$）。

最后计算 $A_s^n$ 即可，这里不过多讲述。

最终时间复杂度：$O(m\log\log m)$（时间复杂度最高的在**埃氏筛**上）。
## AC 代码
[提交记录](https://www.luogu.com.cn/record/226273780)
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e5+5;
ll n,m,k,p,tot,s=1,ans=1; //相乘初始值为1！
ll P[N],num[N],mind[N],cnt[N];
bool is_p[N];
void oula(){
	is_p[1]=1;
	for(int i=2;i<=m;i++){
		if(!is_p[i]){
			P[++tot]=i;
			mind[i]=i;
		}
		for(int j=1;j<=tot&&i*P[j]<=m;j++){
			is_p[i*P[j]]=1;
			mind[i*P[j]]=P[j];
			if(i%P[j]==0) break;
		}
	}
}
int main(){
	cin>>n>>m>>k>>p;
	oula();
	for(int i=1;i<=m;i++){
		num[i]=i+k-1;
		int x=i;
		while(x!=1){
			cnt[mind[x]]++;
			x/=mind[x];
		}
	}
	for(int i=2;i<=m;i++){
		if(!is_p[i])
			for(int j=(k+i-1)/i*i-k+1;j<=m&&cnt[i];j+=i)
				while(num[j]%i==0){
					num[j]/=i;
					if(--cnt[i]==0) break;
				}
	}
	for(int i=1;i<=m;i++){
		s=s*num[i]%p;	
	}
	for(int i=1;i<=n;i++) ans=ans*(s-i+1+p)%p;
	cout<<ans<<'\n';
	return 0;
}
//A(C(m+k-1,m),n)
```
