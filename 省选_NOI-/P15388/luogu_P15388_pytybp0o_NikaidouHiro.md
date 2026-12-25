不想找规律咋办呢？来一个没脑子做法（

我们大致的思路是找一个数 $x$，然后把 $1\sim n$ 内所有满足 $\operatorname{popcount}(i\operatorname{and}x)$ 为奇数的数选出来。但是 $x$ 是啥我不知道啊，咋办呢。

发现你其实就是要最小化 $\sum^{n}_{i=1}(-1)^{\operatorname{popcount}(i\operatorname{and}x)}$。那这玩意其实就是做了一遍 FWT 得到的，所以对着 $\forall 1\le i\le n,f_i=1$ 跑 FWT 即可。确定 $x$ 之后构造是简单的，时间复杂度  $\mathcal{O}(n\log n)$。

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<algorithm>
using namespace std;
typedef long long ll;
int T,n,f[1<<20];
int main(){
    for (scanf("%d%*d",&T);T--;){
    	scanf("%d",&n);int m=__lg(n)+1;*f=0;
    	for (int i=1;i<=n;i++)f[i]=1;
    	for (int i=n+1;i<1<<m;i++)f[i]=0;
    	for(int i=0;i<m;i++){
			for(int s=0;s<1<<m;s++){
				if(s>>i&1){
					int x=f[s^1<<i],y=f[s];
					f[s^1<<i]=x+y,f[s]=x-y;
				}
			}	
		}
		int k=1;
		for(int i=2;i<1<<m;i++)if(f[i]<f[k])k=i;
		int cnt=0;
		for(int i=1;i<=n;i++)if(__builtin_parity(i&k))cnt++;printf("%d\n",cnt);
		for(int i=1;i<=n;i++)if(__builtin_parity(i&k))printf("%d ",i);puts("");
	}
}
```
