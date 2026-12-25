## [P7004](https://www.luogu.com.cn/problem/P7004) 二分交互题

这是笔者的第一道交互题，代码难度不大，但从思维上来说还是挺有意思的，所以写篇题解祭一祭。

## Solution

题意：

> 平面上有一个点，初始位置 $x\in[0,p]$，速度 $q\in[0,v]$，其中 $p,v$ 是给定的。
\
你可以进行不超过 $100$ 次询问，形如 ``check L R``，满足 $0\le L\le R\le 10^9$，交互库会告诉你是否有 $x\in[L,R]$，每次询问之后，交互库会令 $x\gets x+q$。你需要在某个询问后确定此时的 $x$，并告诉交互库，格式形如 ``answer x``。
\
$1\le p,v\le 10^5$。

首先要注意 $q$ 是一个恒定的值（刚开始我还以为每次询问完随机跳一段距离呢）。

既然不能超过一百次询问，不难想到二分。但本题难点在于，二分的范围如何求出？

脑补一下解题过程：设变量 $l$ 和 $r$ 为该点坐标的范围，当这个范围越缩越小直至成为一个点，我们就求出了此时坐标的具体值。

如果不存在每次查询往前跳一段的设定，那么现在这道题就成为了一个二分板子。但是我们不清楚 $q$ 的具体值，每次查询后的 $l$ 和 $r$ 该如何处理？

请看下面这张图（真的是图吗）。

```
[        ]    [               ]
l        r    l'              r'
[           max_v             ]
        [min_v]
```

这表示的是一次查询后可以根据上次查询推算出可能最大和最小的 $v$，以此类推，我们还可以根据之前的每一次查询推算，只是记得除去操作次数差就行，具体见代码。

## Code

普及组代码难度，但是要想出思路并不容易。

```cpp
#include<bits/stdc++.h>
#define N 200
using namespace std;

int p,v;
int l,r,lv,rv;
int L[N],R[N],t;

bool ask(int l,int r)
{
	cout<<"check "<<l<<' '<<r<<endl;
	string s;
	cin>>s;
	return s[0] == 'Y';
}

int main()
{
	cin>>p>>v;
	l = 0,r = p,lv = 0,rv = v;
	while(l < r)
	{
		int mid = (l+r)>>1;
		if(ask(l,mid))r = mid;
		else l = mid+1;
		L[t] = l,R[t];
		for(int i = 0;i < t;i++)
		{
			lv = max(lv,(l-R[i])/(t-i));
			rv = min(rv,(r-L[i])/(t-i));
		}
		L[t] = l,R[t] = r;
		l += lv,r += rv;
		++t;
	}
	cout<<"answer "<<l;
}
```
