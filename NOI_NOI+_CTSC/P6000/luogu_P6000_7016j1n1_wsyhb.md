## 前言

截止本文发布前，本题题解区仅有的[这篇题解](https://www.luogu.com.cn/blog/1-2-1/solution-p6000)其实讲得非常好，只可惜**它的时间复杂度是假的 $O(n \log{n})$**。本文在讲解本题解法的同时，**也会说明上述题解的时间复杂度假在何处**。

## 题解

首先考虑如何**判无解**。

维护一个栈，用于存放当前仍未匹配的字符，从左到右加入每个字符。一个显然的贪心策略，**若即将加入的字符和当前栈顶字符相同，那么令这两个位置匹配，并弹出栈顶字符**，一定可以尽可能地让整个括号串合法。**若最后栈不为空，则无解**，否则必定有解。

其次考虑如何判断区间 $[l,r]$ 是否可以组成一个合法的括号序列。

根据判无解的方法可知，这**等价于 $s_{l-1}$ 加入后和 $s_r$ 加入后的栈（元素）一模一样**。因此我们只需预处理出 $Hash_i$ 表示 $s_i$ 加入后栈的 Hash 值，判断 $Hash_{l-1}$ 和 $Hash_r$ 是否相等即可。

最后考虑**递归求解** $[l,r]$。

显然，左端点位置应为左括号，而我们还需要找到一个**尽量靠右**的位置 $p$（$p \in (l,r]$），填上右括号，使其与 $l$ 位置匹配。具体来说，位置 $p$ 需要满足如下条件：

- $s_p=s_l$，这样才能匹配。
- $Hash_p=Hash_r$，这样区间 $[p+1,r]$ 才合法，进一步，区间 $[l+1,p-1]$ 也合法。

因此开个 **map**，记录**当前**同时满足字符和 Hash 值条件的**最靠右**的位置，同时预处理出 $Left_i$ 表示与 $i$ 相同的上一个位置，这样若位置 $>r$ 就可以不断地向左跳，找到要求的位置 $p$，然后递归求解 $[l+1,p-1]$ 和 $[p+1,r]$。

但请注意，如果**每次从全局最靠右的、满足条件的位置不断向左跳，时间复杂度是 $O(n^2)$ 的**，这就是前言中提到的题解的做法。（$n$ 个字符相同就可以卡满成 $2(0+1+\cdots+(\dfrac{n}{4}-1))$，约为 $\dfrac{n^2}{16}$ 次，由于常数小大概 Hack 不掉）

解决方法很简单，**每次先递归右边区间 $[p+1,r]$，并将 map 对应的值更新为当前跳到的那个位置**，简单势能分析一下，**时间复杂度是真的 $O(n\log{n})$**。

## 代码

``` cpp
#include<bits/stdc++.h>
using namespace std;
const int max_n=1e5+5;
char s[max_n],st[max_n];
int top;
const unsigned long long base=19260817;
unsigned long long power[max_n],Hash[max_n];
typedef pair<unsigned long long,char> P;
map<P,int> pos;
int Left[max_n];
char ans[max_n];
void solve(int l,int r)
{
	if(l>r)
		return;
	int p=pos[P(Hash[r],s[l])];
	while(p>r)	
		p=Left[p];
	ans[l]='(',ans[p]=')';
	pos[P(Hash[r],s[l])]=p;
	solve(p+1,r),solve(l+1,p-1);
}
int main()
{
	scanf("%s",s+1);
	int n=strlen(s+1);
	power[0]=1;
	for(int i=1;i<=n;++i)
		power[i]=power[i-1]*base;
	unsigned long long h_now=0;
	for(int i=1;i<=n;++i)
	{
		if(top>0&&st[top]==s[i])
			h_now-=power[top--]*(s[i]-'a'+1);
		else
		{
			st[++top]=s[i];
			h_now+=power[top]*(s[i]-'a'+1);
		}
		Hash[i]=h_now;
	}
	if(top>0)
	{
		puts("-1");
		return 0;
	}
	for(int i=1;i<=n;++i)
	{
		Left[i]=pos[P(Hash[i],s[i])];
		pos[P(Hash[i],s[i])]=i;
	}
	solve(1,n);
	printf("%s\n",ans+1);
	return 0;
}
```
