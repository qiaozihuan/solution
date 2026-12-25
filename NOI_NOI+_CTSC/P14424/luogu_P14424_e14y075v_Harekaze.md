整理出题目中的四种打卡方式：

1. 上行站台 $\to$ 打卡点 $\to$ 上行站台，花费 $u_i+v_i$ 秒。

2. 上行站台 $\to$ 打卡点 $\to$ 下行站台，花费 $u_i+e_i$ 秒。

3. 下行站台 $\to$ 打卡点 $\to$ 下行站台，花费 $d_i+e_i$ 秒。

4. 下行站台 $\to$ 打卡点 $\to$ 上行车站，花费 $d_i+v_i$ 秒。

同线路站台间的花费是 $t$ 秒。

由于起点与终点都设在上行站台，所以存在一个方式 2 就必定存在一个方式 4。这样我们的转乘路线就可以用若干个 pair 来表示，其中 $(x,y)$ 表示在上行站台 $y$ 选择了转乘下行电车，最终在下行站台 $x$ 又返回了上行电车，它们之间存在 $y_u\overset{u_y+e_y}\to y_d\overset{(y-x)t}\to x_d\overset{d_x+v_x}\to x_u\overset{(y-x)t}\to y_u$ 的路线环关系。这种方式可以用括号匹配来刻画，我们视实行方式 4 为增加一个左括号的话，那么实行方式 2 就是增加一个右括号，而方式 1 和 3 我们视作空。

不难发现答案的终态一定是左右括号完美匹配的形式。现在我们设计一个 DP，$f_{i,j}$ 表示前 $i$ 个车站中，存在 $j$ 个左括号未匹配的最优方案，存在以下四种转移，严格对应方案 1 到 4：

1. $f_{i,j}=\min\{f_{i-1,j}+u_i+v_i\}$。

2. $f_{i,j}=\min\{f_{i-1,j+1}+u_i+e_i\}$。

3. $f_{i,j}=\min\{f_{i-1,j}+d_i+e_i\}$。

4. $f_{i,j}=\min\{f_{i-1,j-1}+d_i+v_i\}$。

这里注意，同一个车站可能会设置多个左括号或者是右括号，因此我们还需要对 $f_{i,j}$ 做一个方式 2 和 4 的转移，依次是方式 2 和 4 的：

1. $f_{i,j}=\min\{f_{i,j+1}+u_i+e_i\}$。

2. $f_{i,j}=\min\{f_{i,j-1}+d_i+v_i\}$。

现在考虑站台间的移动怎么算。不难发现，若当前状态存在 $j$ 个左括号未进行匹配，那么在 $i$ 之后的车站中，必定会存在 $j$ 个右括号形成 $j$ 个路线环，所以 $(i,i+1)$ 这一段路我们就相当于多走了 $2j$ 次。因此我们处理每一个车站时就将这一费用提前计算掉即可 $f_{i,j}=f_{i,j}+2jt$。

最后答案就是 $f_{n,0}+(n+1)t$。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e3+5;
typedef long long ll;
ll u[N],v[N],d[N],e[N],f[N][N];
int main()
{
	ll n,t;
	scanf("%lld%lld",&n,&t);
	memset(f,63,sizeof(f)),f[0][0]=0;
	for(ll i=1;i<=n;i++)scanf("%lld%lld%lld%lld",&u[i],&v[i],&d[i],&e[i]);
	for(ll i=1;i<=n;i++)
	{
		for(ll j=0;j<=n;j++)f[i][j]=min(f[i][j],f[i-1][j]+u[i]+v[i]);//1
		for(ll j=0;j<n;j++)f[i][j]=min(f[i][j],f[i-1][j+1]+u[i]+e[i]);//2
		for(ll j=1;j<=n;j++)f[i][j]=min(f[i][j],f[i-1][j]+d[i]+e[i]);//3
		for(ll j=1;j<=n;j++)f[i][j]=min(f[i][j],f[i-1][j-1]+d[i]+v[i]);//4
		
		for(ll j=n-1;j>=0;j--)f[i][j]=min(f[i][j],f[i][j+1]+u[i]+e[i]);//2'
		for(ll j=1;j<=n;j++)f[i][j]=min(f[i][j],f[i][j-1]+d[i]+v[i]);//4'
		
		for(ll j=0;j<=n;j++)f[i][j]+=2*j*t;//pre calculate
	}
	printf("%lld\n",f[n][0]+(n+1)*t);
	return 0;
}

```
::::
