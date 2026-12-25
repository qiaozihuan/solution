## 题目大意

分析一个给定的脚本语言程序，并输出两类警告信息：

- 无法到达的代码行；
- 可能未初始化的变量。

该语言由不超过 $50$ 条语句组成。

## 解题思路

这一种语言有着 `IF`、`ELSE` 等条件语句。我们可以把所有在同一个条件语句影响范围内的所有语句划分进同一个**代码块**。

由于英文字母一共只有 $26$ 个，所以该语言的变量总数也就只有 $26$ 个，用一个 $32$ 位的整数或者 `bitset<32>` 就可以维护这些变量是否初始化。

可以使用结构体 `Block` 来维护代码块信息。

```cpp
struct Block
{
	bitset<32> init;
	unsigned fa,bro;
	bool ret;
};
```

其中：
- `init` 维护变量的初始化情况；
- `fa` 用来记录其父代码块的编号；
- `bro` 保存了 `ELSE` 语句对应的 `IF` 语句的编号（`IF` 语句不需要记录对应的 `ELSE` 语句的编号）；
- `ret` 表示这个代码块是否已经执行了 `RETURN` 语句。

因为代码最多只有 $50$ 行，所以最多只会有 $33$ 个代码块（感性证明一下即可，不过这个结论没什么用）。特别地，声明 $0$ 号代码块来存储整个程序的信息。

称当前代码块为 $x$，分语句讨论：

对于 `PARAM` 语句，将这些变量标记为全局代码块上已经初始化的。

对于 `RETURN` 语句，给 $x$ 打上 `ret` 标记。为了写得方便，可以同时标记 $x$ 中的所有变量都已初始化。

对于 `IF` 语句，新建一个代码块 $y$，其父代码块是 $x$，并继承 $x$ 的 `init,ret`，然后令 $x \leftarrow y$。

对于 `ELSE` 语句，新建一个代码块 $y$，其 `bro` 是 $x$，并继承 $x$ 的 `init,ret,fa`，然后令 $x \leftarrow y$。

对于 `ENDIF` 语句，令 $x \leftarrow fa_{x}$。

对于 `<assignment>` 赋值语句和上述语句中出现的 `<value>` 和 `<rvalue>`，可以先用 `std::isupper()` 判断是否是变量，再检查它是否被初始化。

## 注意事项

```plain
PARAM A
IF A < 4 THEN
B = 0
ELSE
B = 1
END IF
RETURN B
```

上面这段代码应该没有任何警告，因为无论 $A$ 的取值如何，$B$ 一定被定义过。这提示我们要合并 `IF` 和 `ELSE` 的 `init` 和 `ret` 信息。

## 代码

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
bitset<56> reach;
bitset<32> uninit[55];
struct Block
{
	bitset<32> init;
	unsigned fa,bro;
	bool ret;
};
unsigned pos,num=1,now,cnt;
string line,word;
Block b[55];
bool inited(char x) {return isupper(x)&&b[now].init[x^64];}
void into(bool iselse)
{
	cnt++;
	if(iselse) b[cnt]=b[b[now].fa],b[cnt].fa=b[now].fa,b[cnt].bro=now;
	else b[cnt]=b[now],b[cnt].fa=now,b[cnt].bro=0;
	now=cnt;
}
void getword()
{
	for(word.clear();pos<line.size()&&(word.empty()||line[pos]!=' ');pos++) word+=line[pos];
	pos++;
}
int main()
{
	getline(cin,line);
	for(pos=6;pos<line.size();pos+=2) b[0].init[line[pos]^64]=1;
	while(pos=0,num++,getline(cin,line))
	{
		if(line.back()=='\r') line.pop_back();
		getword();
		if(word=="ELSE"){into(true); continue;}
		if(word=="END")
		{
			if(int x=b[now].bro;x)
			{
				b[b[now].fa].ret=b[now].ret&&b[x].ret;
				b[b[now].fa].init=b[now].init&b[x].init;
			}
			now=b[now].fa;
			continue;
		}
		if(b[now].ret)
		{
			if(word=="IF") into(false);
			reach[num]=1;
			continue;
		}
		if(word=="IF")
		{
			if(!inited(line[3])) uninit[num][line[3]^64]=1;
			if(!inited(line[7])) uninit[num][line[7]^64]=1;
			into(false);
			continue;
		}
		if(word=="RETURN")
		{
			if(!inited(line[7])) uninit[num][line[7]^64]=1;
			b[now].init=(1<<26)-1,b[now].ret=true;
			continue;
		}
		char x=word[0];
		if(pos=4,getword(),!inited(word[0])) uninit[num][word[0]^64]=1;
		if(pos+=2,getword(),word.size()>0&&!inited(word[0])) uninit[num][word[0]^64]=1;
		b[now].init[x^64]=1;
	}
	for(unsigned i=1;i<=num;i++)
	{
		if(reach[i]){printf("Line %d: unreachable code\n",i); continue;};
		for(unsigned j=1;j<=26;j++)
			if(uninit[i][j]) printf("Line %d: variable %c might not have been initialized\n",i,j+64);
	}
	return 0;
}
```
:::
