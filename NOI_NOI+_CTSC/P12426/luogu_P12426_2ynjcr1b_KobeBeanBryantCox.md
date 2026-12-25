# P12426 [BalticOI 2025] BOI acronym 题解

[题目传送门](https://www.luogu.com.cn/problem/P12426)。

太妙了这个题！

## 题意

见原题。

## 思路

首先 $a_{1,n}$ 表示 `B` 的出现次数。

考虑最左边和最右边的 `B` 出现的位置。

直接循环：

```cpp
int l=1,r=n;
while(a[1][n]==a[l+1][n])l++;
while(a[1][n]==a[1][r-1])r--;
```

上面代码含义是：如果当前 $[l+1,n]$ 的众数出现次数是全局众数 `B` 出现次数，说明 $l$ 这个位置不是 `B`（如果是 `B` 的话不应该相等，应该 $-1$），此时 $l$ 可以往后挪，直到找到最左边的 `B`。

$r$ 同理。

发现 $l,r$ 两边对于答案没有影响，删掉不考虑。

直接考虑 $[l+1,r-1]$ 中的每一个数能否是 `B`。

先放代码再解释：

```cpp
for(int i=l+1;i<r;i++)
	if(a[l][i]>a[l+1][i])
		{if(a[l][i-1]<a[l][i])out(i),putchar(' ');}
	else if(a[i][r]>a[i][r-1])
		{if(a[i+1][r]<a[i][r])out(i),putchar(' ');}
	else if(a[l+1][i]==a[l+1][i-1]&&a[i][r-1]==a[i+1][r-1])out(i),putchar(' ');
```

有 $3$ 种情况：

1. $a_{l,i}>a_{l+1,i}$ 这个限制条件保证了区间 $[l+1,i]$ 众数是 `B`（因为 $l$ 这个位置是 `B`，若区间 $[l+1,i]$ 不是 `B` 则两者应该相等）。

   因为 $[l+1,i]$ 是 `B`，$l$ 是 `B`，所以 $[l,i]$ 是 `B`，进而能推出 $[l,i-1]$ 也是 `B`（仔细想想）。
   
   此时判断 $a_{l,i-1}<a_{l,i}$，代表 $i$ 这个位置为 `B`（若不为 `B` 则两者应该相等）。

2. 在 $r$ 的一端做同样的判断。

3. 如果都不满足（即 $[l+1,i]$ 和 $[i,r-1]$ 都不是 `B`），又因为有内层的判断，此时存在等式 $a_{l,i}=a_{l+1,i}=a_{l+1,i-1}$ 和 $a_{i,r}=a_{i,r-1}=a_{i+1,r-1}$，则 $i$ 一定是 `B`（这样考虑：假设 $[l+1,i]$ 众数是 `O`，因为 $l$ 是 `B` 且 $a_{l,i}=a_{l+1,i}$，说明 $[l+1,i]$ 中 `B` 的数量小于 `O` 而非等于，右边同理。此时考虑一种情况：$[l,i]$ 中一半是 `O` 一半是 `B`，右边同理。由于全局严格众数是 `B`，那么 $i$ 这个位置只能填 `B`，否则 `B` 不是全局严格众数。显然除了这一种情况之外没有其他情况）。

所以以上代码能考虑所有第 $i$ 个位置为 `B` 的情况。

## AC 代码

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
int in()
{
	int k=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=2010;
int a[N][N];
int main()
{
	int n=in();
	for(int i=1;i<=n;i++)
		for(int j=i;j<=n;j++)a[i][j]=in();
	int l=1,r=n;
	while(a[1][n]==a[l+1][n])l++;
	while(a[1][n]==a[1][r-1])r--;
	out(l),putchar(' ');
	for(int i=l+1;i<r;i++)
		if(a[l][i]>a[l+1][i])
			{if(a[l][i-1]<a[l][i])out(i),putchar(' ');}
		else if(a[i][r]>a[i][r-1])
			{if(a[i+1][r]<a[i][r])out(i),putchar(' ');}
		else if(a[l+1][i]==a[l+1][i-1]&&a[i][r-1]==a[i+1][r-1])out(i),putchar(' ');
	if(l<r)out(r);
	return 0;
}
```

感觉讲的混乱。如果有逻辑错误或者讲述不清欢迎提出。
