@Elma_ 大佬写的题解把想到正解的思路，DP状态设计都讲的很清楚了，这里补充自己对一些细节的理解。

1. 初始状态
	
   初始是空串，往左边加数和往右边加数得到的数均相同，但**操作序列**不一样，所以加 $2$ 不是加 $1$（虽然很容易想到但我就是想了半天。。才意识到）。

2. 枚举顺序

	有点类似背包，如果从小区间往大区间转移的话就会出错，所以要**倒序**枚举（从大区间往小区间转移）。
    
3. 转移方式
	
   这个很好想，在我的代码注释中有描述，核心是分成**加左边**和**加右边**两种情况。
   
3. 答案的统计
	
   形成的数字 $t$ 的位数和限制数 $A-1$ 或 $B$(这里记为 $mx$)的位数相同时，只能计入 $t \le  mx$ 的贡献。 
   
   形成的数字 $t$ 的位数比限制数 $mx$ 的位数小时，无论 $t$ 和对应数列 $S_{l,r}$ 大小关系如何都计入贡献，但是为什么是 $\sum_{1\le p < top} f_{1,p}$ 呢，因为只统计从 $1$ 开始的区间就可以涵盖到所有位数比 $mx$ 小的贡献，如果把 $2$ 开始的区间也加上的话会重复计算，例如 $mx=789$，假设我们形成的数字 $t=12$，这个 $t$ 可以是和 $78$ 对应也可以是和 $89$ 对应，但是没关系他们都小于限制数 $mx$，所以直接统计从 $1$ 开始的即可。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=303,M=1e9+7;
int n,A,B,f[N][N][3],a[N],top,s[N],ans[2][N][N];
void div(int x)
{
	top=0;
	while(x)
		s[++top]=x%10,x/=10;
	reverse(s+1,s+1+top);
}
void add(int &x,int y){x=(x+y)%M;}
int cmp(int x,int y)
{
	if(x>y)return 2;
	else if(x==y)return 1;
	else return 0;
}
void DP(int T)
{
	for(int i=1;i<=n;++i)
	{
		memset(f,0,sizeof f);
		for(int j=i;j<=n;++j)
		{
			for(int p=1;p<=top;++p)
			{
				for(int q=top;q>p;--q)
				{   //把a[j]加在左边
					if(a[j]>s[p]){//不管右边是大还是小，只要左边最高位大就是大
						add(f[p][q][2],f[p+1][q][0]);
						add(f[p][q][2],f[p+1][q][1]);
						add(f[p][q][2],f[p+1][q][2]);
					}else if(a[j]==s[p]){//最高位相等，看低位谁大
						add(f[p][q][0],f[p+1][q][0]);
						add(f[p][q][1],f[p+1][q][1]);
						add(f[p][q][2],f[p+1][q][2]);
					}else {//不管右边是大还是小，只要左边最高位小就是大
						add(f[p][q][0],f[p+1][q][0]);
						add(f[p][q][0],f[p+1][q][1]);
						add(f[p][q][0],f[p+1][q][2]);
					}
					//把a[j]加在右边
					add(f[p][q][2],f[p][q-1][2]);//左边高位大，右边不管怎么样填都大
					add(f[p][q][0],f[p][q-1][0]);//左边高位小，右边不管怎么样填都小
					add(f[p][q][cmp(a[j],s[q])],f[p][q-1][1]);//左边高位相等，就看当前位填的大还是小
				}
			}
			for(int p=1;p<=top;++p)
				add(f[p][p][cmp(a[j],s[p])],2);//为什么加2？因为初始时串为空，加左边加右边得到的数字一样但是两种方案
			add(ans[T][i][j],(f[1][top][0]+f[1][top][1])%M);//位数相同的贡献，只能小于或者等于
			for(int p=1;p<top;++p)//位数不够，一定较小
				add(ans[T][i][j],f[1][p][0]),
				add(ans[T][i][j],f[1][p][1]),
				add(ans[T][i][j],f[1][p][2]);
		}
	}
}
int main()
{
	cin>>n>>A>>B;
	for(int i=1;i<=n;++i)
		cin>>a[i];
	div(A-1);
	DP(0);
	div(B);
	DP(1);
	int Q;
	cin>>Q;
	while(Q--)
	{
		int l,r;
		cin>>l>>r;
		cout<<(ans[1][l][r]-ans[0][l][r]+M)%M<<"\n";
	}
	return 0;
 } 
```
