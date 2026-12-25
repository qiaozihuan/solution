有性质 $(x\oplus k)+(k\oplus y)\ge x\oplus y$。

:::success[证明]{}
我们有 $a\oplus b\le a+b$。（感性理解一下，不进位加法结果一定不大于进位加法。）

代入 $a=x\oplus k,b=k\oplus y$ 即可得到上式。
:::

因此 $(a_{i-1}\oplus k)+(k\oplus a_{i+1})\ge a_{i-1}\oplus a_{i+1}$，取 $k=a_{i-1}$ 或 $k=a_{i+1}$ 时等号成立。因此操作转化为用 $c$ 的代价删除一个数。

设 $dp_i$ 表示前 $i$ 个位置的答案。则有：

$$
\begin{equation*}
  \begin{aligned}
    dp_i&=\min\limits_{j=0}^{i-1} (dp_j+(i-j-1)\times c+(a_i\oplus a_j))\\
    &=ic-c+\min\limits_{j=0}^{i-1}(dp_j-jc+(a_i\oplus a_j))
  \end{aligned}
\end{equation*}
$$

记 $g_i=dp_i-ic$。

$$g_i=\min\limits_{j=0}^{i-1}(g_j+(a_i\oplus a_j))-c$$

考虑高低位分块。设 $h_i$ 表示 $a_i$ 的高九位，$l_i$ 表示 $a_i$ 低九位。有 $h_i,l_i\le \sqrt V<2^9=512$。则有：

$$g_i=\min\limits_{j=0}^{i-1}(g_j+(h_i\oplus h_j)\times2^9+(l_i\oplus l_j))-c$$

设 $mn_{x,y}$ 表示由高九位为 $x$ 的数转移到低九位为 $y$ 的数的最小代价。则对于每个 $i$ 可以枚举低九位 $k$ 转移：

$$mn_{h_i,k}=\min(mn_{h_i,k},g_i+(k\oplus l_i))$$

每次枚举高九位 $k$ 转移即可，即有：

$$g_i=\min_{k=0}^{2^9-1} ((k\oplus h_i)\times2^9+mn_{k,l_i})-c$$

时间复杂度 $O(n\sqrt V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int N=1e5+5;
int h[N],l[N],g[N];
int mn[520][520];

signed main(){
    int t;cin>>t;
    while(t--){
        int n,c;cin>>n>>c;
        for(int i=1; i<=n; i++){
        	int a;cin>>a;
        	h[i]=a>>9,l[i]=a&((1<<9)-1);
		}h[n+1]=l[n+1]=0;
        for(int i=1; i<=n+1; i++) g[i]=1e18;g[0]=0;
        for(int i=0; i<(1<<9); i++) for(int j=0; j<(1<<9); j++) mn[i][j]=1e18;
        for(int i=0; i<=n+1; i++){
        	for(int k=0; k<(1<<9); k++) g[i]=min(g[i],(k^h[i])*(1<<9)+mn[k][l[i]]-c);
        	for(int k=0; k<(1<<9); k++) mn[h[i]][k]=min(mn[h[i]][k],g[i]+(k^l[i]));
		}
        cout<<g[n+1]+(n+1)*c<<"\n";
    }
    return 0;
}
```
