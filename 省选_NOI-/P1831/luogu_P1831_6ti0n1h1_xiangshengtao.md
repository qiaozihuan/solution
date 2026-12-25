[题目传送门](https://www.luogu.com.cn/problem/P1831)

一道数位DP题，但是要说简单，那不得不提提我们的记忆化搜索了。

## 思路
普通的数位DP用记忆化搜索做只需要跑 $1$ 遍，而这道题你得跑很多遍（因为你不知道支点），然后我们开始列举一下我们程序中的变量：

$w$：位数，列举已经做到第几位。

$zd$：枚举的支点。

$st$：判断有没有超范围。

$p0$：排除前导零。

$sum$：题目中有提到，就是到支点的力矩和。

接下来，就是这道题的核心——记忆化搜索：

首先，我们要求出范围数中的各个数位上的数，为接下来的比较大小打好基础。然后，做 $w$（总位数）次，用来枚举支点，记忆化搜索里枚举这当前位的数字，然后如果构造的数字会超过范围数，那么直接退出，不然就加入总数，最后因为我们无法直接求 $x \sim y$ 之间的杠杆数，那么我们可以 $y$ 以内的杠杆数减去 $x-1$ 以内的杠杆数。

## 注意
记忆化搜索一定要看看数组的内存，看看会不会炸。

## 程序
```cpp
#include<bits/stdc++.h>
#define int long long//1e18，不开long long直接废掉
using namespace std;
int x,y,a[20],f[20][20][2][2][3210];
int dfs(int w,int zd,int st,int p0,int sum){
	if (w==0) return !p0&&sum==0;//w个做完了，判断
	if (f[w][zd][st][p0][sum]!=-1) return f[w][zd][st][p0][sum];//记忆化
	int i,ans=0;
	for (i=0;i<=9;i++)
		if (st==1&&i>a[w]) break;
		else ans+=dfs(w-1,zd,st&&i==a[w],p0&&i==0,sum+(zd-w)*i);
	return f[w][zd][st][p0][sum]=ans;//记忆化
}
int qiu(int x){
	int w=0,i,ans=0;
	while (x>0) a[++w]=x%10,x=x/10;
	memset(f,-1,sizeof(f));
	for (i=1;i<=w;i++) ans=ans+dfs(w,i,1,1,0);//枚举支点
	return ans; 
}
signed main(){
	scanf("%lld%lld",&x,&y);
	printf("%lld\n",qiu(y)-qiu(x-1));
	return 0;
}
```
