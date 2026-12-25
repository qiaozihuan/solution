首先容易注意到可以把 $|s_i|$ 合并进后面那部分，变成 $\prod\limits_{i=1}^k\sum\limits_{x\in s_i}(val_x+1)$，把 $val$ 先全部加一就变成了 $\prod\limits_{i=1}^k\sum\limits_{x\in s_i}val_x$。

接下来考虑乘法不是很好处理，用组合意义分析一下：相当于每条重链选一个点，把所有点的 $val$ 乘起来就是选点方案的贡献，答案是所有选点方案贡献和。于是可以考虑 DP 了，设 $f_{i,j,k}$ 表示考虑了前 $i$ 个点（前 $i$ 个点都选好了父亲），有 $j$ 条未选数的重链，$k$ 条已选数的重链，转移可以考虑接到别的重链上或者自己新开一条。但是有一个问题：你无法保证在之后再加点时和你当前预想的情况相同（比如你想把当前点接到 $x$ 的重链上，结果后面有更大的点接到 $x$ 上把这个点顶了）。

我们可以使用延迟钦定的技巧，在把当前点连接到 $x$ 上时，我们直接钦定它最后当或不当重儿子。如果钦定它不当，后面就必须还要有点连向 $x$，我们把这些限制延迟到之后处理。

那么我们更改一下状态：$f_{i,j,k}$ 表示考虑前 $i$ 个点，有 $j$ 个未确定重儿子的点且这些点的重链未选数，有 $k$ 个已选数的答案。转移考虑连到一个点上，决策当或不当它的重儿子，以及它还接不接其他点（要接就加入未确定重儿子的集合中），还有当前点选不选。具体的转移：

- 连到一个点，且钦定当前点不当它的重儿子（也就是自己单开一条重链），有 $j+k$ 种方案。

  - 当前点还要接其他点。若不选当前点则 $f_{i+1,j+1,k}\leftarrow f_{i,j,k}\times(j+k)$，若选则 $f_{i+1,j,k+1}\leftarrow f_{i,j,k}\times(j+k)\times val_{i+1}$（$j+1$ 和 $k+1$ 是因为接到的点仍然没确定重儿子，而当前点也加入没确定重儿子的集合，未确定的个数加一）。

  - 当前点不接其他点，那么它必须选，$f_{i+1,j,k}\leftarrow f_{i,j,k}\times(j+k)\times val_{i+1}$。
 
- 接到未选数的一条重链上，钦定当前点当它的重儿子，共 $j$ 种方案。

  - 当前点还要接其他点。若不选则 $f_{i+1,j,k}\leftarrow f_{i,j,k}\times j$，选则 $f_{i+1,j-1,k+1}\leftarrow f_{i,j,k}\times j\times val_{i+1}$。
 
  - 当前点不接其他点，那么它必选，$f_{i+1,j-1,k}\leftarrow f_{i,j,k}\times j\times val_{i+1}$。
 
- 接到已选数的重链上当重儿子，共 $k$ 种方案。

  - 当前点还要接其他点，只能不选，$f_{i+1,j,k}\leftarrow f_{i,j,k}\times k$。
 
  - 当前点不接其他点，只能 $f_{i+1,j,k-1}\leftarrow f_{i,j,k}\times k$。
 
把上述转移实现即可。最终答案为 $f_{n,0,0}$，因为不能有未确定重儿子的点，$f_{n,0,0}$ 也保证了我们钦定的条件都满足。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=505,mo=998244353;
int n,v[N],f[N][N][N],an;
void ad(int &x,int y){x=(x+y)%mo;}
signed main(){
	ios::sync_with_stdio(0),cin>>n;
	for(int i=1;i<=n;i++)cin>>v[i],v[i]++;
	f[1][1][0]=1,f[1][0][1]=v[1];
	for(int i=1;i<n;i++){
		for(int j=0;j<=i;j++){
			for(int k=0;k<=i-j;k++){
				ad(f[i+1][j+1][k],f[i][j][k]*(j+k)%mo);
				ad(f[i+1][j][k+1],f[i][j][k]*(j+k)%mo*v[i+1]%mo);
				ad(f[i+1][j][k],f[i][j][k]*(j+k)%mo);
				ad(f[i+1][j][k],f[i][j][k]*(j+k)%mo*v[i+1]%mo);
				if(j){
				    ad(f[i+1][j-1][k+1],f[i][j][k]*j%mo*v[i+1]%mo);
				    ad(f[i+1][j-1][k],f[i][j][k]*j%mo*v[i+1]%mo);
				}
				if(k)ad(f[i+1][j][k-1],f[i][j][k]*k%mo);
			}
		}
	}
	cout<<f[n][0][0];
	return 0;
} 
```
