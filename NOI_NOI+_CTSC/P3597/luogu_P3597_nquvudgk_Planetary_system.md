## 题面解释：
一个有向图，边权为 $1$，$2$，$3$ 中的一个，求第 $k$ 短路径的长度。

## 思路分析：
对于可以重复走的第 $k$ 短路径，我们优先考虑矩阵，把边加到矩阵里做乘法即可。而边权的范围不难想到拆点，即把点 $i$ 拆成 $i_1$，$i_2$，$i_3$ 三个点，这样就保证了短的路径先走到。

而此处 $k$ 很大，所以需要倍增，把答案二进制拆分，先从前往后找到边界，再从后往前计算答案。

注意矩阵里要用 `long double`，不然会悲剧 $79\text{ pts}$，别问我怎么知道，调了三天。
## Code
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n,m,k,ans;
struct mt{
	long double d[130][130];
	mt(){memset(d,0,sizeof(d));}
}mp[100],o,w;
const mt operator *(const mt &a,const mt &b){
	mt c;
	for(int i=0;i<=3*n;i++)
		for(int j=0;j<=3*n;j++)
			for(int l=0;l<=3*n;l++)
				c.d[i][j]+=a.d[i][l]*b.d[l][j];
	return c;
}
signed main(){
	scanf("%lld%lld%lld",&n,&m,&k);
	for(int i=1;i<=n;i++)
		mp[0].d[i][0]=mp[0].d[i][i+n]=mp[0].d[i+n][i+2*n]=1;
	mp[0].d[0][0]=1;
	for(int i=0;i<=n;i++)
		o.d[0][i]=1;
	for(int i=1,u,v,w;i<=m;i++)
		scanf("%lld%lld%lld",&u,&v,&w),
		mp[0].d[u+n*(w-1)][v]++;
	int log=1;
	for(;;log++){
		mp[log]=mp[log-1]*mp[log-1];
		w=o*mp[log];
		if(w.d[0][0]-n-1>=k)break;
		if(log>64){
			printf("-1");
			return 0;
		}
	}
	for(log--;log>=0;log--){
		w=o*mp[log];
		if(w.d[0][0]-n-1<k)o=w,ans|=(1ll<<log);
	}
	printf("%lld",ans);
	return 0;
}
```

谢谢！
