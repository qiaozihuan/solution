首先可以枚举进入的点，把问题拆成两部分 $f_i+g_i$，表示 $S$ 到 $i$ 的距离和 $T$ 到 $i$ 的距离。

### S

考虑如何求 $S$ 到 $i$ 的距离。

先考虑 $0\le x_S\le \max x_i，y_S<0$ 的情况。这样我们就有 $f_1=dis(S,p_1)$，然后求解后面的点是一个类似凸包的过程：

我们按照**题目所给顺序**做一遍凸包，维护每个时刻的上凸包。对于每个 $i$，先把一些点 pop 掉，然后记剩下的第一个点为 $j$，则有 $f_i\gets f_j+dis(i,j)$。

对剩下的 $y_S<0$ 的情况，做凸包时要分情况加入点 $S$，因为有一些点是可以 $S$ 直线到达的。

对于 $y_S\ge 0$ 的情况，我们分成 $S$ 左边的点和右边的点。做 $S\to 1$ 和 $S\to n$ 两遍凸包。然后用 $f_n\gets f_1+dis(1,n)$ 和 $f_1\gets f_n+dis(1,n)$ 做两遍更新。若被更新，再从左到右和从右到左再做一遍更新，因为最优路线可能是从下面绕过来的。

### T

$i$ 到 $T$ 的距离是同样的做法。我们可以对图做一个转换：

- 先上下翻转
- 然后去掉最上面一条边（原来的最下面）
- 在左侧、右侧加一条边，长度 $>10^6$

如图，这样我们就完成了转化，增加了 $4$ 个点，然后和 $S$ 一样的做法就行。

![](https://cdn.luogu.com.cn/upload/image_hosting/jzd9uux3.webp?x-oss-process=image/resize,m_lfit,h_180)![](https://cdn.luogu.com.cn/upload/image_hosting/ah3mlw2o.webp?x-oss-process=image/resize,m_lfit,h_180)![](https://cdn.luogu.com.cn/upload/image_hosting/tamd8i5d.webp?x-oss-process=image/resize,m_lfit,h_180)

可以封装两个凸包，一个是从左到右，一个是从右到左。最多要求 $8$ 次凸包。

时间复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
ll rd(){ll x=0,f=1;char c=getchar();
	while(!isdigit(c)){if(c=='-')f=-1;c=getchar();}
	while(isdigit(c))x=x*10+c-'0',c=getchar();return x*f;}
struct dat{ll x,y;}a[100005];
dat operator-(dat a,dat b){return {a.x-b.x,a.y-b.y};}
ll wai(dat a,dat b){return a.x*b.y-a.y*b.x;}
ll n,b[100005];
double dis(dat a,dat b){ll x=a.x-b.x,y=a.y-b.y;return sqrt(x*x+y*y);}
void sr(ll op,ll bg,double *f){//op=0 st->bg->i op=1 bg->i op=2 st->i
	if(!op)f[bg]=min(f[bg],dis(a[n+1],a[bg]));
	ll p=1;b[1]=(op==2?n+1:bg);
	F(i,bg+(op<2),n){
		while(p>1&&wai(a[i]-a[b[p]],a[b[p]]-a[b[p-1]])<=0)p--;
		f[i]=min(f[i],f[b[p]]+dis(a[i],a[b[p]]));
		b[++p]=i;
	}
}void sl(ll op,ll bg,double *f){
	if(!op)f[bg]=min(f[bg],dis(a[n+1],a[bg]));
	ll p=1;b[1]=(op==2?n+1:bg);
	for(ll i=bg-(op<2);i;i--){
		while(p>1&&wai(a[i]-a[b[p]],a[b[p]]-a[b[p-1]])>=0)p--;
		f[i]=min(f[i],f[b[p]]+dis(a[i],a[b[p]]));
		b[++p]=i;
	}
}void sov(bool zh,double *f){
	ll gl=0,gr=n+1;
	F(i,1,n)
		if(a[i].x==a[n+1].x)f[i]=abs(a[n+1].y-a[i].y);
		else if(a[i].x<a[n+1].x)gl=i;
	for(ll i=n;i;i--)if(a[i].x>a[n+1].x)gr=i;
	if(gl)sl(2,gl,f);
	if(gr<=n)sr(2,gr,f);
	if(zh){
		f[1]=min(f[1],f[n]+a[n].x),sr(1,1,f);
		f[n]=min(f[n],f[1]+a[n].x),sl(1,n,f);
	}
}
double f[100005],g[100005];
int main(){
	n=rd();F(i,1,n/2)a[i*2-1].x=a[i*2].x=rd(),a[i*2].y=a[i*2+1].y=rd();
	F(i,1,n+4)f[i]=g[i]=1e18;
	
	f[n+1]=0/**/,a[n+1].x=rd(),a[n+1].y=rd();
	if(a[n+1].y<=0)sr(a[n+1].x<0?2:0,1,f),sl(a[n+1].x>a[n].x?2:0,n,f);
	else sov(1,f);//S
	
	for(ll i=n+2;i>2;i--)a[i]={a[i-2].x+1,5000000-a[i-2].y};
	a[1]={0,0},a[2]={0,a[3].y};
	a[n+3].x=a[n+4].x=a[n+2].x+1,a[n+3].y=a[n+2].y;
	n+=4;
	a[n+1].x=rd()+1,a[n+1].y=5000000-rd();
	sov(0,g);//T
	
	double ans=1e18;
	F(i,1,n-4)ans=min(ans,f[i]+g[i+2]);
	printf("%.5lf",ans);return 0;
}
```
