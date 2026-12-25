# 题解：P5242 [USACO19FEB] Cow Dating P
## 题目描述
存在一个长度为 $n$ 的数列 $p_i$。
$$
P(l,r)= \sum_{i=l}^{i\le r}  p_i \cdot \prod_{j=l且j \ne i}^{j<=r} (1-p_j)
$$
求 $P(l,r)_{max}$。
## 出示结论
对于每个 $l$，只要在满足 $\sum_{i=l}^{i \le r} \frac{a_i}{1-a_i} < 1$ 的情况下，同时 
$r$ 尽量远离 $l$。此时 $P(l,r+1)$ 取到最大值。

## 结论证明
我们定义 $S(l,r)=\prod_{i=l}^{i \le r} (1-p_i)$。
$$
\begin{aligned}
P(l,r) &= \sum_{i=l}^{i\le r}  p_i \cdot \prod_{j=l且j \ne i}^{j<=r} (1-p_j)\\
&=\sum_{i=l}^{i \le r} S(l,r) \cdot \frac{a_i}{1-a_i}\\
&=S(l,r) \cdot \sum_{i=l}^{i \le r} \frac{a_i}{1-a_i}\\
\\
P(l,r+1)&=S(l,r+1) \cdot \sum_{i=l}^{i \le r+1} \frac{a_i}{1-a_i}\\
&=S(l,r) \cdot (1-a_{r+1}) \cdot \Large [ \normalsize(\sum_{i=l}^{i \le r} \frac{a_i}{1-a_i}) + \frac{a_{r+1}}{1-a_{r+1}} \Large ]\\
&= P(l,r) \cdot (1-a_{r+1}) +S(l,r) \cdot a_{r+1}\\
&= P(l,r) -P(l,r) \cdot a_{r+1} +S(l,r) \cdot a_{r+1}\\
\\
P(l,r+1)-P(l,r)&=a_{r+1} \cdot \Large [ \normalsize S(l,r)-P(l,r) \Large ]
\end{aligned}
$$
首先 $a_{r+1} >0$，所以只需讨论 $S(l,r)-P(l,r)$ 的正负性。若 $S(l,r)-P(l,r)>0$，则 $\frac{P(l,r)}{S(l,r)}=\sum_{i=l}^{i \le r} \frac{a_i}{1-a_i} < 1$。

所以结论很明显，对于每个 $l$，只要在满足 $\sum_{i=l}^{i \le r} \frac{a_i}{1-a_i} < 1$ 的情况下，同时 
$r$ 尽量远离 $l$。此时 $P(l,r+1)$ 取到最大值。
## 算法分析
在推导出以上结论之后，不难想出用双指针维护 $l$ 和 $r$。时间复杂度为线性，$O(n)$。
## 代码展示
```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1e6+5;
const int T=1e6;
int n;
long double a[MAXN];
long double sum[MAXN];
long double mul[MAXN];
long double frac;
long double ans;
int l,r;
int main(){
	cin>>n;
	mul[0]=1;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		a[i]/=T;
		frac=a[i]/(1-a[i]);
		sum[i]=frac+sum[i-1];
		mul[i]=mul[i-1]*(1-a[i]);
	}
	l=1,r=1;
	while(r<n){
		while(r<n&&sum[r]-sum[l-1]<1){
			r++;
		}
		ans=max(ans,(sum[r]-sum[l-1])*(mul[r]/mul[l-1]));
		l++;
	}
	cout<<int((ans+0.0000000001)*T);
	return 0;
}
```
