## 分析题目
### 若a为不减序列
在仅考虑一组数值 a , b 时存在函数 $ f(b)=b(b-a)$ ，其中 a 为定值。根据初中数学二次函数的相关概念可得 
- $ f(b)_{min}=f(\frac{a}{2})$  


由此我们便可以推广到对于任意不减序列 a 都有唯一确定的不减序列 b 使得联合权值 $unval(a,b)$ 最小，此时 $b_i=\frac{a_i}{2}$ 。
### 在a的单调性不能保证时
将等式变形，得到
- $unval(a,b)=\sum_{i=1}^n (b_i-\dfrac{a_i}{2})^2-\sum_{i=1}^n \dfrac{a_i^2}{4}$

假设一组数据 $a_1$ ，$a_2$ ，$b_1$ ，$b_2$ 满足 $a_1>a_2$ 且 $b_1\le b_2$ 。  
不难发现此时的联合权值 $unval(a,b)$ 与 $(b_1-\dfrac{a_1}{2})^2+(b_2-\dfrac{a_2}{2})^2$ 成正相关，由平面间两点距离公式 $ |AB|=\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}$ 可得 $(b_1-\dfrac{a_1}{2})^2+(b_2-\dfrac{a_2}{2})^2$ 是点 $(b_1,b_2)$ 与点 $(\frac{a_1}{2},\frac{a_2}{2})$ 距离的平方。

因为 $a_1>a_2$ 且 $b_1\le b_2$ ，所以点 $(b_1,b_2)$ ，点 $(\frac{a_1}{2},\frac{a_2}{2})$ 分居直线 $y=x$ 两侧，因此当点 $(b_1,b_2)$ 与点 $(\frac{a_1}{2},\frac{a_2}{2})$ 的连线与直线 $y=x$ 垂直，即 $b_1=b_2=\frac{\frac{a_1}{2}+\frac{a_2}{2}}{2}$ 时两点距离最小，由此推广到整个序列 a ， b 。此时联合权值 $unval(a,b)$ 取到最小值。
## 实现方式
### 单调栈
由b序列单调不减的特性联想到单调栈，维护一个单调栈，在a序列单调不减时将 $\frac{a_i}{2}$ 作为 $b_i$ 入栈，否则不断弹栈至满足单调性，并计算其平均值再入栈。
### 压缩
不难发现，如果将每一个 $b_i$ 作为单独的元素入栈会产生大量相邻的重复元素而造成资源浪费，因此可以使用结构体仅将元素数值和长度入栈。
## 下附代码
```cpp
#include<bits/stdc++.h>
using namespace std;
struct Stu{
	int l;
	double x;
}st[1000010];
int n,top;
double ans,ls[1000010];
int a[1000010];
void print()//检查b值是否正确
{
	for(int i=0;i<=top-1;i++)
	{
		cout<<st[i].x<<" "<<st[i].l<<endl;
	}
}
int main()
{
	cin>>n;
	cout<<fixed<<setprecision(7);
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		ls[i]=1.0*a[i]/2;
		if(top==0)
			st[top].l=1,st[top++].x=ls[i];
		else{
			int l=1;
			double sum=ls[i];
			while(sum/l<st[top-1].x&&top!=0)
			{
				l+=st[top-1].l;
				sum+=st[top-1].x*st[top-1].l;
				top--;
			}
			st[top].x=sum/l,st[top++].l=l;
		}
	}
	//print();
	int z=1;
	for(int i=0;i<=top-1;i++)
	{
		for(int j=1;j<=st[i].l;j++)
		{
			ans+=st[i].x*(st[i].x-a[z++]);
		}
	}
	cout<<ans;
	return 0;
 } 
```
