第一篇大模拟题解！

看到这题有很多写法，我感觉我的写法是比较好的，于是来说一下。

设第 $i$ 行 `IF` 嵌套的层数为 $c_i$（开头算第 $1$ 层）。

定义 $d_{i,v,0/1}$ 为第 $v$ 个变量（A0Z25）在第 $i$ 层 `IF` 是否被定义过，$0/1$ 表示是否在 `ELSE` 里面。

定义 $urc_{i,0/1}$ 为第 $i$ 层 `IF` 是否不可到达，$0/1$ 表示是否在 `ELSE` 里面。

定义 $e_i$ 表示第 $i$ 层 `IF` 现在处理的是否在 `ELSE` 里面（同上面的 $0/1$），如果已经 `END IF` 了则为 $-1$。

动态维护即可。

`PARAM` 很好写：定义的变量全部标记在第一层定义过即可。
:::success[code]
```
if(op=="PARAM")
{
	string s;
	getline(cin,s);
	for(char ch:s) if(ch>='A'&&ch<='Z') d[1][ch-'A'][0]=1;
}
```
:::
`IF` 是比较难写的部分。

由于层数变大，我们需要维护本层的变量是否定义与是否不可达信息。

很明显，上一层定义的就是这一层定义的，刚开始的时候一定可达。复制过去就行了。

注意判断不可达（下面都要！）以及输出未定义变量。注意要排序去重。
:::success[code]
```
else if(op=="IF")
{
	c++;
	e[c]=0;
	for(int i=0;i<26;i++) d[c][i][0]=d[c][i][1]=d[c-1][i][e[c-1]];
	urc[c][0]=urc[c][1]=urc[c-1][e[c-1]];
	string s;
	cin>>s;
	string l="";
	if(!d[c][s[0]-'A'][0]&&!urc[c][e[c]]) l+=s[0];
	cin>>s;
	cin>>s;
	if(s[0]>='A'&&s[0]<='Z'&&!d[c][s[0]-'A'][0]&&!urc[c][e[c]]) l+=s[0];
	cin>>s;
	sort(l.begin(),l.end());
	if(urc[c][e[c]]) cout<<"Line "<<id<<": unreachable code\n";
	else for(int i=0;i<l.size();i++) if(i==0||l[i]!=l[i-1]) cout<<"Line "<<id<<": variable "<<l[i]<<" might not have been initialized\n";
}
```
:::
`ELSE` 非常简单。

设 $e_i=1$ 即可。

注意如果第 $i$ 层的 `IF` 已经被 `END IF` 了，那么要令 $i$ 一直减小，直到 $e_i=0$。
:::success[code]
```
else if(op=="ELSE")
{
	while(e[c]==-1) c--;
	e[c]=1;
}
```
:::
`END IF` 有一点细节。

显然要令 $e_i=-1$ 并令 $i$ 减 $1$。

此外要注意的是，如果在前面 `IF` 的两个分支里一个变量都定义了，那么在这一层也要设为定义。同样，如果两个分支的代码都已经不可达了，那么这一层也要设为不可达。
:::success[code]
```
else if(op=="END")
{
	string s;
	cin>>s;
	e[c]=-1;
	c--;
	for(int i=0;i<26;i++) if(d[c+1][i][0]&&d[c+1][i][1]) d[c][i][e[c]]=1;
	if(urc[c+1][0]&&urc[c+1][1]) urc[c][e[c]]=1;
}
```
:::
`RETURN` 还算好写。

显然要标记 `RETURN` 后的所有这一层的代码不可达。

此外还有一个操作就是，可以标记这一层所有变量都定义过了，因为就算这一层没定义，你之后的代码里也不会访问到未定义的了。可能有点难理解对吧。看看样例 $3$ 的变量 `Q` 就好了。
:::success[code]
```
else if(op=="RETURN")
{
	string s;
	cin>>s;
	if(!urc[c][e[c]])
	{
		urc[c][e[c]]=1;
		if(s[0]>='A'&&s[0]<='Z'&&!d[c][s[0]-'A'][e[c]]) cout<<"Line "<<id<<": variable "<<s[0]<<" might not have been initialized\n";
		for(int i=0;i<26;i++) d[c][i][e[c]]=1;
	}
	else cout<<"Line "<<id<<": unreachable code\n";
}
```
:::
变量赋值也比较好写：处理未定义之后标记赋值的变量为定义过即可。

注意自赋值要看之前有没有定义过。这个样例 $3$ 也有（变量 `V`）。
:::success[code]
```
else
{
	string s;
	getline(cin,s);
	if(urc[c][e[c]]) cout<<"Line "<<id<<": unreachable code\n";
	else
	{
		string l="";
		for(char ch:s)
		{
			if(!(ch>='A'&&ch<='Z')) continue;
			if(!d[c][ch-'A'][e[c]]) l+=ch;
		}
		sort(l.begin(),l.end());
		for(int i=0;i<l.size();i++) if(i==0||l[i]!=l[i-1]) cout<<"Line "<<id<<": variable "<<l[i]<<" might not have been initialized\n";
		d[c][op[0]-'A'][e[c]]=1;
	}
}
```
:::
你发现这题你已经写完了。

下面是最终代码（长度 1.96 KB）。
:::success[AC code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=4e6+10,mod=1e9+7;
int d[60][26][2];
int c=1,e[60];
int urc[60][2];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	string op;
	int id=0;
	while(cin>>op)
	{
		id++;
		if(op=="PARAM")
		{
			string s;
			getline(cin,s);
			for(char ch:s) if(ch>='A'&&ch<='Z') d[1][ch-'A'][0]=1;
		}
		else if(op=="IF")
		{
			c++;
			e[c]=0;
			for(int i=0;i<26;i++) d[c][i][0]=d[c][i][1]=d[c-1][i][e[c-1]];
			urc[c][0]=urc[c][1]=urc[c-1][e[c-1]];
			string s;
			cin>>s;
			string l="";
			if(!d[c][s[0]-'A'][0]&&!urc[c][e[c]]) l+=s[0];
			cin>>s;
			cin>>s;
			if(s[0]>='A'&&s[0]<='Z'&&!d[c][s[0]-'A'][0]&&!urc[c][e[c]]) l+=s[0];
			cin>>s;
			sort(l.begin(),l.end());
			if(urc[c][e[c]]) cout<<"Line "<<id<<": unreachable code\n";
			else for(int i=0;i<l.size();i++) if(i==0||l[i]!=l[i-1]) cout<<"Line "<<id<<": variable "<<l[i]<<" might not have been initialized\n";
		}
		else if(op=="ELSE")
		{
			while(e[c]==-1) c--;
			e[c]=1;
		}
		else if(op=="END")
		{
			string s;
			cin>>s;
			e[c]=-1;
			c--;
			for(int i=0;i<26;i++) if(d[c+1][i][0]&&d[c+1][i][1]) d[c][i][e[c]]=1;
			if(urc[c+1][0]&&urc[c+1][1]) urc[c][e[c]]=1;
		}
		else if(op=="RETURN")
		{
			string s;
			cin>>s;
			if(!urc[c][e[c]])
			{
				urc[c][e[c]]=1;
				if(s[0]>='A'&&s[0]<='Z'&&!d[c][s[0]-'A'][e[c]]) cout<<"Line "<<id<<": variable "<<s[0]<<" might not have been initialized\n";
				for(int i=0;i<26;i++) d[c][i][e[c]]=1;
			}
			else cout<<"Line "<<id<<": unreachable code\n";
		}
		else
		{
			string s;
			getline(cin,s);
			if(urc[c][e[c]]) cout<<"Line "<<id<<": unreachable code\n";
			else
			{
				string l="";
				for(char ch:s)
				{
					if(!(ch>='A'&&ch<='Z')) continue;
					if(!d[c][ch-'A'][e[c]]) l+=ch;
				}
				sort(l.begin(),l.end());
				for(int i=0;i<l.size();i++) if(i==0||l[i]!=l[i-1]) cout<<"Line "<<id<<": variable "<<l[i]<<" might not have been initialized\n";
				d[c][op[0]-'A'][e[c]]=1;
			}
		}
	}
	return 0;
}
```
:::
