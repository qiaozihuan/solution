## 题面解释：
找出长度为 $n$，每个数之和是 $p$ 的倍数，每个数不超过 $m$ 且有质数的序列个数。

## 思路分析：
正难则反，可以把有质数转换成所有的减去无质数的情况数，这样就可以进行序列型`DP`。设计状态为 $f_{i,j}$ 表示前 $i$ 个数，和对 $p$ 取模为 $j$ 的方案数，最终结果为 $f_{n,0}$。

这样就很好转移了，转移方程：

$$f_{i,j}=\sum_{k=1}^{p-1} f_{i-1,k}\times cnt_{(j-k+p)\mod p}$$

其中 $cnt_i$ 表示 $1$ 到 $m$ 中对 $p$ 取模为 $i$ 的数的个数，所以只要一样的转移方程对是否删去质数的 $cnt$ 做差就好了（这里需要欧拉筛）。

但是，这样只能拿到 $20\%$ 的分数，然后经过观察可以发现，对于每个 $f_{i,j}$ 其实只有 $f_{i-1,k}$ 对他有后效性，而且每次转移过程完全相同，所以我们可以使用一个矩阵优化。

对于每次从 $i-1$ 到 $i$ 的转移，我们建立一个矩阵 $W$。

$$W=\begin{bmatrix}
 cnt_0 & cnt_{p-1} & ... & cnt_1\\
 cnt_1 & cnt_0 & ... & cnt_2\\
 ... & ... & ... & ...\\
 cnt_{p-1} & cnt_{p-2} & ... & cnt_0
\end{bmatrix}$$

然后使用矩阵快速幂，把代码优化成 $ O(p^3\log{n}+m)$。
## Code
```cpp
#include<bits/stdc++.h>
#define int long long 
#define mod 20170408
using namespace std;
int n,p,m,tot,pr[2000010],cnt1[110],cnt2[110];
bool b[20000010];
struct mt{
	int d[110][110];
	mt(){memset(d,0,sizeof(d));}
}w1,w2,o1,o2;
const mt operator *(const mt &a,const mt &b){
	mt c;
	for(int i=0;i<p;i++)
		for(int j=0;j<p;j++)
			for(int l=0;l<p;l++)
				c.d[i][j]=(c.d[i][j]+a.d[i][l]*b.d[l][j]%mod)%mod;
	return c;
}
void init() {
	memset(b,1,sizeof(b));
	b[1]=0;
	for(int i=2; i<=m; i++) {
		if(b[i])pr[++tot]=i;
		for(int j=1; j<=tot&&i*pr[j]<=m; j++) {
			b[i*pr[j]]=0;
			if(i%pr[j]==0)break;
		}
	}
}
signed main(){
	scanf("%lld%lld%lld",&n,&m,&p);
	for(int i=1;i<=m;i++)
		cnt1[i%p]++;
	init();
	for(int i=1;i<=m;i++)
		if(!b[i])cnt2[i%p]++;
	for(int i=0;i<p;i++)
		for(int j=0;j<p;j++)
			w1.d[i][j]=cnt1[(i-j+p)%p],
			w2.d[i][j]=cnt2[(i-j+p)%p];
	for(int i=0;i<p;i++)
		o1.d[i][0]=cnt1[i],
		o2.d[i][0]=cnt2[i];
	int t=n-1;
	while(t){
		if(t&1)o1=w1*o1,o2=w2*o2;
		t>>=1,w1=w1*w1,w2=w2*w2;
	}
	printf("%lld",(o1.d[0][0]-o2.d[0][0]+mod)%mod);
	return 0;
}
```

谢谢！
