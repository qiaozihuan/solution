真的太菜了。感觉好难。第一个"显然"就研究了好久。

## 题解
先看一些结论。

**结论1：** 交换 $i,j$，同时保持中间不变的最小步数是 $\lceil \frac{j-i}{k}\rceil$。

假设我们想要把 $a_i$ 推到位置 $j$（$i < j$），假设不考虑维持其他位置不变，显然最小步数是 $\lceil \frac{j-i}{k}\rceil$。

显然当 $a_i\neq a_j$ 时交换才有意义，不妨设交换 $i,j$ 有关的序列（包括两端）一开始左端点有 $b$ 个 $1$，右端有一些 $a$ 个 $0$，利用如下操作可以用 $a+b$ 步递归成规模小 $a+b$ 的问题：

$11111.....00000$->$011111...000001$。

变成了操作 $1...0$ 的问题，规模变小量等于操作数。

递归到最后，利用：$111000$->$011100$->$011001$ 可以用与规模数相同的操作数完成交换。

因此，总的操作数=总的规模=$\lceil \frac{j-i}{k}\rceil$。

**由结论一可知，我们最终的交换其实是所有 $s_i\neq t_i$ 的两两匹配。**

**结论2：** 假设没有向上取整，那么每个 $s_i\neq t_i$ 的 $s_i$  与前面任意一个未匹配过的 $s_j\neq t_j$ 的 $t_j$ 匹配（当然要 $s_i \neq t_j$）一定都是最优秀的（如果没有这样的 $j$，则暂时不匹配）。

这不难证明，可以理解为只要这样选，代价一定等于参与匹配所有 $s$ 的下标和减去参与匹配的 $t$ 的下标和，不可能有更小的结果。

**结论3：** 考虑向上取整，每次选择与前面未匹配过的 $s_j\neq t_j$ 的，$(j-i+k)\bmod k$ 最小的 $t_j$ 匹配（当然要 $s_i \neq s_j$）是最优的。

考虑向上取整，想要答案最小，一定要让总的 $(j-i+k)\bmod k$ 最小，因为这是向上取整的增加量乘上 $k$ 的结果。

那么为什么每次贪心地选最小是最优秀的？

假设两次选择之间没有再加入其他可供选择的没匹配的，考虑将 $(j-i) \bmod k$ 小于 $0$ 的部分加上 $2k$，问题就变成了每次匹配后面的数，和根据结论 2，答案最小即被匹配的 $(j-i)\bmod k (+2k)$ 和最小，显然贪心策略正确。其他情况类似。

**具体做法：**

综上，我们可以从前往后枚举，当遇到 $s_i\neq t_i$ 时，就与前面没有匹配的，$s_i\neq s_j$，$s_j \neq t_j$，$(j-i+k) \bmod k$ 最小的 $j$ 交换。如果没有这样的 $j$，就不交换，等待后面的与它交换。（最终肯定是可以而且要交换的）

找 $(j-i+k) \bmod k$ 最小的 $j$ 其实是一个找后继的过程，可以使用 `set` 解决。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n,k;
string s,t;
int ans;
set<pair<int,int> >st[2];
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	//freopen("1.in","r",stdin);
	cin>>n>>k;
	cin>>s>>t;
	for(int i=0;i<n;++i){
		if(s[i]==t[i])continue;
		bool op=s[i]-'0';
		if(st[op].size()){
			auto x=st[op].lower_bound({i%k,-114});
			if(x==st[op].end())x=st[op].begin();
			ans+=ceil((i-(x->second))*1.0/k);
			st[op].erase(x);
		}else st[t[i]-'0'].insert({i%k,i});
	}
	cout<<ans<<'\n';
	return 0;
}
```
