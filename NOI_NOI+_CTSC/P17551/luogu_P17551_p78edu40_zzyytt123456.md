这也太高妙了，得单开一篇。

最难点：拆成计数。

现在我们考虑对于一个固定的 $T$ 如何得到其 $f(T)$。

合法删除形如 `ABA`，无非考虑处理 `B` 还是两侧的 `A`。

乍一看可能会处理 `B`，但是由于有匹配关系，我们直接钦定选几个前端 `A` 就可以 $O(n)$ 判断。

因此如果处理判定问题的话二分答案即可。

考虑怎么转计数：

之后可能会用到的非常常用的公式：

$$
\sum_T f(T) = \sum_T \sum_{k = 1}^{f(T)} 1 = \#\{(T,k) | k \le f(T)\}
$$

现在二元组是无序的，我们考虑对换二元组，对每一个 $k$ 计数有多少 $T$ 是合法的。

这个是好做的，记 $f_{i,j,k}$ 表示处理到第 $i$ 位，有 $j$ 个 `A` 和 $k$ 个 `AB` 未匹配，此时的方案数。

最后每个 $k$ 取 $f_{n,0,0}$ 即可。

但是这是 $O(n^4)$ 的，我们需要想办法优化。

我们发现这样的性质：我们是通过选前 $k$ 个出现的 `A` 构造最优解的，也就是说 $k$ 其实只是限定了前后端 `A` 的分界点，我们计数的答案是：

![P17551.png](https://cdn.luogu.com.cn/upload/image_hosting/gl211qj2.webp)

每个横条代表一个 $k$。

发现可以改为记录是否经过边界，这样就用一个大小为 $2$ 的额外状态替代了 $k$ 的枚举。

最终 dp 状态是 $f_{i,j,k,0/1}$ 新加入的一维表示是否经过分割点。

我们可以在任意一次选择 `A` 的时候使其进入分割点。

转移模拟 $O(n)$ 的判断即可。

- $s_i \neq B$  
  $f_{i + 1,j + 1,k,0} \leftarrow f_{i,j,k,0}$  
  $f_{i + 1,j + 1,k,1} \leftarrow f_{i,j,k,0}$  
  $f_{i + 1,j,\max(k - 1,0)} \leftarrow f_{i,j,k,1}$

- $s_i \neq A$  
  $f_{i + 1,\max(j - 1,0),k - (j > 0),0} \leftarrow f_{i,j,k,0}$  
  $f_{i + 1,\max(j - 1,0),k - (j > 0),1} \leftarrow f_{i,j,k,1}$

::::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
#define now (i & 1)
#define nxt (i & 1 ^ 1)
#define add(x,y) (x) = (x) + (y) - ((x) + (y) >= mod ? mod : 0) 
using namespace std;
const int N = 1005,mod = 998244353,INF = 0x3f3f3f3f;
int n; 
string s; 
int f[2][N][N][2];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> s;
	n = s.size();
	f[0][0][0][0] = 1;
	for(int i = 0;i < n;i ++){
		for(int j = 0;j <= i + 1;j ++)
			for(int k = 0;k <= (i - j) / 2 + 1;k ++)
				f[nxt][j][k][0] = f[nxt][j][k][1] = 0;
		for(int j = 0;j <= i;j ++){
			for(int k = 0;k <= (i - j) / 2;k ++){
				if(!f[now][j][k][0] && !f[now][j][k][1]) continue;
				if(s[i] != 'B'){
					add(f[nxt][j + 1][k][0],f[now][j][k][0]);
					add(f[nxt][j + 1][k][1],f[now][j][k][0]);
					add(f[nxt][j][std::max(k - 1,0)][1],f[now][j][k][1]);
				}
				if(s[i] != 'A'){
					add(f[nxt][std::max(j - 1,0)][k + (j > 0)][0],f[now][j][k][0]);
					add(f[nxt][std::max(j - 1,0)][k + (j > 0)][1],f[now][j][k][1]);
				}
			}
		} 
	}
	cout << f[n & 1][0][0][1] << '\n';
	return 0;
}

```
::::
