限制看起来有点不简，尝试形象地刻画出来，其实对于每个限制 $A_i$，$B_i$：①当 $A_i=B_i$ 时，显然无意义；②当 $A_i<B_i$ 时，意思是说 $[A_i,B_i]$ 中从左往右第一对不同的相邻字符满足 $S_i>S_{i+1}$（可以全都相同）；③当 $A_i>B_i$ 时，意思是说 $[B_i,A_i]$ 中从左往右第一对不同的相邻字符满足 $S_i<S_{i+1}$（可以全都相同）。

为了方便，我们将 $A_i<B_i$ 的限制称为一类限制，$A_i>B_i$ 的限制称为二类限制。

题意转化完后，考虑用 dp 去解决这类有规律的限制性问题。
设 $f_{i,j}$ 表示填完了 $1$ ~ $i$ 位置，第 $i$ 个位置是字符 $j$ 的方案数。思考如何从 $i$ 转移到 $i+1$，注意到转移的关键在于 $S_{i+1}$ 与 $S_i$ 的大小关系，故分类讨论。

### ①：$S_i=S_{i+1}$。

这显然人畜无害，不会破坏任何一个限制，因为如果相等会破坏一个限制，那只能说明这个限制早被破坏了。

### ②：$S_i>S_{i+1}$。

我们通过枚举 $S$ 中连续相等的段来转移，设 $k$ 表示 $i$ 所在连续段的段头，即 $S_k=S_{k+1} \dots =S_i$。先假定没有限制，那么显然 $k \in [1,i]$，只需枚举 $S_i$ 的字符 $x$，则一个 $k$ 的贡献就为 $f_{k,x}-f_{k-1,x}$（由定义可得 $S_k \ne S_{k-1}$），又因为 $k \in [1,i]$，所以对于一个 $x$，贡献为 $\sum_{k=1}^i f_{k,x}-f_{k-1,x}=f_{i,x}-f_{0,x}$，进一步的，$S_i=x$ 的方案数 $f_{i,x}-f_{0,x}$ 可以贡献到所有 $S_{i+1}<x$ 的方案数，这可以倒着扫一遍解决。

现在我们考虑有了限制之后怎么做，思考一下限制对我们转移中的哪一步有影响，显然是在枚举连续相等段的时候，我们并没有考虑有一些限制不允许我们出现那么长的段。具体地，例如有二类限制 $[B,A]$ 满足 $B \le i$ 且 $A \ge i+1$，那我们枚举的 $k$ 就不能 $\le B$。所以说我们先将限制挂在左端点以方便加入，同时也挂在右端点以方便删除，这样就可以用 set 实现动态维护 $B \le i$ 且 $A \ge i+1$ 的限制，接着因为对于 set 中所有的 $B$，枚举的 $k$ 都不能 $\le B$，所以我们取出最大值就可以求出 $k$ 的取值范围 $[pos,i]$，再通过没有限制时的方法转移即可。

### ③：$S_i<S_{i+1}$

类似于②，略。

---
综上，总时间复杂度 $O(m \log_2 n+nc)$，其中 $c$ 为常数，表示字符个数。

---
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5,mod=1e9+7;
int n,m;
int ans;
int ins1[N+5],ins2[N+5];
int f[N+5] [30];
vector<int> del1[N+5],del2[N+5];
multiset<int> s1,s2;
void addv(int &x,int y){
	x=(x+y)%mod;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;++i){
		int A,B;
		cin>>A>>B;
		if(A==B)
			continue;
		if(A<B){
			++ins1[A];
			del1[B].emplace_back(A);
		}
		else{
			++ins2[B];
			del2[A].emplace_back(B);
		}
	} 
	for(int i=1;i<=26;++i)
		f[1] [i]=1;
	for(int i=1;i<=n-1;++i){
		for(int j=1;j<=ins1[i];++j)
			s1.insert(i);
		for(int j=1;j<=ins2[i];++j)
			s2.insert(i);
		for(int j=1;j<=26;++j)
			addv(f[i+1] [j],f[i] [j]);
		int k=s2.empty()?0:*s2.rbegin();
		int sum=0;
		for(int j=26;j>=1;--j){
			addv(f[i+1] [j],sum);
			addv(sum,f[i] [j]-f[k] [j]+mod);
		}
		k=s1.empty()?0:*s1.rbegin();
		sum=0;
		for(int j=1;j<=26;++j){
			addv(f[i+1] [j],sum);
			addv(sum,f[i] [j]-f[k] [j]+mod);
		}
		for(int j:del1[i+1])
			s1.erase(s1.find(j));
		for(int j:del2[i+1])
			s2.erase(s2.find(j));
	}
	for(int i=1;i<=26;++i)
		addv(ans,f[n] [i]);
	cout<<ans;
	return 0;
} 
```
