[$Violet.Evergarden$](https://www.luogu.com.cn/problem/P4965)
---

## 简要题意

  给定一字符串与一操作序列。
    序列中含2种操作，分别为：
于字符串末尾删除一个字符；
于字符串末尾添加一个字符。
        
  操作序列中的任意一个操作可以选择执行或跳过，询问操作出的不同字符串的数量。

考虑动态规划。状态设 $f_i$ 表示考虑到第i个操作的答案。初始状态 $f_0=1$，显然不进行任何操作，字符串只有原串一种。

接下来对两种操作分别进行讨论。

**1.当前操作为添加一个字符**
  
  假设原串为 $S$，新加的字符为 $A$，考虑到第 $i$ 个操作。

  先不考虑影响。当 $A$ 不加时有 $f_{i-1}$ 种方案数。加上 $A$ 后显然也有 $f_{i-1}$ 种方案数，故：

  $f_i=f_{i-1}\times 2$

  紧接着考虑算重的情况。首先算重只可能在加上 $A$ 时发生。我们构造这么一个操作序列：

  $\texttt{VIOLETI}$

  当你枚举到第二个 $\texttt I$ 时，假如 $\texttt V$ 被执行，子串 $\texttt{IOLET}$ 全部没有执行，而你又把第二个 $\texttt I$ 执行，就会形成这样一个字符串：$\texttt{VI}$。

  但显然，计算 $f_2$ 时已经将这种情况算了进去。故我们需要将 $f_i$ 减一。这样我们就**暂时**完成了第一种情况的转移。

**2.当前操作为删除一个字符**

首先有一个重要的性质：删除末尾字符带来的贡献仅在于对原串的删除。比如说你对字符串 $\texttt S$ 添加了一个字符 $\texttt A$，你再删除这个字符，对答案并没有任何影响，因为 $\texttt S$ 对答案的贡献已经被计算过了。

删除原串则不一样，假设原串是 $S_1S_2S_3...S_n$。只有删除操作能创造出 $S_1S_2..S_{n-i},(i>0)$ 的字符串，又因为我们完全可以忽略所有添加操作，执行删除操作。所以当枚举到第 $i$ 个删除操作时，假设目前已经出现了 $k$ 个删除操作，若 $k\le n$ 便能创造一个新的字符串。

难道删除就没有算重的情况吗？考虑下面的情况：

设原字符串为 $\texttt{EVER}$，操作序列为 $\texttt{uR}$，当考虑至第一个操作时，我们能将 $\texttt{EVER}$ 与 $\texttt{EVE}$ 都算进答案中，但当考虑第二个操作时，我们不仅将 $\texttt{EVER}$ 与 $\texttt{EVE}$ 算入 $f_2$ 还将 $\texttt{EVERR}$ 与 $\texttt{EVER}$ 算入了 $f_2$，然后我们发现 $\texttt{EVER}$ 被计算了两次，所以要将 $f_2$ 减去一。实现这个操作仅需记录一下在添加操作时删去这部分贡献即可（具体详见代码）。

为了阅读体验删去了取模部分。

# code
```cpp
#include<iostream>
#define int long long
#define maxn 5000010
using namespace std;
int n,m,sum,g[26],num[26],f[maxn],lst[maxn];
char s[maxn],letter[maxn];
signed main(){
	cin>>n>>m>>letter+1>>s+1;
	for(int i=1;i<=m;i++){
		if(s[i]=='u')continue;
		int hash=s[i]-'A';
		if(!g[hash]){g[hash]=i;continue;}
		lst[i]=g[hash];g[hash]=i;
	}
	f[0]=1;
	for(int i=1;i<=m;i++){
		if(s[i]!='u'){
			f[i]=f[i-1]*2;
			if(lst[i])f[i]-=f[lst[i]-1];
			int hash=s[i]-'A';
			f[i]-=num[hash],num[hash]=0;
		}
		else{
			sum++;
			if(sum<=n)f[i]=f[i-1]+1;
			else{f[i]=f[i-1];continue;}
			int hash=letter[n-sum+1]-'A';
			num[hash]++;
		}
	}cout<<f[m];
	return 0;
}
```
