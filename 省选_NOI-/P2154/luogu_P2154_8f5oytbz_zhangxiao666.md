### 前言：
前置芝士：
1. 组合数

1. 离散化

1. 树状数组

### 题意：
[题目传送门](https://www.luogu.com.cn/problem/P2154)

我们把常青树设为 $1$，墓地设为 $0$。一个墓地的值为该点上下左右都恰好选出 $k$ 个点的方案数。求所有墓地值的总和。

### 思路：
首先对于一个墓地 $i$，根据题意，它的值就是 $C_{up_i}^k\times C_{down_i}^k\times C_{left_i}^k\times C_{right_i}^k$（$up,down,left,right$ 分别表示上下左右 $1$（常青树）的数量）。不过就这么暴力枚举每个点，看一下数据范围，~~得跑明年去~~。

但是 $W$ 的范围很小，也就是说对答案有贡献的点很少，没有贡献的完全不用考虑。

说白了，就是离散化。

再说明白点，如果某一列没有常青树，就不用考虑这一列。

将点离散化重新编号后，就可以步入正题了。

其实，对于两个 $x$ 坐标相同的点 $(x,y1)$ 与 $(x,y2)$，根据上面的式子，他们中间的点的总贡献即为 

$$C_{up_{y1}}^k\times C_{down_{y2}}^k\times \sum_{y1<i<y2} C_{left_i}^k\times C_{right_i}^k$$

前面的 $C_{up_{y1}}^k\times C_{down_{y2}}^k$ 是可以直接求出的（预处理组合数），后面那个 $\sum$ 里的东西显然可以用树状数组维护。

具体的，每加入一个点，就对应地维护这个点的值（值就是组合数的值），并且求那个 $y1$ 至 $y2$ 间的和，显然就是一个单点修改、区间查询的问题，自然就能用树状数组维护啦。

梳理一下，有三点 :
1. 将点离散化。

1. 枚举每一个区间（上面提到的 $x$ 坐标相同的两个点间的点）。

1. 将每个区间组合数的和用树状数组维护。

下面就可以愉快的写代码了。

### 代码：
请勿抄袭
```cpp
#include<bits/stdc++.h>
#define int long long//黑科技（doge 
using namespace std;
const int N=1e5+10;
const int mod=2147483648;
int n,m,w,k,top,ans;//n,m,w,k与题中含义一致，top为树状数组下标上限，ans为答案 
int tr[N];//树状数组 
struct stu{//结构体，存常青树坐标 
	int x,y;
}a[N];
int C[N][15];//组合数 
int sum_x[N],sum_y[N];//x，y坐标上每行常青树的数量，方便判断前后是否满足k 
int sum[N],last[N];//sum为前缀和，last为上一个的值，便于处理区间与维护 
int tmp[N];//记录编号，用于离散化 
inline int read()
{
	register int f=1,s=0;register char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-') f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){s=s*10+ch-'0';ch=getchar();}
	return f*s;
}
inline bool cmp1(stu a1,stu a2){return a1.x<a2.x||(a1.x==a2.x&&a1.y<a2.y);}//按x坐标排序 
inline bool cmp2(stu a1,stu a2){return a1.y<a2.y||(a1.y==a2.y&&a1.x<a2.x);}//按y坐标排序 
inline int lowbit(int x){return x&-x;}//树状数组经典操作 
inline void change(int x,int val)//单点修改 
{
	while(x<=top)
	{
		tr[x]+=val;
		x+=lowbit(x);
	}	
} 
inline int ask(int x)//区间查询 
{
	int num=0;
	while(x)
	{
		num+=tr[x];
		x-=lowbit(x); 
	}
	return num;
}
inline void init()//离散化 
{
	int cnt=0;
	sort(a+1,a+w+1,cmp1);//x坐标离散化 
	for(int i=1;i<=w;i++)
	{
		if(i==1||a[i].x!=a[i-1].x) cnt++;//不相等，新开个编号 
		tmp[i]=cnt;//记录编号 
	}
	for(int i=1;i<=w;i++)
	{
		a[i].x=tmp[i];//赋值为离散化后的编号 
		sum_x[a[i].x]++;//统计该行常青树的数量 
	}
	cnt=0;
	sort(a+1,a+w+1,cmp2);//y坐标离散化,以下部分同上 
	for(int i=1;i<=w;i++)
	{
		if(i==1||a[i].y!=a[i-1].y) cnt++;
		tmp[i]=cnt;
	}
	for(int i=1;i<=w;i++)
	{
		a[i].y=tmp[i];
		sum_y[a[i].y]++; 
	}
}
inline void make_C()//预处理组合数 
{
	C[0][0]=1;
	for(int i=1;i<=w;i++)
	{
		C[i][0]=1;
		for(int j=1;j<=min(i,k);j++) C[i][j]=C[i-1][j-1]+C[i-1][j];//组合数递推公式 
	}
}
signed main()
{
	n=read(),m=read();
	w=read();
	for(int i=1;i<=w;i++)
	{
		a[i].x=read();
		a[i].y=read();
	}
	k=read();
	init();
	make_C();
	top=a[w].y;//树状数组上界即为最大的y坐标 
	sort(a+1,a+w+1,cmp1);//重新按x排序，保证区间连续 
	int tree_sum=0;//区间内树的数量 
	for(int i=1;i<=w;i++)
	{
		if(a[i].x!=a[i-1].x) tree_sum=0;//不相等，新开个区间，输的数量清零 
		tree_sum++;//数增加 
		sum[a[i].y]++;//维护前缀和 
		int val=0;
		if(sum[a[i].y]>=k&&sum_y[a[i].y]-sum[a[i].y]>=k) //两边树的数量都不小于k才能计算 ,这个式子根据数组定义不难理解 
			val=(C[sum[a[i].y]][k]*C[sum_y[a[i].y]-sum[a[i].y]][k])%mod;//调用组合数即可（别忘了取模） 
		change(a[i].y,val-last[a[i].y]);last[a[i].y]=val; //修改（change函数之所以要用val-一下，是因为我写的change函数是加上而不是直接改，根据个人喜好写即可） 
		if(i!=w&&a[i].x==a[i+1].x&&a[i+1].y-a[i].y>1&&tree_sum>=k&&sum_x[a[i].x]-tree_sum>=k)
			//不越界，x坐标为同一区间，y坐标中间有点，两边树都满足（与上面同理，只是坐标换了） 
		{
			ans=(ans+(C[tree_sum][k]*C[sum_x[a[i].x]-tree_sum][k]%mod*(ask(a[i+1].y-1)-ask(a[i].y)))%mod)%mod;//记录答案（就是题解的公式加上取模） 
		} 
	}
	printf("%lld\n",ans);//输出即可 
	return 0;
}
```

希望这篇题解能帮到你。

~~写题解不易，点个赞呗qwq~~
