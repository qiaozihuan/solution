推式子题。

设 $dp_{i,l,r}$ 表示第 $i$ 次涂 $[l,r]$ 的方案数。

转移式显然：$dp_{i,l,r}=\sum\limits_{x=1}^r\sum\limits_{y=\max(x,l)}^m dp_{i-1,x,y}$。

容斥一下：$dp_{i,l,r}=\sum\limits_{x=1}^m\sum\limits_{y=x}^m dp_{i-1,x,y}-\sum\limits_{x=1}^{l-1}\sum\limits_{y=x}^{l-1} dp_{i-1,x,y}-\sum\limits_{x=r+1}^{m}\sum\limits_{y=x}^{m} dp_{i-1,x,y}$。

发现这是一个前缀后缀的形式，设 $f_{i,j}=\sum\limits_{x=1}^j\sum\limits_{y=x}^j dp_{i,l,r},g_{i,j}=\sum\limits_{x=j}^m\sum\limits_{y=x}^m dp_{i,l,r}$。

所以 $dp_{i,l,r}=f_{i-1,m}-f_{i-1,l-1}-g_{i-1,r+1}$。

开始推式子。

$$
f_{i,j}
=\sum\limits_{l=1}^j\sum\limits_{r=l}^j dp_{i,l,r}
=\sum\limits_{l=1}^j\sum\limits_{r=l}^j f_{i-1,m}-f_{i-1,l-1}-g_{i-1,r+1}
=\frac{j\times(j+1)}{2}f_{i-1,m}-\sum\limits_{l=1}^j (j-l+1)\times f_{i-1,l-1}-\sum\limits_{r=1}^j r\times g_{i-1,r+1}
=\frac{j\times(j+1)}{2}f_{i-1,m}-\sum\limits_{l=1}^j j\times f_{i-1,l-1}-\sum\limits_{r=1}^j r\times g_{i-1,r+1}+\sum\limits_{l=1}^j (l-1)\times f_{i-1,l-1}
$$

$$
g_{i,j}
=\sum\limits_{l=j}^m\sum\limits_{r=l}^m dp_{i,l,r}
=\sum\limits_{l=j}^m\sum\limits_{r=l}^m f_{i-1,m}-f_{i-1,l-1}-g_{i-1,r+1}

=\frac{(m+j)\times(m-j+1)}{2}f_{i-1,m}-\sum\limits_{l=j}^m (m-l+1)\times f_{i-1,l-1}-\sum\limits_{r=j}^m (r-j+1)\times g_{i-1,r+1}
=\frac{(m+j)\times(m-j+1)}{2}f_{i-1,m}-\sum\limits_{l=j}^m (m-l+1)\times f_{i-1,l-1}-\sum\limits_{r=j}^m r\times g_{i-1,r+1}+\sum\limits_{r=j}^m (j-1)\times g_{i-1,r+1}
$$

可前缀和优化，时间复杂度 $O(nm)$。

答案为 $f_{n,m}$，要用滚动数组优化。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e7+5;
int n,m,p,f[2][N],g[2][N];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >>n>>m>>p;
	for(int i=1;i<=m;i++)f[1][i]=(f[1][i-1]+i)%p;
	for(int i=m;i>=1;i--)g[1][i]=(g[1][i+1]+m-i+1)%p;
	for(int i=2;i<=n;i++){
		int now=i&1;
		for(int j=1,a=0,b=0,c=0,t=0;j<=m;j++){
			t=(t+j)%p;
			a=(a+j*g[now^1][j+1]%p)%p;
			b=(b+f[now^1][j-1])%p;
			c=(c+f[now^1][j-1]*(j-1)%p)%p;
			f[now][j]=(t*f[now^1][m]%p-a-b*j%p+c+p*2)%p;
		}
		for(int j=m,a=0,b=0,c=0,t=0;j>=1;j--){
			t=(t+m-j+1)%p;
			a=(a+(m-j+1)*f[now^1][j-1]%p)%p;
			b=(b+g[now^1][j+1]*j%p)%p;
			c=(c+g[now^1][j+1])%p;
			g[now][j]=(t*f[now^1][m]-a-b+c*(j-1)%p+p*2)%p;
		}
	}
	cout <<f[n&1][m];
	return 0;
}
```
