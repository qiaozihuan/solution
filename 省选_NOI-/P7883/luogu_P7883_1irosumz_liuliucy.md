这道题显然可以直接用类似归并排序的方法写，我们先将区间分成 $[1,mid]$ 到 $[mid+1,r]$ 分别求最小距离 $d$ ，然后再求左右两边通过 $mid$ 的最小距离。如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/825g925u.png))

我们先二分 $A$，$B$ 点与 $C$，$D$ 点，求出最小距离为 $\sqrt{5}$，但显然不是正确答案，所以我们要搜索过 $mid$ 的最小距离，我们搜索 $[l,r]$ 区间的点，如果两点之间的 $x$ 轴距离小于两边的最小距离（否则不可能更优），则存入 $temp$ 数组中然后再两两之间再进行计算比较。

但是如果直接开 `long long`，毫无疑问会直接超时，所以我们用 `double` 直接储存距离，最后再平方求答案。
### CODE
记得最后要四舍五入。
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long inf=1e18;
double sqr(double a){return a*a;}
struct xx{
	double x,y;
}a[400001];
double dis(xx a,xx b){
	return sqrt(sqr(a.x-b.x)+sqr(a.y-b.y));
}
int b[400001];
bool cmp(int x,int y){
	return a[x].y<a[y].y;
}
bool cmp1(xx a,xx b){
	return a.x<b.x||a.x==b.x&&a.y<b.y;
}
double cdq(int l,int r){
	int mid=l+r>>1;
	if(l==r)return inf;
	if(r-l==1)return dis(a[l],a[r]);
	double d=min(cdq(l,mid),cdq(mid+1,r));
	b[0]=0;
	for(int i=l;i<=r;i++){
		if(d>fabs(a[i].x-a[mid].x)){
			b[++b[0]]=i; 
		}
	}
	sort(b+1,b+1+b[0],cmp);
	for(int i=1;i<=b[0];i++){
		for(int j=i+1;j<=b[0];j++){
			if(fabs(a[b[j]].y-a[b[i]].y)>=d)break;
			d=min(dis(a[b[j]],a[b[i]]),d);
		}
	}
	return d;
}
int n;
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++)scanf("%lf%lf",&a[i].x,&a[i].y);
	sort(a+1,a+1+n,cmp1);
	double p=cdq(1,n);
	printf("%lld",(long long)(round(p*p))); 
} 
```
