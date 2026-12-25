我们考虑当选定购买一个集合 $(p_1,p_2,\cdots,p_{m(m\le k)})$ 时，双方的决策是怎样的。

显然分两个部分：“你”重排这个集合和小恶魔决策。

对于特定重排方案后半部分是一定的：

$$\sum_{x=1}^{m}\min\{v_x-c_1-c_2-\cdots-c_x\}$$

那么怎么知道如何重排好呢？我们从 $m=2$ 的情况入手：

$$\max\{\min\{v_1-c_1,v_2-c_1-c_2\},\min\{v_2-c_2,v_1-c_1-c_2\}\}$$

外面是“你”的决策，里面是小恶魔的决策。

观察这个 $\max$ 比大小的时候和 $c_i$ 无关，只和 $v_1,v_2$ 有关。

所以得证“你”的重排策略就是按 $v$ 从小到大排序。因为 $v_i<v_j(i<j)$ 一定比 $v_i>v_j$ 优。

接下来考虑如何选择集合。

我们使用 dp。$f_{i,j}$ 表示当前从 $1$ 到 $i$，使用了 $j$ 次魔法。然后发现不能从前往后转移。因为不知道哪些 $c_i$ 产生贡献。所以把序列倒过来。

$$f_{i,j}=\max\{f_{i-1,j},\min\{f_{i-1,j-1}-c_{i},v_{i}-c{i}\}\}$$

外面是“你”的决策，里面是小恶魔的决策。

```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,k,f[150005][10];
struct node{
	int v,c;
}a[150005];
signed main(){
	cin>>t;
	while(t--){
		cin>>n>>k;
		for(int i=1;i<=n;i++) cin>>a[i].v>>a[i].c;
		sort(a+1,a+n+1,[](node a,node b){
			return a.v>b.v;
		});
		for(int i=1;i<=n;i++){
			f[i][0]=max(f[i-1][0],a[i].v-a[i].c);
			for(int j=1;j<=k;j++){
				f[i][j]=max(f[i-1][j],min(a[i].v-a[i].c,f[i-1][j-1]-a[i].c));
			}
		}
		cout<<f[n][k]<<'\n';
	}
}
```
