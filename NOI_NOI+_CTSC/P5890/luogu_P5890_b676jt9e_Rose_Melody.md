## Solution-P5890 小欧与回文串构造

[题目链接](https://www.luogu.com.cn/problem/P5890)
## 题目分析
这是一道~~很水~~的 **构造** 紫题

经过不断地探索我们发现：

**构造一个字符串子串 $ S=\texttt{‘001011’}$，将其不断循环，当 $|s|>8$ 时，形如 $v=\texttt{‘001011001011.......’}$ 的字符串有且仅有8个回文子串。**

还有，对于长度为 $n$ 的字符串 $\texttt{‘00000...’}$ 显然有 $n$ 个回文子串。

#### 分类讨论
1. 对于 $n<8$ 时，只需判断是否 $n=k$；

2. 当 $n=8$ 时，仅当 $k=7$ 时成立，特判一下即可；

3. 当 $n>8$ 时，当 $k\le8$ 时无解，$n=k$ 时特判掉即可。令 $cnt=n-k+8,8 \le cnt \le n,$ 前缀一段长度为 $n-len$ 的字符串 $\texttt{‘00000...’}$，后接长度为 $len$ 的字符串 $\texttt{‘001011001011.......’}$。在这里可以用 $\bmod $ 处理下标循环。

## AC代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=7;
int n,k;
char v[N]={'0','0','1','0','1','1'};
void solve(int len,int sum)//len表示字符串长度，sum表示回文子串个数 
{
    if(len==sum)
	{
		printf("Yes\n");
		for(int i=1;i<=n;i++)printf("0");
		printf("\n");
		return;
	}
	if(len==8&&sum==7){
		puts("Yes\n");
		printf("00101100\n");
		return ;
	}
	if(sum<8){
		printf("No\n");
		return ;
	}//以上皆是特判
	int cnt=len-sum+8;//8<=cnt<=n
	printf("Yes\n");
	for(int i=cnt+1;i<=n;i++){
		printf("0");
	}
	for(int i=0;i<cnt;i++){
		printf("%c",v[i%6]);//用取模来找循环下标
	}
	printf("\n");
}

int main()
{
	int T;
	scanf("%d",&T);
	while(T--){
		scanf("%d%d",&n,&k);
		solve(n,k);
	}
	return 0;
}
```
