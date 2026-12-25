### P3291 [SCOI2016] 妖怪

想我这样的蒟蒻也只会用不优的方法来做的……

首先发现本质不同的环境就是形如 $(1,k)$ 的样子，此时妖怪战斗力为 $x+\frac{y}{k}+y+kx=x+y+(kx+\frac{y}{k})$。

发现 $(kx+\frac{y}{k})$ 就是著名的双钩函数，是一个经典的下凸函数，现在显然是若干下凸函数取 $\max$，求这个新函数的 $\min$。

首先下凸函数取 $\max$ 后还是下凸函数，对于凸函数，可以三分 $k$，求最值，时间 $O(n\log V)$。

这里的话精度容易炸，我大概要三分 $100$ 次左右或者精度设 $10^{-10}$ 才能过，还跑得很慢，有概率原来考场上过不了。

> upd：经过详细测试，不开 O2 是过不了的，所以这个做法仅供参考……

```cpp
const int N=1e6+100;
int n,x[N],y[N];
double check(double K){
	double res=0;
	rep(i,1,n) res=max(res,K*x[i]+y[i]/K+x[i]+y[i]);
	return res;
} 
bool _ED;
signed main(){
	fprintf(stderr,"%.20lf MB\n",(&_ST-&_ED)/1048576.0);
	//ios::sync_with_stdio(false);
	//cin.tie(0);cout.tie(0);
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	read(n);
	rep(i,1,n)read(x[i],y[i]);
	double l=1e-6,r=1e8,ans=inf;
	while(r-l>eps){
		double mid1=l+(r-l)/3,mid2=r-(r-l)/3;
		double fl=check(mid1),fr=check(mid2);
		ans=min({ans,fl,fr});
		if(fl<fr-eps) r=mid2;
		else l=mid1;
	}
	ans=min(ans,check((l+r)/2));
	printf("%.4lf\n",ans);
	fprintf(stderr,"%.4lf s\n",1.0*clock()/CLOCKS_PER_SEC);
	return 0;
}
```
