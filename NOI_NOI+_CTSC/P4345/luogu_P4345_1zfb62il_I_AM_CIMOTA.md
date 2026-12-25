没想到吧，数位 dp 秒了！！

设 $p=2333$。 首先，根据 $Lucas$ 定理，我们可以把 $C_n^k$ 拆成 $C_{n\bmod p}^{k\bmod p}\cdot C_{\lfloor n/p\rfloor}^{\lfloor k/p\rfloor}$。 

我们考虑一个进一步的转化：假设 $n$ 和 $k$ 在 $p$ 进制下（包含前导零）表示为 $\overline{n_1n_2n_3n_4n_5n_6}$ 和 $\overline{k_1k_2k_3k_4k_5k_6}$，这里只需要用 $6$ 位就可以了，因为 $2333^6>10^{18}$。不难发现，通过 $Lucas$ 定理我们又可以得到 $C_n^k=C_{n_1}^{k_1}C_{n_2}^{k_2}C_{n_3}^{k_3}C_{n_4}^{k_4}C_{n_5}^{k_5}C_{n_6}^{k_6}$，那么现在我们所需要求的答案就是：
$$ \sum_{i=0}^{k}C_{n_1}^{i_1}C_{n_2}^{i_2}C_{n_3}^{i_3}C_{n_4}^{i_4}C_{n_5}^{i_5}C_{n_6}^{i_6}
$$
欸，这个形式是不是有点像数位 dp 呢？没错，问题转化为对所有的小于等于 $\overline{k_1k_2k_3k_4k_5k_6}$ 的数 $\overline{i_1i_2i_3i_4i_5i_6}$ ，求 $C_{n_1}^{i_1}C_{n_2}^{i_2}C_{n_3}^{i_3}C_{n_4}^{i_4}C_{n_5}^{i_5}C_{n_6}^{i_6}$ 的和。问题转化完毕，现在我们可以设计 dp 状态了。

考虑用记忆化搜索实现，记 $f(i,0/1)$ 表示正在考虑第 $i$ 位，当前贴没贴到上界的所有方案的答案之和。那么有：

$$
f(i,up)=f(i+1,up)\cdot C_{n_i}^{tp_i}+[tp_i>0]f(i+1,0)\cdot\sum_{j=0}^{tp_i-1}C_{n_i}^j
$$
$$
tp_i=\begin{cases}k_i&up=1\\\\p-1&up=0\end{cases}
$$

其中，组合数可以预处理，而 $\sum_{j=0}^{tp_i-1}C_{n_i}^j$ 是个前缀和，也可以预处理出来。

最终时间复杂度为 $O(p^2+T\log_pn)$ 。

参考代码实现：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N=2350,p=2333;
int T,n,k,NN[10],K[10],C[N][N],sum[N][N],f[10][2];

int F(int i,bool up){
	if(i>6)return 1;
	if(~f[i][up])return f[i][up];
	int tp=(up?K[i]:(p-1));
	int res=F(i+1,up)*C[NN[i]][tp]%p;
	if(tp)res=(res+F(i+1,0)*sum[NN[i]][tp-1]%p)%p;
	return f[i][up]=res;
}

signed main(){
	for(int i=0;i<p;i++){
		C[i][0]=sum[i][0]=1;
		for(int j=1;j<=i;j++){
			C[i][j]=(C[i-1][j]+C[i-1][j-1])%p;
			sum[i][j]=(sum[i][j-1]+C[i][j])%p;
		}
		for(int j=i+1;j<p;j++)sum[i][j]=sum[i][j-1];
	}
	scanf("%lld",&T);
	while(T--){
		memset(f,-1,sizeof f);
		memset(K,0,sizeof K),memset(NN,0,sizeof NN);
		scanf("%lld%lld",&n,&k);
		for(int i=6;i>0;i--){
			K[i]=k%p,k/=p;
			NN[i]=n%p,n/=p;
		}
		printf("%lld\n",F(1,1));
	}
	return 0;
}
```
