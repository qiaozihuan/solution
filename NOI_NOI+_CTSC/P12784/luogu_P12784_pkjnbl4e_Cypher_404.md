# 题解：P12784 [ICPC 2024 Yokohama R] Beyond the Former Explorer

脑电波交互题。

## 题意
有一个长宽均为 $2\cdot n+1$ 的网格，每个格子上的标志是 `^`,`v`,`<`,`>`,`.` 之一。形成了一条**不重复经过同一点的**通往答案 `G` 的道路。（箭头不能看不懂吧）。

原点是 `^`。
## 思路
那么根据题意，就可以写出一个最基础的暴力。

跟着路走，如果当前格子是啥就往哪里走。

能够获得：我也不知道 pts。

考虑优化。

由于是一个人类所以较为自然想到可以二分解决，此处以二分左右为例。

看当前竖列向左的箭头多还是向右的箭头多。如果向左的多自然向左，反之亦然。那么就考虑相等的情况。若相等，就对原点方向走。

但是！你会发现挂的很惨很惨。为何呢？

因为只二分一列并不能知道到底是往左还是往右，所以不能只二分格点，要二分中间的分割线。

也就是：
![](https://cdn.luogu.com.cn/upload/image_hosting/kgc8ffam.png)

那么我们就可以知道到底是在线的左边还是在线的右边部分了。

于是，便可以写出简单的二分。

**然后获得一个 WA。**

又是为啥呢？这样的操作次数太多了，请你自行计算。

那么再考虑如何优化这样一个二分。

我在上面提及过，既可以横向二分，又可以纵向二分，那是不是可以结合起来得到“四分”的效果呢？

就是这样。~~我挚爱的杰作~~。

但是！并不能直接把二分的代码套入“四分”中（改变二分边界）。因为有这样的 hack。

```
2
.>>>v
.^>vv
.^^vv
.^<<v
G<<<<
```
会直接导致你的二分方向变反。

但你不改变二分边界复杂度又不对了。

所以我们使用另一种方式：先左右二分再上下二分（先后无所谓）。统计进入**当前块**的次数来决定。

将每一次的询问记录到数组中，直接查询已知部分进入左右边界和上下边界进出当前块的次数就好。

细节见代码。

## Code
马蜂丑陋请多包涵，谢谢！

除掉大括号换行啥的可以更短。
```c++
#include<bits/stdc++.h>
using namespace std;
int n,C,y,x;
char a[4040][4040];//地图
char c;
void go(char s)//询问
{
	cout<<s<<endl; 
	cin>>c;
	a[y][x]=c;
}
bool can(int x){return (1<=x&&x<=n);}
void U(){y--;go('^');if(c=='G') exit(0);}//上下左右
void D(){y++;go('v');if(c=='G') exit(0);} 
void L(){x--;go('<');if(c=='G') exit(0);} 
void R(){x++;go('>');if(c=='G') exit(0);}
bool chk(int u,int d,int l,int r)//判断该往哪里走
{
	int sum=0;
	for(int i=l;i<=r;i++)//分别统计边界
	{
		if(can(u-1))
		{
			sum+=(a[u-1][i]=='v');
			sum-=(a[u][i]=='^');
		}
		if(can(d+1))
		{
			sum+=(a[d+1][i]=='^');
			sum-=(a[d][i]=='v');
		}
	}
	for(int i=u;i<=d;i++)
	{
		if(can(l-1))
		{
			sum+=(a[i][l-1]=='>');
			sum-=(a[i][l]=='<');
		}
		if(can(r+1))
		{
			sum+=(a[i][r+1]=='<');
			sum-=(a[i][r]=='>');
		}
	}
	return (sum==1-((C>=u&&C<=d)&&(C>=l&&C<=r)));
}
int main()
{
	cin>>n;
	x=y=C=n+1;n=(n<<1|1);
	int l=1,r=n,u=1,d=n,nw=0;
	while(1)
	{
		nw^=1;//换着方向来
		if(nw)
		{
			int mid=((l+r)>>1),b=y;
			while(x>mid)
			{
				L();
			}
			while(x<mid)
			{
				R();
			}
			
			
			if(l==r)//答案在这一列，不用二分了
			{
				while(u!=y)
				{
					U();
				}
				while(d!=y)
				{
					D();
				}
			}
			
			
			while(u!=y)//找出两列来比较该往哪里走
			{
				U();
			}
			R();
			while(y!=d)
			{
				D();
			}
			L();
			while(y!=b)
			{
				U();
			}
			
			
			if(chk(u,d,l,mid))
			{
				r=mid;
			}
			else
			{
				l=mid+1;
			}
			while(x>r)//走到合法区域去
			{
				L();
			}
			while(x<l)
			{
				R();
			}
		}
		else//下方同理
		{
			int mid=((u+d)>>1),b=x;
			while(y>mid)
			{
				U();
			}
			while(y<mid)
			{
				D();
			}
			
			
			if(u==d)
			{
				while(l!=x)
				{
					L();
				}
				while(x!=r)
				{
					R();
				}
			}
			
			while(x!=l)
			{
				L();
			}
			D();
			while(x!=r)
			{
				R();
			}
			U();
			while(x!=b)
			{
				L();
			}
			
			
			if(chk(u,mid,l,r))
			{
				d=mid;
			}
			else
			{
				u=mid+1;
			}
			while(y>d)
			{
				U();
			}
			while(y<u)
			{
				D();
			}
		}
	}
}
```
感谢你能看到这里，希望本题解对你有帮助！
