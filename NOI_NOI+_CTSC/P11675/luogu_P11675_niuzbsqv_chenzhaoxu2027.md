哎这题真恶心。

题面：[link](https://www.luogu.com.cn/problem/P11675)

首先我们观察，发现重要结论：

- 我们可以在第一象限内划分出很多个可经块。如图：

- ![](https://cdn.luogu.com.cn/upload/image_hosting/okycc135.png)

- 非红色部分就是可经块，红色部分是摄影直线及其夹着的部分，显然走进这些部分没有意义。

- 由于这是直线，我们可以知道，这里面每一个彩色块一定是凸的。

- 因此，比如我们想要从橙色块的横轴部分走到橙色块的纵轴部分，是一定可以走直线的。这样一来，每一个块就只需要使用四个整数 $x_{mn},y_{mn},x_{mx},y_{mx}$ 就可以表示。

- 所以我们如果离开了横轴，就一定会走一条直线直接去到纵轴。

- 而反复在横轴和纵轴之间横跳是不优的。

- 综上，最优路径一定是一段横 + 一段斜 + 一段竖。并且斜的这一段肯定是在同一个块中的。

由于 $X$，$Y$ 都是定值，我们如果确定下来了我们要走的块，那么最短路的值就定了下来。

所以我们维护所有的块和所有块对应的最短路的长度值即可。可以使用 set 维护。时间复杂度就是 $O(n \log_2 n)$ 的。

维护也有说法。一个块显然可以使用四个值：$x_{mn},x_{mx},y_{mn},y_{mx}$ 表示我们新加入一条直线时需要寻找哪些块被该直线经过，这就需要同时二分这条直线的 $x$ 所在的块和这条直线的 $y$ 所在的块。但是 set 只支持对某一个维度二分，这咋搞？

我不会什么聪明的手段，于是我开了两个 set 维护块，一个按 $x_{mx}$ 排序，另一个按 $y_{mx}$ 排序，站在上帝视角的我们知道这两个 set 其实相同，但是不这么干我是真不知道怎么维护。

然后就没啥细节了。注意 set 的迭代器引起的问题即可。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,T,X,Y;
struct line{
	int t,x,y;
}L[300005];
struct BLOCK_x{
	int xmn,ymn,xmx,ymx;
	bool operator < (const BLOCK_x &a) const{
		return xmx<a.xmx;
	}
}tmpux,tmpvx;
struct BLOCK_y{
	int xmn,ymn,xmx,ymx;
	bool operator < (const BLOCK_y &a) const{
		return ymx<a.ymx;
	}
}tmpuy,tmpvy;
set<BLOCK_x> S_x;//按x排序的所有块
set<BLOCK_y> S_y;//按y排序的所有块
//事实上S_x和S_y完全相等。
set<double> I;//所有块对应的最短路长度。
double C(int a,int b){
	int A=a*a+b*b;
	double B=A;
	double P=sqrt(B);
	return P;
}
double calc(int xmn,int ymn,int xmx,int ymx){//计算从X走到Y经过(xmn，ymn，xmx，ymx)这个块的最短路长度。
	int l=X,r=Y;
	double ans=0;
	if(X<xmn){
		l=xmn;
		ans+=xmn-X;
	}
	else if(X>xmx){
		l=xmx;
		ans+=X-xmx;
	}
	if(Y<ymn){
		r=ymn;
		ans+=ymn-Y;
	}
	else if(Y>ymx){
		r=ymx;
		ans+=Y-ymx;
	}
	ans+=C(l,r);
	return ans;
}
void Fabric(line F){
	//对于新加的一条线，我们需要找出它的X或Y位于哪一个块中。
	//这时我们先使用F.x在S_x中二分出ux，再使用F.y在S_y中二分出vy。然后再在S_x中查找等于vy的那个块vx，S_y同理。
	auto ux=S_x.lower_bound({F.x,0,F.x,0});
	auto vy=S_y.lower_bound({0,F.y,0,F.y});
	auto vx=S_x.lower_bound({vy->xmn,0,vy->xmx,0});
	auto uy=S_y.lower_bound({0,ux->ymn,0,ux->ymx});
	tmpux=*ux;
	tmpuy=*uy;
	tmpvx=*vx;
	tmpvy=*vy;
	if((ux->xmn)>(vx->xmn)){
		swap(ux,vx);
		swap(uy,vy);
	}
	tmpux=*ux;
	tmpuy=*uy;
	tmpvx=*vx;
	tmpvy=*vy;
	auto Vx=next(vx);
	auto Vy=next(vy);
	auto Ux=next(ux);
	auto Uy=next(uy);
	for(;ux!=Vx;ux=Ux){
		I.erase(calc(ux->xmn,ux->ymn,ux->xmx,ux->ymx));
		Ux=S_x.erase(ux);
	}
	for(;uy!=Vy;uy=Uy){
//		这里不要再删一次I。
		Uy=S_y.erase(uy);
	}
	if(min(tmpux.xmx,F.x)>=tmpux.xmn&&min(tmpux.ymx,F.y)>=tmpux.ymn){
		I.insert(calc(tmpux.xmn,tmpux.ymn,min(tmpux.xmx,F.x),min(tmpux.ymx,F.y)));
		S_x.insert({tmpux.xmn,tmpux.ymn,min(tmpux.xmx,F.x),min(tmpux.ymx,F.y)});
		S_y.insert({tmpux.xmn,tmpux.ymn,min(tmpux.xmx,F.x),min(tmpux.ymx,F.y)});
	}
	if(tmpvx.xmx>=max(tmpvx.xmn,F.x)&&max(tmpvx.ymn,F.y)){
		I.insert(calc(max(tmpvx.xmn,F.x),max(tmpvx.ymn,F.y),tmpvx.xmx,tmpvx.ymx));
		S_x.insert({max(tmpvx.xmn,F.x),max(tmpvx.ymn,F.y),tmpvx.xmx,tmpvx.ymx});
		S_y.insert({max(tmpvx.xmn,F.x),max(tmpvx.ymn,F.y),tmpvx.xmx,tmpvx.ymx});
	}
}
signed main(){
	cin>>n>>T>>X>>Y;
	for(int i=1;i<=n;i++){
		cin>>L[i].t>>L[i].x>>L[i].y;
	}
	S_x.insert({0,0,10000000,10000000});//加入哨兵防止越界。
	S_y.insert({0,0,10000000,10000000});
	I.insert(calc(0,0,10000000,10000000));
	int Cur=0;
	for(int i=0;i<T;i++){
		while(Cur<n&&L[Cur+1].t<=i){
			Cur++;
			Fabric(L[Cur]);
		}
		int ans=floor(*I.begin());
		cout<<ans<<"\n";
	}
	return 0;
}
```
