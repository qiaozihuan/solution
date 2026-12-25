- [原题链接](https://www.luogu.com.cn/problem/P9089)。

- 似乎我的做法是目前最好想好写的？并且严格线性。


------------

首先考虑到后缀不是那么美观，我们将所有字符串翻转。某个子串合法的条件变为可以拆分成若干个前缀。

由于是合法子串计数，我们不难想到经典计数套路：对于某个字符串 $s$，令 $f_i$ 表示以 $i$ 结尾的合法子串个数，答案就是 $\sum_{i=1}^{\vert s \vert}f_i$。最后再对所有字符串求和。

思考如何求解 $f_i$。手玩一下很容易联想到 CSP2023 T2，令 $g_i$ 表示以 $i$ 结尾的最短合法子串的长度，我们猜想：$f_i=f_{i-g_i}+1$。

不妨证明这个结论。注意到，这等价于证明对于任意 $i,j(i<j)$，若 $s[i \dots i-g_j]$ 不是合法子串，则对于任意 $k \in (i,j)$，$s[i \dots k]$ 与 $s[k+1 \dots j]$ 不可能同时为合法子串。接着不妨考虑反证，假设成立，则可以通过调整得到  $s[i \dots i-g_j]$ 是合法子串，与假设不符，故结论成立。 

最后考虑如何求解 $g_i$，而这显然是个套路化的东西。我们重申一遍 $g_i$ 的定义：字符串 $s$ 与当前所有字符串匹配，能匹配上的最短前缀。这不就是做一遍 AC 自动机后，当前结点一直跳 $fail$ 跳到根之前的最后一个结点的深度吗？在做 AC 自动机时顺便维护一下即可。

时间复杂度 $O(\sum \vert s_i \vert)$。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=1e6+10;
int n,q[N];
string s[N];
int id,tr[N][26],fail[N],f[N],g[N];
inline void insert(string t)
{
	int p=0;
	for(int i=0;i<(int)t.size();i++)
	{
		int to=t[i]-'a';
		if(!tr[p][to]) tr[p][to]=++id,g[id]=g[p]+1;p=tr[p][to]; 
	}
}
inline void build()
{
	int head=0,tail=-1;
	for(int i=0;i<26;i++) if(tr[0][i]) q[++tail]=tr[0][i];
	while(head<=tail)
	{
		int p=q[head++];
		for(int i=0;i<26;i++)
		{
			if(!tr[p][i]) continue;
			int x=fail[p];
			q[++tail]=tr[p][i];
			while(x&&!tr[x][i]) x=fail[x];
			if(tr[x][i]) x=tr[x][i];
			if(x) fail[tr[p][i]]=x,g[tr[p][i]]=g[x];
 		}
	}
}
int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		cin>>s[i];
		reverse(s[i].begin(),s[i].end());insert(s[i]);
	}
	build();
	long long ans=0;
	for(int i=1;i<=n;i++)
	{
		int p=0;
		for(int j=0;j<(int)s[i].size();j++)
		{		
			p=tr[p][s[i][j]-'a'];
			ans+=(f[j+1]=f[j+1-g[p]]+1);
		}
	}
	printf("%lld",ans);
	return 0;
}
```
