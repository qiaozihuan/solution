# 旋转卡壳
对于凸包 $Ns_{1,2,3,\dots,n}$ 要求其最小矩形覆盖，可以定下包裹凸包的一边（$AB$），三点（$l,r,u$）作为矩形的底边，左、右、上边界。旋转 $AB$ 至下一边，则合法包裹凸包的 $l,r,u$ 也一定随之旋转至下一（或几）点。可以用叉积计算 $u$ 到 $AB$ 的距离，用点积计算 $l,r$ 到 $AB$ 的横向（此处指平行于 $AB$ 方向）距离。距离 $AB$ 转一圈，$l,r,u$ 也最多转一圈。复杂度 $O(n)$。
```
for (int i = 3;i < n;i++)
{
    while (fabs((Ns[i]-Ns[up])*(Ns[i+1]-Ns[up]) <= fabs((Ns[i]-Ns[up%n+1])*(Ns[i+1]-Ns[up%n+1])))) up = up%n+1;
    while (((Ns[l]-Ns[i+1])&(Ns[i]-Ns[i+1])) <= ((Ns[l%n+1]-Ns[i+1])&(Ns[i]-Ns[i+1]))) l = l%n+1;
    if (i == 1) r = l;
    while (((Ns[r]-Ns[i])&(Ns[i+1]-Ns[i])) <= ((Ns[r%n+1]-Ns[i])&(Ns[i+1]-Ns[i]))) r = r%n+1;
}
```
# 求矩形
对于已知的 $AB,l,r,u$ 要能求出矩形的面积和顶点才能计算出最优解，可以定义直线类。
```cpp
struct Dote
{
	double x,y;
};
struct Line
{
	Dote p,v;
};
```
其中 $p$ 为直线上任意一点，$v$ 为单位向量，这样的好处是，我们可以通过对 $v = \overrightarrow{AB}$ 旋转 $\frac{\pi}{2}$ 做出垂直直线，再使 $p = l$ 或 $p = r$ 获得矩形左右边。同时矩形获得上边 $l_u = \{u,\overrightarrow{AB}\}$。

此时对四条直线求交点即可。
```
Line ul = {Ns[u],Ns[i+1]-Ns[i]};
Line ll = {Ns[l],ml(Ns[i+1]-Ns[i])};
Line rl = {Ns[r],ml(Ns[i+1]-Ns[i])};
Line dl = {Ns[i],Ns[i+1]-Ns[i]};
```
求交点公式：
```
Dote cut(Line a,Line b)
{
	Dote v = a.p-b.p;
	double t = (b.v*v)/(a.v*b.v);
	return a.p+a.v*t;
}
```
# 代码
```cpp
#include<bits/stdc++.h>
using namespace std; 
const double Pi = acos(-1);
struct Dote
{
	double x,y;
}Ds[(int)1e5+7],Ns[(int)1e5+7],Vet[4];
struct Line
{
	Dote p,v;
};
int n,hl[(int)1e5+7];
bool used[(int)1e5+7];
double res = 1e11;
Dote operator+(Dote a,Dote b){return {a.x+b.x,a.y+b.y};}
Dote operator-(Dote a,Dote b){return {a.x-b.x,a.y-b.y};}
double operator*(Dote a,Dote b){return a.x*b.y-a.y*b.x;}
Dote operator*(Dote a,double b){return {a.x*b,a.y*b};}
Dote operator/(Dote a,double b){return {a.x/b,a.y/b};}
double operator&(Dote a,Dote b){return a.x*b.x+a.y*b.y;}
double dis(Dote a,Dote b){return sqrt((a.x-b.x)*(a.x-b.x)+(a.y-b.y)*(a.y-b.y));}
Dote cut(Line a,Line b)
{
	Dote v = a.p-b.p;
	double t = (b.v*v)/(a.v*b.v);
	return a.p+a.v*t;
}
Dote rn(Dote a,double b){return{a.x*cos(b)+a.y*sin(b),-a.x*sin(b)+a.y*cos(b)};}
Dote ml(Dote a)
{
	Dote v = rn(a,Pi/2);
	return v;
}
bool cmp(Dote a,Dote b)
{
	if (a.x == b.x) return a.y < b.y;
	else return a.x < b.x; 
}
void hull()
{
	int tp = 0;                       
	sort(Ds+1,Ds+n+1,cmp);  
	hl[++tp] = 1;
	for (int i = 2;i <= n;i++) 
	{
		while (tp >= 2&&(Ds[hl[tp]] - Ds[hl[tp - 1]]) * (Ds[i] - Ds[hl[tp]]) <= 0) used[hl[tp--]] = 0;
	  	used[i] = 1;
	  	hl[++tp] = i;
	}
	int tmp = tp;  
	for (int i = n - 1;i > 0;i--)
    {
		if (!used[i]) 
		{
			while (tp > tmp&&(Ds[hl[tp]] - Ds[hl[tp - 1]]) * (Ds[i] - Ds[hl[tp]]) <= 0) used[hl[tp--]] = 0;
		    used[i] = 1;
		    hl[++tp] = i;
		}
    }
	for (int i = 1; i <= tp; ++i) Ns[i] = Ds[hl[i]];
	n = tp;
}
void turn()
{
	int up = 3,l = 2,r = 2;
	for (int i = 3;i < n;i++)
	{
		while (fabs((Ns[i]-Ns[up])*(Ns[i+1]-Ns[up]) <= fabs((Ns[i]-Ns[up%n+1])*(Ns[i+1]-Ns[up%n+1])))) up = up%n+1;
		while (((Ns[l]-Ns[i+1])&(Ns[i]-Ns[i+1])) <= ((Ns[l%n+1]-Ns[i+1])&(Ns[i]-Ns[i+1]))) l = l%n+1;
		if (i == 1) r = l;
        while (((Ns[r]-Ns[i])&(Ns[i+1]-Ns[i])) <= ((Ns[r%n+1]-Ns[i])&(Ns[i+1]-Ns[i]))) r = r%n+1;
		Line ul = {Ns[up],Ns[i+1]-Ns[i]};
		Line ll = {Ns[l],ml(Ns[i+1]-Ns[i])};
		Line rl = {Ns[r],ml(Ns[i+1]-Ns[i])};
		Line dl = {Ns[i],Ns[i+1]-Ns[i]};
        double tres = dis(cut(rl,ul),cut(ul,ll))*dis(cut(ul,ll),cut(dl,ll));
		if (res >= tres) res = tres,Vet[0] = cut(rl,ul),Vet[1] = cut(ul,ll),Vet[2] = cut(dl,ll),Vet[3] = cut(dl,rl);
        
	}
}
int main()
{
	cin >> n;
	for (int i = 1;i <= n;i++) cin >> Ds[i].x >> Ds[i].y;
	hull(),turn();
	printf("%.5lf\n",res);
	for (int i = 0;i < 4;i++) printf("%.5lf %.5lf\n",Vet[i].x,Vet[i].y);
	return 0;
}
```
