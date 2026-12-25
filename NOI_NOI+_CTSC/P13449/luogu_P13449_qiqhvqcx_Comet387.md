提供一个能稳定通过的启发式做法。

我们充分发扬人类智慧：

将所有点按照 Hilbert order 排序。

Hilbert order 可以理解为用一条连续的曲线扫描整个二维平面，然后按照点被扫描到的先后顺序排序。

- 首先平面被一个大正方形包含。
- 一级 Hilbert：把这个大正方形平均分成四个小正方形（分为左下、右下、右上、左上），然后按照左下、右下、右上、左上的顺序扫描。
    - 具体方向不唯一，不同实现可能整体旋转或翻转，但只要保持 Hilbert 曲线的连续递归结构即可。
- 二级 Hilbert：把一级里面的每一块继续拉出来，分成四个小正方形，然后用经过旋转或翻转的 Hilbert 曲线顺序，使整条曲线始终保持连续。
- 以此类推，递归下去，最终会经过整个 $2^k \times 2^k$ 网格里的每个格子一次。
- 我们把每个格子按照最后一级 Hilbert 的扫描顺序进行排序即可。

这个排序方式的优势是，一般来说，离得近的点在排序后的数组中隔的不会太远。但是还是有被卡的风险，因此我们在排序之前先把点随机平移、旋转。

然后就是枚举，每个点我们只取它后面的 $100$ 个点，对于这 $100$ 个点中的每一个，也只取它后面的 $100$ 个点，然后验证这三个点。

需要加一个剪枝（by @[fish_love_cat](/user/754021)）：

> 三角形的周长一定不短于任意一条边的两倍。
>
> 所以如果目前确定的边不短于答案的一半，那么剪枝掉不计算答案。

然后就能通过了。

:::success[Code]
其中 hilbert_order 函数由 ChatGPT 辅助实现。
```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,a,b) for(int i(a);i<=(b);++i)
#define req(i,a,b) for(int i(a);i>=(b);--i)
using namespace std;
char buf[1<<23],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<23,stdin),p1==p2)?EOF:*p1++)
template<typename TP> inline TP read(TP &num)
{
	TP x=0;
	int f=0;
	char ch=getchar();
	while(ch<48||ch>57) f|=ch=='-',ch=getchar();
	while(48<=ch&&ch<=57) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return num=f?-x:x;
}
template<typename ...Args> inline void read(Args &...args)
{
	(read(args),...);
}
template<typename TP> inline void write(TP x)
{
	(x<0)?(putchar('-'),x=-x):0;
	(x>9)?(write(x/10),0):0;
	putchar((x%10)^48);
}
template<typename TP> inline void writeln(TP x)
{
	write<TP>(x);
	puts("");
}
using ull=uint64_t;
ull hilbert_order(ull x,ull y,int pow,int rot=0)
{
	if(!pow) return 0;
	ull hpow=1ull<<(pow-1);
	int seg;
	if(x<hpow) seg=y<hpow?0:3;
	else seg=y<hpow?1:2;
	seg=(seg+rot)&3;
	int dt[4]={3,0,0,1};
	ull nx=x&(hpow-1),ny=y&(hpow-1),subsz=1ull<<(2*pow-2);
	ull res=seg*subsz,add=hilbert_order(nx,ny,pow-1,(rot+dt[seg])&3);
	if(seg==1||seg==2) res+=add;
	else res+=subsz-add-1;
	return res;
}
signed main()
{
	int T; read(T);
	rep(testcase_id,1,T)
	{
		int n; read(n);
		double ans=1e18;
		vector<tuple<double,double,ull>> a(n);
		vector<int> bx(n),by(n),vx,vy;
		rep(i,0,n-1)
		{
			int _x,_y; read(_x,_y);
			bx[i]=_x,by[i]=_y;
			vx.push_back(_x),vy.push_back(_y);
			int __x=_x+114514,__y=_y+1919810;
			double x=__x*cos(514.114)-__y*sin(514.114),y=__x*sin(514.114)+__y*cos(514.114);
			x+=1919810,y+=114514;
			a[i]={x,y,0};
		}
		sort(vx.begin(),vx.end()),vx.erase(unique(vx.begin(),vx.end()),vx.end());
		sort(vy.begin(),vy.end()),vy.erase(unique(vy.begin(),vy.end()),vy.end());
		int Lg=1;
		while((1ull<<Lg)<max(vx.size(),vy.size())) ++Lg;
		rep(i,0,n-1)
		{
			ull x=lower_bound(vx.begin(),vx.end(),bx[i])-vx.begin();
			ull y=lower_bound(vy.begin(),vy.end(),by[i])-vy.begin();
			get<2>(a[i])=hilbert_order(x,y,Lg);
		}
		auto comp=[&](auto x,auto y)->bool{return get<2>(x)<get<2>(y);};
		int ADD=100;
		auto RUN=[&]()->void
		{
			auto dist=[&](double x1,double y1,double x2,double y2){return sqrtl((x1-x2)*(x1-x2)+(y1-y2)*(y1-y2));};
			rep(i,1,n) rep(j,i+1,min(i+ADD,n))
			{
				auto [x1,y1,h1]=a[i-1]; auto [x2,y2,h2]=a[j-1];
				double dis1=dist(x1,y1,x2,y2);
				if(dis1*2>ans) continue;
				rep(k,j+1,min(j+ADD,n))
				{
					auto [x3,y3,h3]=a[k-1];
					double dis=dis1+dist(x2,y2,x3,y3)+dist(x3,y3,x1,y1);
					ans=min(ans,dis);
				}
			}
		};
		sort(a.begin(),a.end(),comp),RUN();
		printf("Case #%lld: %.10lf\n",testcase_id,ans);
	}
	return 0;
}
```
:::
