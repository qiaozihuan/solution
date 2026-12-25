把 $S=\{1,2,\dots n\}$ 是最大的 $|S|$ 记作 $ans_n$，取到这个最大值的某个合法的集合 $S$ 记作 $S_n$。

引理1：$ans_i\leq ans_{i+1}$。

证明：取 $S'_{i+1}=S_i$，$ans_i\geq|S'_{i+1}|= ans_i$。

引理2：$ans_{i+1}\leq ans_i+1$。

证明：取 $S'_i=S_{i+1}\setminus \{i+1\}$，$ans_i\geq|S'_i|\geq ans_{i+1}-1$。

引理3：$ans_{2^k-1}\leq 2^{k-1}(k\in \mathbb{Z^+})$。

证明：设 $ans_{2^k-1}=t$，$S_{2^k-1}=\{a_1,a_2\dots a_{t}\}$。

令 $T=\{a_1\oplus a_2,a_1\oplus a_3\dots,a_1\oplus a_t\}$，显然 $T$ 中元素两两不同，且都在 $[1,2^k)$ 中。

又由题意，$|S_{2^k-1}\cap T|=0$，故 $|S_{2^k-1}\cup T|=|S_{2^k-1}|+|T|=2t-1$。

又显然 $S_{2^k-1}\cup T\subset \{1,2,\dots 2^k-1\}$，故 $2t-1\leq 2^k-1$，$t\leq 2^{k-1}$。

接下来综合以上三个引理放缩出一个上界，假设 $n\in [2^k,2^{k+1})$。

结合引理 1、引理 3，$ans_n\leq ans_{n+1}\leq\dots \leq ans_{2^{k+1}-1}\leq 2^k$。

结合引理 2、引理 3，$ans_n\leq ans_{n-1}+1\leq\dots \leq ans_{2^{k}-1}+n-(2^k-1)\leq 2^{k-1}+n-(2^k-1)=n-2^{k-1}+1$。

于是我们得到一个上界 $ans_n\leq \min (n-2^{k-1}+1,2^k)$。

当 $k=0$ 时取 $S_n=\{1\}$ 可达到该上界。

当 $k>0$ 时取 $S_n=\{x|1\leq x\leq n,\operatorname{popcnt}(i \And (3\times 2^{k-1)})=1\}=\{1,2,\dots n\}\cap [2^{k-1},3\times 2^{k-1})$，可以达到该上界。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 1000009
using namespace std;
int n;
void solve(){
	cin>>n;
	if(n==1){
		cout<<"1\n1\n";return;
	}
	int t=__lg(n);
	int cnt=0;
	for(int i=1;i<=n;i++)if((i>>t&1)+(i>>(t-1)&1)==1)++cnt;
	cout<<cnt<<"\n";
	for(int i=1;i<=n;i++)if((i>>t&1)+(i>>(t-1)&1)==1)cout<<i<<" ";cout<<"\n";
	return;
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	int T,C;cin>>T>>C;while(T--)solve();return 0;
}
```
