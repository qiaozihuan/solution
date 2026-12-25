只是初中的一些几何。不知道怎么评到紫的。

因为只有一行，圆或正方形的最上面和最下面的点就一定在凸包上。最左边的非三角形到最右边的非三角形的上面和下面都是直线。

先特判全是三角形的情况，答案为 $2n+1$。然后考虑最左边有 $k$ 个三角形。

（1）若第 $k+1$ 个为正方形

增加上面一条斜着的边，确定坐标后就可以知道它的长度。

![](https://cdn.luogu.com.cn/upload/image_hosting/rwmu0erp.webp)

（2）若第 $k+1$ 个为圆

那么我们要找到切点。你完全可以把数代进去算，但是因为 $n\le20$，所以不同的种类数只有 $20$ 种；精度要求只有 $10^{-6}$，我们可以枚举圆上 $10^7$ 个点，找到最接近切点的位置。因为圆的切线垂直于过切点的半径，所以只需要勾股定理判断一下。

找到切点以后，圆最上方的点到切点的弧长为 $\arccos(x)/2$，再加上切点到三角形顶点的距离。把它打成一个 $20$ 的表。

![](https://cdn.luogu.com.cn/upload/image_hosting/cgpfoeec.webp)

复杂度 $O(n)$，打表可以大约 3s 打出。

:::info[打表]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
double x,y;
double dis(double a,double b,double c,double d){return (a-c)*(a-c)+(b-d)*(b-d);}
void sov(){
	double ans=99,px=0;
	for(double i=0;i<1;i+=1e-7){
		double j=sqrt(1-i*i),w=abs(dis(0,0,x,y)-dis(0,0,i,j)-dis(i,j,x,y));
		if(w<ans)ans=w,px=i;
	}
	double py=sqrt(1-px*px);
//	printf("{%.7lf,%.7lf} %.7lf,\n",px,py,3.14159265*1.5-asin(py)+sqrt(dis(px,py,x,y)));
	printf("%.7lf,",(acos(-1)*0.5-acos(px)+sqrt(dis(px,py,x,y)))/2);
}
int main(){
	F(i,1,20)x=i*2,y=sqrt(3)-1,sov();
	return 0;
}
```
:::
:::info[code]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
double a[]={0,1.0091418,2.0045075,3.0029975,4.0022462,5.0017962,6.0014965,7.0012826,8.0011221,9.0009974,10.0008976,11.0008160,12.0007480,13.0006904,14.0006411,15.0005984,16.0005610,17.0005280,18.0004986,19.0004724,20.0004487};
double dis(double a,double b,double c,double d){return sqrt((a-c)*(a-c)+(b-d)*(b-d));}
ll n;
string s;
double f;
int main(){
	cin>>n>>s;s=" "+s;
	bool ok=0;
	F(i,1,n)if(s[i]!='T')ok=1;
	if(!ok){
		printf("%.6lf",1.0*n*2+1);
		return 0;
	}
	double l=0,r=n;
	ll c=0;
//	F(i,1,n)printf("%.7lf ",dis(0.5,sqrt(3)/2,i-1,1));cout<<"\n";
	if(s[1]=='C')f+=acos(-1)/2,l+=0.5;
	else if(s[1]=='S')f+=1;
	else F(i,1,n)if(s[i]=='S'){
			f+=i+dis(0.5,sqrt(3)/2,i-1,1);
			l=i-1;
			break;
		}else if(s[i]=='C'){
			f+=a[i-1]+i+0.5;
			l=i-0.5;
			break;
		}
	if(s[n]=='C')f+=acos(-1)/2,r-=0.5;
	else if(s[n]=='S')f+=1;
	else for(ll i=n;i;i--)if(s[i]=='S'){
			f+=n-i+1+dis(0.5,sqrt(3)/2,n-i,1);
			r=i;
			break;
		}else if(s[i]=='C'){
			f+=a[n-i]+n-i+1.5;
			r=i-0.5;
			break;
		}
	printf("%.7lf",f+(r-l)*2);
	return 0;
}
```
:::
