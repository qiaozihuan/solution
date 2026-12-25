首先，我们需要知道一个性质：答案一定可以表示为每个点的位置乘上一个系数再加和。

如何理解？对于每一种操作方法，它所得的答案一定可以表示为每个位置乘上某个系数后再相加。于是答案的期望是每种操作方法的答案乘上它的概率加和，同样可以表示为每个位置乘系数再相加。

根据这个性质，我们很容易想到：把每个位置的系数给算出来即可。如何算呢？打表或 dp 都可以（考试时建议打表，但这里为了严谨使用 dp）。

我们设 $f_{i,j}$ 为当前数前面有 $i$ 个数，后面有 $j$ 个数的系数。

考虑消除前面的数，后面的数同理。若选到前 $i-1$ 个数，则当前点的位置没有改变，系数只需乘上这种情况的概率。若选到第 $i$ 个数，则当前点贡献到答案里时位置乘了 $\frac{1}{2}$，所以系数乘上概率后还要乘 $\frac{1}{2}$。

于是可以得到转移：

$$f_{i,j}=\frac{i-1}{i+j}f_{i-1,j}+\frac{1}{2}\cdot\frac{1}{i+j}f_{i-1,j}+\frac{j-1}{i+j}f_{i,j-1}+\frac{1}{2}\cdot\frac{1}{i+j}f_{i,j-1}$$

设 $g_{i,j}=(i+j)!f_{i,j}$，可以得到：

$$g_{i,j}=(i-\frac{1}{2})g_{i-1,j}+(j-\frac{1}{2})g_{i,j-1}$$
 
把 $(i,j)$ 当成网格图上的点，$(i-\frac{1}{2})$ 和 $(j-\frac{1}{2})$ 当成网格图上的边权。于是 $g_{i,j}$ 就是从左上角走到 $(i,j)$ 的所有路径的边权积之和。

而对于一个点 $(i,j)$，到这个点的所有合法路径上的边权积都是：

$$(i-\frac{1}{2})^{\underline{i-1}}(j-\frac{1}{2})^{\underline{j-1}}$$

而路径总数是 $\binom{i+j}{i}$，所以 $g_{i,j}$ 可以直接计算：

$$g_{i,j}=\binom{i+j}{i}(i-\frac{1}{2})^{\underline{i-1}}(j-\frac{1}{2})^{\underline{j-1}}$$

预处理 $n!$ 和 $(k−\frac{1}{2})$ 的下降幂即可。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+5,mo=998244353;
const int i2=499122177;
int n,an,fa[N],in[N],f1[N];
int pw(int x,int k){
	int no=1;
	while(k){
		if(k&1)no=no*x%mo;
		k>>=1,x=x*x%mo;
	}
	return no;
}
int c(int n,int k){
	if(n<k)return 0;
	return fa[n]*in[n-k]%mo*in[k]%mo;
}
signed main(){
	ios::sync_with_stdio(0);
	cin>>n,fa[0]=in[0]=f1[0]=1;
	for(int i=1;i<N;i++){
		f1[i]=f1[i-1]*(i-i2+mo)%mo;
		fa[i]=fa[i-1]*i%mo;
	}
	in[N-1]=pw(fa[N-1],mo-2);
	for(int i=N-2;i>=1;i--)
		in[i]=in[i+1]*(i+1)%mo;
	for(int i=1;i<=n;i++){
		int x,no;cin>>x;
		no=c(n-1,i-1)*f1[i-1]%mo*f1[n-i]%mo;
		an=(an+no*in[n-1]%mo*x%mo)%mo;
	}
	cout<<an;
	return 0;
}
```
