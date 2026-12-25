::::info[闲话]

号梯焚香唯二会了的题。

当时和同学思考时他提出先确定每个车站怎么走再做。

我：？？

不会，遂弃。

::::

实际上，我们考虑 DP，在 DP 时确定如何走每个车站。

每个车站 $i$ 有四种走法：

1. 当前在上行方向，来车站打卡后回到上行方向，代价 $U_i+V_i$；
2. 当前在下行方向，打卡后回到下行方向，代价 $D_i+E_i$；
3. 当前在上行方向，转到下行方向，代价 $U_i+E_i$；
4. 当前在下行方向，转到上行方向，代价 $V_i+D_i$。

**设从上行转到下行的走法为 A，反之为 B。**

我们发现后面车站的走法 A 一定要与前面车站的走法 B 匹配。这很像括号匹配，**走法 B 为左括号，A 为右括号。**

设状态 $f_{i,j}$ 表示当前在车站 $i$，有 $j$ 个走法 B 未被匹配。此时有转移：

1. $f_{i,j} \leftarrow f_{i-1,j}+U_i+V_i$；
2. $f_{i,j \ge 1} \leftarrow f_{i-1,j}+D_i+E_i$；
3. $f_{i,j \in [1,n]} \leftarrow f_{i-1,j-1}+V_i+D_i$；
4. $f_{i,j \in [0,n-1]} \leftarrow f_{i-1,j+1}+U_i+E_i$。

但是一个走法 A/B 可能不只是匹配了一次，所以还要像完全背包一样在当前层 $i$ 的状态之间做转移 3 和 4。以及，如果 $j \ge 1$，表示我们还有走法 A 与 B 要匹配，那么我们需要绕一圈回来，$f_{i,j} \leftarrow f_{i,j} + 2 \times j \times t$。

答案即为 $f_{n,0}+t(n+1)$。

```cpp
#include<cstdio>
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<vector>
using namespace std;
const long long inf=0x3f3f3f3f3f3f3f3f;
long long n,t,f[3010][3010];
int main()
{
	ios::sync_with_stdio(0);
	memset(f,0x3f,sizeof(f));
	cin>>n>>t;
	f[0][0]=0;
	for(long long i=1;i<=n;i++)
	{
		long long u,v,d,e;
		cin>>u>>v>>d>>e;
		for(long long j=0;j<=n;j++)
			if(f[i-1][j]<inf)
				f[i-1][j]+=2*j*t;
		for(long long j=0;j<=n;j++)
		{
			f[i][j]=min(f[i][j],f[i-1][j]+u+v);
			if(j>=1) f[i][j]=min(f[i][j],f[i-1][j]+d+e);
		}
		for(long long j=1;j<=n;j++) f[i][j]=min(f[i][j],f[i-1][j-1]+v+d);
		for(long long j=0;j<n;j++) f[i][j]=min(f[i][j],f[i-1][j+1]+u+e);
		for(long long j=1;j<=n;j++) f[i][j]=min(f[i][j],f[i][j-1]+v+d);
		for(long long j=n-1;j>=0;j--) f[i][j]=min(f[i][j],f[i][j+1]+u+e);
	}
	cout<<f[n][0]+t*(n+1)<<endl;
}
```
