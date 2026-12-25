# [P6000 [CEOI 2016] match](/problem/P6000) 题解

:::error[face —— 题面]{open}
给你一个串 $s$，让你构造一个括号序列。要求是：对于每一个**序列中配对的**左右括号的位置分别为 $i,j$，有 $s_i=s_j$。你可能能构造很多这样的序列，你要求出字典序最小的那个（默认 `(` 优先级高于 `)`）。无解 `-1`。

`abbaaa -> (())() 或 (()())`，后者更优。

$2\le n\le10^5$。
:::
:::warning[algo —— 算法]
栈，字符串哈希，分治，二分
:::
:::success[sol —— 正解]
括号构造题，考虑分治。你当前在一个 $[l,r]$ 的区间里，你为了字典序最优，一定会让 `(` 尽可能靠左，`)` 尽可能靠右。所以显然你让 $l$ 位置放 `(`，然后在 $[l,r]$ 里找到最右面的 “可以与 $l$ 位置匹配的 `)`” 的位置 $mid$。然后你就处理完了 $l,mid$ 俩点，然后分治 $[l+1,mid-1]$ 和 $[mid+1,r]$ 就行了。

然后就是考虑咋求一个 `(` 能匹配的 `)`，你考虑预处理，在 $O(n)$ 求完所有的匹配。你可以对输入的 $s$ 做一遍像括号匹配题那样的栈处理：
- 当栈顶字母和 $s_i$ 相等就 `pop`，
- 不等的时候 `push` 一个 $s_{1\sim i}$ 的前缀哈希。
- 所以你对于每个栈里的元素维护一个 `(char,ull)` 表示栈顶的字母和栈顶的前缀哈希。

你考虑把枚举到每个 $i$ 时的栈顶的前缀哈希值都存下来，定义为 $h_i$。显然，当有一对 $h_i=h_j$ 时，$i,j$ 位置可以放匹配的括号。
```cpp line-numbers
for(int i=1;i<=n;i++)
{
	if(!stk.empty())
	{
		if(stk.top().c==s[i]) stk.pop();
		else
		{
			ull now=stk.top().x*base+s[i];
			stk.push({s[i],now});
		}
	}
	else stk.push({s[i],(ull)s[i]});
	if(stk.empty()) h[i]=0;
	else h[i]=stk.top().x;
}
```
考虑把 $h$ 离散化掉，就可以存一个哈希值在哪几个 $i$ 里出现过。存一个二维 `vector`，$v_{h_i}$ 就能表示可以与 $i$ 位置能匹配的所有 `)` 的位置了。

回到上面的分治，你要对于 $l$ 求 $> l$ 并且 $< r$ 并且最靠右的匹配位置，你就直接在 $v_{h_l}$ 里做 `lower_bound` 就好了。做完了。
```cpp line-numbers
void dfs(int l,int r)
{
	if(l>r) return ;
	ans[l]='(';
	int xl=lower_bound(v[h[l]].begin(),v[h[l]].end(),l)-v[h[l]].begin();
	// 找到 l 在 v[h[l]] 中的下标
	int x=lower_bound(v[h[l]].begin()+xl+1,v[h[l]].end(),r)-v[h[l]].begin()-1;
	// < 就是 >= 减掉 1
	int mid=v[h[l]][x]+1;
	ans[mid]=')';
	dfs(l+1,mid-1);
	dfs(mid+1,r);
}
```
:::
