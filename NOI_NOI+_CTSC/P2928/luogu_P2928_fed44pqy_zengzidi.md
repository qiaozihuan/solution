这是一道数学题，对于一个杀手，他在时刻 $t$ 与贝茜的距离为 $\sqrt{(B_X+BV_Xt-X-V_Xt)^2+(B_Y+BV_Yt-Y-V_Yt)^2}$。\
其中 $(B_X,B_Y)$、$(BV_X,BV_Y)$ 为贝茜的初始位置及速度，$(X,Y)$、$(V_X,V_Y)$ 为杀手的初始位置及速度。\
带入题面杀手的攻击时间 $t$ 就是 $\sqrt{(B_X+BV_Xt-X-V_Xt)^2+(B_Y+BV_Yt-Y-V_Yt)^2}\le R$ 的解。\
两边同时平方后就是 $(B_X+BV_Xt-X-V_Xt)^2+(B_Y+BV_Yt-Y-V_Yt)^2\le R^2$，注意到这是一个二次不等式，直接求解即可。

计算出每个杀手的攻击的时间的区间的两端点后，排序后从小到大处理即可，处理到杀手开始攻击的时间答案就加 1，反之减 1，记录处理时出现的最大值即可。

:::success[code]
~~代码💩真不能怪我，谁让这个不能用 `x1` 这些做
变量名呢~~。
```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define int long long
#define un unsigned
using namespace std;
using namespace __gnu_pbds;
const int maxn=1e5+15,maxm=2e7+5,inf=1e17,mod=998244353;
const long double eps=1e-12;
//const un int P3=869553268631,P4=989939353759;
//const un int P1=837052955885033,P2=942496228041367;
int n,bx,by,bvx,bvy,R,m;
struct ss
{
	long double x;
	int op;
}aa[maxn];
struct _2_
{
	int _2x,_1x,_0x;
};
_2_ operator * (_2_ x,_2_ y)
{
	_2_ ans={0,0,0};
	ans._2x=x._1x*y._1x;
	ans._1x=x._1x*y._0x+x._0x*y._1x;
	ans._0x=x._0x*y._0x;
	return ans;
}
_2_ operator + (_2_ x,_2_ y)
{
	x._2x+=y._2x;
	x._1x+=y._1x;
	x._0x+=y._0x;
	return x;
}
_2_ make_2(int _2x,int _1x,int _0x)
{
	_2_ O;O._0x=_0x,O._1x=_1x,O._2x=_2x;
	return O;
}
pair<long double,long double>query(_2_ f,int y)
{
	int a=f._2x,b=f._1x,c=f._0x-y;
	if(a==0)//bx+c=0
	{
		if(b)return {-(long double)c/b,-(long double)c/b};
		if(c<=0)return {0,inf};
		return {-1,-1};
	}
	if(b*b-4*a*c<0)return {-1,-1};
	if(a<0)a=-a,b=-b,c=-c;
	return {(-b-sqrt((long double)b*b-4.0*a*c))/(2.0*a),(-b+sqrt((long double)b*b-4.0*a*c))/(2.0*a)};
}
bool cmp(ss A,ss B)
{
	return A.x<B.x;
}
signed main()
{
//	freopen("in.in","r",stdin);
//	freopen("nung.in","r",stdin);
//	freopen("nung.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>R>>bx>>by>>bvx>>bvy;
	for(int i=1;i<=n;i++)
	{
		int x,y,vx,vy;
		cin>>x>>y>>vx>>vy;
//		(bx+bvx*t-x-vx*t)*(bx+bvx*t-x-vx*t)+(by+bvy*t-y-vy*t)*(by-y+bvy*t-vy*t)<=R*R
		_2_ f=(make_2(0,bvx-vx,bx-x)*make_2(0,bvx-vx,bx-x))+(make_2(0,bvy-vy,by-y)*make_2(0,bvy-vy,by-y));
		pair<long double,long double>ans=query(f,R*R);
		if(ans.first==-1 && ans.second==-1)continue;
		if(ans.second<0)continue;
		ans.first=max(ans.first,(long double)(0));
		aa[++m]={ans.first,1};
		aa[++m]={ans.second,-1};
	}
	sort(aa+1,aa+1+m,cmp);
	int now=0,mx=0;
	for(int i=1;i<=m;i++)
	{
		now+=aa[i].op;
		mx=max(mx,now);
	}
	cout<<mx<<'\n';
	return 0;
}	
/*
*/
```

:::
