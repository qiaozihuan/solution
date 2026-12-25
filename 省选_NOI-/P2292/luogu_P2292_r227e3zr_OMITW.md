# 前言
不久前学习了算法 AC 自动机，把三个模板打完后就没做了，最近一直在找可做的 AC 自动机，结果找到了这道与模板极其像的题。
# 思路推导

这题的大体思路就是 AC 自动机外加 DP。

首先就是对前面的模式串建出 AC 自动机（不会建的[点这里](https://www.luogu.com.cn/problem/P3808)）。并且在进行字典树时要多用几个数组来存每个串的大小和记录它出现的编号，并且比出它们的最大长度。

其次，稍微有点难度的就是 DP。定义 DP 数组 $ dp[i] $ 表示字符串的 $ [0,i-1] $ 是否能被理解。对于一个字符串 $ s $，$ s[i] $ 的编号为 $ p $，如果 $ p $ 有之前的模式串为结尾，并且减去这个串的长度所到的字符可以被理解，那么就第 $ i $ 为就可以被理解，如果不能，就去它的 fail 指针那继续枚举。

## 注意！
如果只这样，那么会不够时间来跑，所以有几点需要注意：记得用 scanf 输入，不要用字符串，用字符数组！对于枚举出来的长度，即之前所枚举到的最大可被理解的长度，如果加上模式串的最大长度如无法到 $ i $，那么直接不用枚举了，因为后面的肯定无法被理解！

下面献上代码。

# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=505;
int n,m,trie[MAXN][55],end[MAXN],len,fail[MAXN],bj[MAXN],dp[MAXN*10000],k;
char s[MAXN*10000];
queue<int> q;
void insert(int id)
{
	int p=0,op=strlen(s);
	for(int i=0;i<op;i++)
	{
		int x=s[i]-'a';
		if(!trie[p][x])trie[p][x]=++len;
		p=trie[p][x];
	}
	end[p]=1;
	bj[p]=op;
	k=max(k,op);
}
void get_fail()
{
	for(int i=0;i<26;i++)
		if(trie[0][i])q.push(trie[0][i]);
	while(!q.empty())
	{
		int x=q.front();
		q.pop();
		for(int i=0;i<26;i++)
			if(trie[x][i])
			{
				fail[trie[x][i]]=trie[fail[x]][i];
				q.push(trie[x][i]);
			}
			else trie[x][i]=trie[fail[x]][i];
	}
}
void find()
{
	dp[0]=1;
	int p=0,op=strlen(s),y,cd=0;
	for(int i=0;i<op;i++)
	{
		dp[i+1]=0;
		int x=s[i]-'a';
		p=trie[p][x];
		y=p;
		while(y)
		{
			if(end[y]&&dp[i+1-bj[y]])
			{
				dp[i+1]=1;
				cd=i+1;
				break;
			}
			y=fail[y];
		}
		if(cd+k<i+1)break;
	}
	printf("%d\n",cd);
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)
	{
		scanf("%s",&s);
		insert(i);
	}
	get_fail();
	while(m--)
	{
		scanf("%s",&s);
		find();
	}
	return 0;
}
```
