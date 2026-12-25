本文将给出确定性算法，而不是模拟退火。

~~也就是说我们可以随心所欲的卡模拟退火了。看我大发神威卡掉所有题解。~~

引理一：

> 若答案 $\ge2$，则一定存在最优解使得爆炸的边界上有至少 $2$ 个人。

证明，考虑边界上有 $\le1$ 个人时缩小范围一定仍然合法。

所以枚举边界上有哪两个人，可以看到过这两人的圆的圆心都在两人的中垂线上。（废话）

![](https://cdn.luogu.com.cn/upload/image_hosting/t4f2lc5s.webp)


引理二：

> 此时将爆炸的圆心表示为 $(x_m+k\times x_d,y_m+k\times y_d)$，其中 $x_d^2+y_d^2=1$，则 $k$ 的取值范围是一个连续区间（或者为空）。

证明，将一个建筑转化为无数个点，则每个点都对应一条限制形如 $k\le x$ 或 $k\ge x$ 或者不限制（因为圆在两人连线某一侧的扩张是单调的），于是显然。

引理三：

> 假设 $k\in[l,r]$，取 $k=l$ 和 $k=r$ 进行检验更新答案即可。（怎么求的后面再说。）

证明，考虑某个最优解是这个样子

![](https://cdn.luogu.com.cn/upload/image_hosting/gv7zb1oq.webp)

逐步以边界上那两个人为基点扩大这个圆，然后发现有一个人要掉出去了。

![](https://cdn.luogu.com.cn/upload/image_hosting/w04sphpf.webp)

此时我们改变一下策略，以相邻的在边界上的两个人为基点继续扩大。

（反正就是以某种手法保持边界上有两个人然后不断扩大）

![](https://cdn.luogu.com.cn/upload/image_hosting/4bw8akqt.webp)

一直扩大直到撞到建筑或者撑满半径 $R$，这一个解一定被我们检测过，这样我们就证明了一定可以取到最优解。

最终复杂度 $O(m^3+m^2n)$，不过 $m^3$ 前面的常数很小，只有简单的加法，乘法，比较，不用卡常（已测试[最高压情况](https://www.luogu.com.cn/record/311279146)，可以看到只需要 $540$ms，不会超时）。

:::info[求出取值范围所需要的式子]

平移坐标系使得两人中点与原点重合，设现在两人坐标分别为 $(x,y),(-x,-y)$，某个建筑坐标为 $(x_b,y_b)$，要将其变为以两人连线为 $y$ 轴，两人中垂线为 $x$ 轴的坐标系（也就是旋转一个角度使得两个人都在 $y$ 轴上）。

设旋转 $\theta$ 角度，则建筑最终坐标为 $(x_b\cos\theta-y_b\sin\theta,x_b\sin\theta+y_b\cos\theta)$，也就是 

$$(\cfrac{x_by-y_bx}{\sqrt{x^2+y^2}},\cfrac{x_bx+y_by}{\sqrt{x^2+y^2}})$$

---

设炸弹的坐标为 $(k,0)$，选定两人到其中垂线的距离为 $L$，某个建筑的坐标为 $(x_b,y_b)$，半径为 $r_b$，则有不等式

$$(k-x_b)^2+y_b^2\ge(\sqrt{L^2+k^2}+r_b)^2$$

展开。

$$k^2-2kx_b+x_b^2+y_b^2\ge L^2+k^2+2r_b\sqrt{L^2+k^2}+r_b^2$$

$$x_b^2+y_b^2-r_b^2-L^2-2kx_b\ge 2r_b\sqrt{L^2+k^2}$$

记 $t=x_b^2+y_b^2-r_b^2-L^2$。

$$t-2kx_b\ge2r_b\sqrt{L^2+k^2}$$

$$
\begin{cases}
t^2-4tkx_b+4k^2x_b^2\ge4r^2_b(L^2+k^2)
\\
t-2kx_b\ge0
\end{cases}
$$

$$
\begin{cases}
4(x_b^2-r_b^2)k^2-4tx_bk+(t^2-4r_b^2L^2)\ge0
\\
2x_bk\le t
\end{cases}
$$

判一下各种正负，然后大力解不等式即可。
:::

注意特判一下一堆点叠在一起的情况。

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const double eps=1e-5;
int n,m,R,ans;
int xb[1005],yb[1005],rb[1005];
int xp[1005],yp[1005];
void check(const double&x,const double&y,const double&r){
	int cnt=0;
	for(int i=1;i<=m;++i)if((xp[i]-x)*(xp[i]-x)+(yp[i]-y)*(yp[i]-y)<r+eps)++cnt;
	ans=max(ans,cnt);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>R;
	for(int i=1;i<=n;++i)cin>>xb[i]>>yb[i]>>rb[i];
	for(int i=1;i<=m;++i)cin>>xp[i]>>yp[i];
	for(int i=1;i<=m;++i){
		int cnt=0;
		for(int j=1;j<=m;++j)cnt+=(xp[i]==xp[j]&&yp[i]==yp[j]);
		ans=max(ans,cnt);
	}
	cout<<fixed<<setprecision(5);
	for(int i=1;i<=m;++i)for(int j=i+1;j<=m;++j){
		if(xp[i]==xp[j]&&yp[i]==yp[j])continue;
		double mx=(xp[i]+xp[j])/2.0,my=(yp[i]+yp[j])/2.0;
		double x=xp[i]-mx,y=yp[i]-my;
		double L=sqrt(((xp[i]-xp[j])*(xp[i]-xp[j])+(yp[i]-yp[j])*(yp[i]-yp[j]))/4.0);
		if(L>R+eps)continue;
		const double rr=sqrt(max(eps,R*R-L*L)),ll=-rr;
		double lk=ll,rk=rr;
		for(int k=1;k<=n;++k){
			double xxb=xb[k]-mx,yyb=yb[k]-my;
			double xx=(xxb*y-yyb*x)/L,yy=(xxb*x+yyb*y)/L;
			double t=xx*xx+yy*yy-rb[k]*rb[k]-L*L;
			double a=4*(xx*xx-rb[k]*rb[k]),b=-4*t*xx,c=t*t-4*rb[k]*rb[k]*L*L,d=2*xx;
			double l1,r1,l2,r2,l3,r3;
			if(fabs(a)<eps){
				if(fabs(b)<eps){
					if(c<-eps)l1=l2=1,r1=r2=-1;
					else l1=l2=ll,r1=r2=rr;
				}else if(b>0)l1=l2=-c/b,r1=r2=rr;
				else l1=l2=ll,r1=r2=-c/b;
			}else{
				double dt=b*b-4*a*c;
				if(a>0){
					if(dt<-eps)l1=l2=ll,r1=r2=rr;
					else{
						dt=sqrt(max(dt,eps));
						l1=ll,r2=rr,r1=(-b-dt)/(a*2),l2=(-b+dt)/(a*2);
						if(r1>l2)swap(l2,r1);
					}
				}else{
					if(dt<-eps)l1=l2=1,r1=r2=-1;
					else{
						dt=sqrt(max(dt,eps));
						l1=l2=(-b-dt)/(a*2),r1=r2=(-b+dt)/(a*2);
						if(l1>r1)swap(l1,r1),swap(l2,r2);
					}
				}
			}
			if(fabs(d)<eps){
				if(t<-eps)l3=1,r3=-1;
				else l3=ll,r3=rr;
			}else if(d>0)l3=ll,r3=t/d;
			else l3=t/d,r3=rr;
			if(max(l1,l3)<min(r1,r3)+eps)lk=max({lk,l1,l3}),rk=min({rk,r1,r3});
			else lk=max({lk,l2,l3}),rk=min({rk,r2,r3});
			if(lk>rk+eps)break;
		}
		if(lk>rk+eps)continue;
		double xx=lk*y/L+mx,yy=-lk*x/L+my;
		check(xx,yy,(xx-xp[i])*(xx-xp[i])+(yy-yp[i])*(yy-yp[i]));
		xx=rk*y/L+mx,yy=-rk*x/L+my;
		check(xx,yy,(xx-xp[i])*(xx-xp[i])+(yy-yp[i])*(yy-yp[i]));
	}
	cout<<ans<<"\n";
	return 0;
}
```
:::
