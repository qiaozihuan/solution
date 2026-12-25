如果确定了爆炸地点，最大半径是距所有建筑距离的最小值和 $R$ 取 $\min$。

最优爆炸地点不好求，考虑模拟退火。

照着模板写一发，发现样例都无法通过。

观察一下退火时的位置。发现离敌人太远了，答案都是 $0$ 导致一直乱动。

取敌人的位置作为初始位置，对于多个敌人则取答案最优的。

但还是无法通过，跑大样例发现在温度高时太容易跳远了，导致最后答案都是 $0$。

考虑将跳的距离的范围设为一个与温度负相关的函数，我使用的是反比例函数。

最后还有卡时，若没到设定时间则跑多遍退火，初始值为上一遍最后的位置。

```cpp
#include<bits/stdc++.h>
#define N 1005
using namespace std;using db=double;
mt19937 rd(20120412);int lim=CLOCKS_PER_SEC*0.95;
db X,Y;int n,m,R,ans,xa[N],ya[N],r[N],xb[N],yb[N];
constexpr db st=1e7,ed=1e-4,d=0.999412,D=10,eps=1e-6;
db dis(db x,db y,db p,db q){return sqrt((x-p)*(x-p)+(y-q)*(y-q));}
int calc(int x,int y){
	db v=R;for(int i=1;v>eps&&i<=n;i++)
		v=min(v,dis(x,y,xa[i],ya[i])-r[i]);
	if(v<eps) return 0;int res=0;
	for(int i=1;i<=m;i++) res+=dis(x,y,xb[i],yb[i])<v+eps;
	return res;
}
void SA(){
	int now=calc(X,Y);
	for(db T=st;T>ed;T*=d){
		uniform_real_distribution<>rng(-D/T,D/T);
		db p=X+rng(rd),q=Y+rng(rd);int cnt=calc(p,q);
		if(uniform_real_distribution<>(0,1)(rd)<exp((cnt-now)/T))
			X=p,Y=q,ans=max(ans,now=cnt);if(clock()>lim) break;
	}
}
int main(){
	scanf("%d%d%d",&n,&m,&R);
	for(int i=1;i<=n;i++) scanf("%d%d%d",xa+i,ya+i,r+i);
	for(int i=1;i<=m;i++) scanf("%d%d",xb+i,yb+i);
	for(int i=1;i<=m;i++){
		int cnt=calc(xb[i],yb[i]);
		if(cnt>ans) ans=cnt,X=xb[i],Y=yb[i];
	}for(;clock()<lim;SA());printf("%d",ans);
	return 0;
}
```
