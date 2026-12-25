显然每个 $x_i$ 对答案的贡献都是独立的，且系数为 $1$ 或 $-1$。因此可行的方向是，尝试写出系数数组的限制，并对系数数组 dp。

正着操作的弊端在于每次操作后部分 $x_i$ 的系数会取反，考虑将 $x_i$ 翻转，这样每次操作后之前决策的系数就不会改变了。

注意到对于每个操作位置，系数为 $1$ 的元素个数要么比系数为 $-1$ 的元素个数多一，要么相等。因此翻转后系数数组的任意一段前缀中，$1$ 的个数一定比 $-1$ 的个数多 $\in [0,n]$ 个。

令翻转后 $x_i$ 的系数为 $k_i$，可以写出 $k_i$ 的必要限制条件（充分性可以直接构造）：

$$\forall i,\sum\limits_{j=1}^ik_j\in [0,n]$$

令 $f_{i,j}$ 代表考虑了前 $i$ 个系数，前缀和为 $j$ 的最大答案。转移为：


$$f_{i,j}=\max(f_{i-1,j-1}+x_i,f_{i-1,j+1}-x_i)$$

可以得到一个 $O(nm)$ 的做法。

接下来开始人类智慧。

众所周知形如 $f_{i,j}\leftarrow\max(f_{i,j-1}+c,f_{i,j})$ 的转移是可以 slope trick 的。那么考虑如何将本题的转移凑成如上形式。

- 现在转移两侧都有常数，将转移变成 $\max(f_{i-1,j-1}+2x_i,f_{i-1,j+1})-x_i$ 即可将常数放到一侧。
- $j-1,j+1$ 是不连续的，考虑如何变成从两个相邻的位置转移。注意到有意义的状态必须满足 $i$ 与 $j$ 的 **奇偶性** 相同，因此 dp 数组中每相邻两个位置中 **只有一个位置是有意义的**，将第二维状态数 $/2$ 即可。改令 $f_{i,j}$ 代表前 $i$ 位，前缀和为 $2j/2j+1$（取与 $i$ 奇偶性相同的那个）的最大答案。

转移变为：

$$f_{i,j}=
\begin{cases}
\max(f_{i-1,j}+2x_i,f_{i-1,j+1})-x_i, & i \bmod 2=1 \\
\max(f_{i-1,j-1}+2x_i,f_{i-1,j})-x_i,  & i\bmod 2=0
\end{cases}$$

$i$ 为奇数的时候可以将 $f_{i-1}$ 向左平移一位。至此，本题的转移就与上文中可被 slope trick 优化的转移重合了。

具体说一下如何上 slope trick。

观察转移 $f_{i,j}=\max(f_{i,j-1}+2x_i,f_{i-1,j})$，可以发现其实就是 $f_{i-1}$ 与 $\{2x_i\}$ 做 $(\max,+)$ 卷积，由此可证 $f_i$ 是上凸的。用一个 `multiset` 维护 $f_i$ 的差分数组，并维护 $f_i$ 的第一个位置的大小。

- 向左平移一位，等价于删除 `multiset` 中最大差分值，并加到维护的第一个位置的大小里。
- 由于凸函数闵和就是差分数组合并，因此插入 $2x_i$ 即可。
- 只维护有意义的状态，只需不断删掉 `multiset` 中最小差分值直到集合大小小于等于某个值即可。

最后答案为第一个位置的大小加上 `multiset` 中元素之和减去 $\sum x_i$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+5;
int n,m;
int val[N];
multiset<int> s;
long long res,ans;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	int T;
	cin>>T;
	while(T--){
		cin>>n>>m;
		res=0,ans=-2e18,s.clear();
		for(int i=1;i<=m;i++) cin>>val[m-i+1],res-=val[m-i+1];
		for(int i=1;i<=m;i++){
			s.insert(val[i]*2);
			if(i%2) res+=*(--s.end()),s.erase(--s.end());
			while(s.size()>=(i%2?(n+1)/2:n/2+1)) s.erase(s.begin());
		}
		ans=res;
		while(!s.empty()) res+=*(--s.end()),ans=max(ans,res),s.erase(--s.end());
		cout<<ans<<'\n';
	}
	return 0;
}
```
