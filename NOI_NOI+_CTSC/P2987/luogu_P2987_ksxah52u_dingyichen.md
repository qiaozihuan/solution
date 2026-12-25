随机摇到这道题，做完之后发现没有题解，虽然我的方法不太好，为了方便后人，还是来写一篇。

把三种军队的战力记为 $x,y,z$，接下来要处理的问题是：已知关于 $x,y,z$ 的若干不等式，怎么求含 $x,y,z$ 的表达式的取值范围？

考虑到不等式是齐次的，且未知数为正数，可以考虑除以 $x$ 将三元不等式转化为二元，同时有一个常数。又考虑到高中数学技巧，已知 $ax+by$ 和 $cx+dy$ 的范围求 $ex+fy$ 的范围，可以通过配凑的办法，将已知式分别乘上两个系数，使之和为所求式。也就是

- 已知 $ax+by\le g$ 且 $cx+dy\le h$，求 $ex+fy\le ?$
- 找到 $u,v>0$ 使得 $au+cv=e$ 且 $bu+dv=f$
- 则 $ex+fy\le ug+vh$

所以可以使用这种办法来求二元式的取值范围。

考虑实现方式，将已知战况用不等式表示（注意化成标准式），然后对于每一个询问（$q$），枚举每一对已知式（$i,j$），求解根据这一对已知式得到的范围，尝试是否能做出胜负判断。即是否能根据 $i,j$ 推出 $q>0$ 或 $q<0$（也可以表示为 $-q>0$）。

考虑细节。为了体现 $x,y,z>0$ 手动加入这几个不等式作为已知式；为了满足题目描述的“战力差距不超过 100 倍”，可以手动加入 $100x-y>0$ 等类似不等式作为已知。

考虑时间优化。由于理论时间复杂度为 $N^2\times M$ 量级，有一点点超标，我的程序中初步排除了已知式信息冗余，但根据运行结果看可能不必要，总用时只有 $110ms$

以下是蹩脚的代码：

```cpp
#include<bits/stdc++.h>//2024-6-24
using namespace std;//2024-7-29
int n,m;
int a2[330],a3[330],b2[330],b3[330];
double a4[330],b4[330],b1[330],a1[330];
int main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		char v;cin>>v;
		int k=2*(v=='J')-1;
		int t1,t2,t3,t4,t5,t6;
		cin>>t1>>t2>>t3>>t4>>t5>>t6;
		a1[i]=k*(t1-t4);
		a2[i]=k*(t2-t5);
		a3[i]=k*(t3-t6);
		a4[i]=(a2[i]==0)?10000:1.0*a3[i]/a2[i];
	}
	b1[n+7]=1;b4[n+7]=0;
	b3[n+6]=100;b2[n+6]=-1;b4[n+6]=-100;
	b3[n+5]=100;b1[n+5]=-1;b4[n+5]=10000000;
	b2[n+4]=100;b1[n+4]=-1;
	b2[n+3]=100;b3[n+3]=-1;b4[n+3]=10000000;
	b1[n+2]=100;b3[n+2]=-1;b4[n+2]=10000000;
	b1[n+1]=100;b2[n+1]=-1;
//	b2[n+2]=1;b4[n+2]=0;
//	b3[n+1]=1;b4[n+1]=10000000;
	int bq=n;
	for(int i=n;i>=1;i--)
	{
		if((a2[i]|a3[i])==0)continue;
		bool flag=1;
		for(int j=n+7;j>bq;j--)
		{
			for(int k=bq+1;k<j;k++)
			{
												//x=(ed-cf)/(da-cb)
				int t=b3[k]*b2[j]-b2[k]*b3[j];//y=(eb-af)/(bc-ad);
				double x=1.0*(a2[i]*b3[k]-b2[k]*a3[i])/t,y=-1.0*(a2[i]*b3[j]-b2[j]*a3[i])/t;
				if(x<0||y<0)continue;
				if(x==0)
				{
					b1[k]=min(b1[k],a1[i]/y);
					flag=0;
				}
				else if(y==0)
				{
					b1[j]=min(b1[j],a1[i]/x);
					flag=0;
				}
				else if(x*b1[j]+y*b1[k]<=a1[i])
				{
					flag=0;
				}
				if(!flag)break;
			}
			if(!flag)break;
		}
		if(flag)
		{
			b1[bq]=a1[i];
			b2[bq]=a2[i];
			b3[bq]=a3[i];
			b4[bq]=a4[i];
			bq--;
		}
	}
//	cout<<bq<<'\n';
//	cout<<b3[1]<<'\n';
	for(int i=1;i<=m;i++)
	{
		int t1,t2,t3,t4,t5,t6;
		cin>>t1>>t2>>t3>>t4>>t5>>t6;
		int c2=t2-t5,c3=t3-t6;
		double c1=t1-t4,c4=(c2==0)?10000:1.0*c3/c2;
		if(!c2&&!c3)
		{
			if(c1>0)printf("J\n");
			if(c1<0)printf("B\n");
			if(c1==0)printf("U\n");
			continue;
		}
		int flag=2;
		for(int j=n+7;j>bq;j--)
		{
			for(int k=bq+1;k<j;k++)
			{									//x=(ed-cf)/(da-cb)
				int t=b3[k]*b2[j]-b2[k]*b3[j];//y=(eb-af)/(bc-ad);
				double x=1.0*(c2*b3[k]-b2[k]*c3)/t,y=(-1.0)*(c2*b3[j]-b2[j]*c3)/t;
				if(x<0||y<0)continue;
				if(x==0)
				{
					if(b1[k]<c1/y)
					flag=1;
				}
				else if(y==0)
				{
					if(b1[j]<c1/x)
					flag=1;
				}
				else if(x*b1[j]+y*b1[k]<c1)
				{
					flag=1;
				}
				if(flag!=2)
				{
					break;
				}
			}
			if(flag!=2)break;
		}
		if(flag==1)
		{
			printf("J\n");
		}
		else
		{
			c1*=-1;
			c2*=-1;
			c3*=-1;
			for(int j=n+7;j>bq;j--)
			{
				for(int k=bq+1;k<j;k++)
				{									//x=(ed-cf)/(da-cb)
					int t=b3[k]*b2[j]-b2[k]*b3[j];//y=(eb-af)/(bc-ad);
					double x=1.0*(c2*b3[k]-b2[k]*c3)/t,y=-1.0*(c2*b3[j]-b2[j]*c3)/t;
					if(x<0||y<0)continue;
					if(x==0)
					{
						if(b1[k]<c1/y)
						flag=0;
					}
					else if(y==0)
					{
						if(b1[j]<c1/x)
						flag=0;
					}
					else if(x*b1[j]+y*b1[k]<c1)
					{
						flag=0;
					}
					if(flag!=2)break;
				}
				if(flag!=2)break;
			}
			if(flag==0)
			{
				printf("B\n");
			}
			else printf("U\n");
		}
	}
	
return 0;
}
```
