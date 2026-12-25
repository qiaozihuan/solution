## 题解：P4166 [SCOI2007] 最大土地面积
### 题意
给你 $n$ 个点，选择任意 $4$ 个点，求这 $4$ 个点围起来的面积最大值。
### 思路
首先很容易想到要四边形面积最大，可以先求出凸包，再在凸包里找最大的四边形。  
然后也很容易想到这四边形的四个点也肯定在凸包上，所以四边形的对角线也就是凸包的对角线，那我们就要找出这个对角线。  
怎么找？我们可以枚举凸包的对角线 $i$ 和 $j$，找出两个对踵点对 $a$ 和 $b$。这个很好写。  

但是还有一个很坑的问题，如果凸包是三角形怎么办？那这个四边形就是凹四边形，我们只需要枚举凸包内的点用叉积找出与凸包上点组成的最小的三角形面积，最后答案就是凸包减三角形的面积了。

因为 $a$ 和 $b$ 都是单调变化的，所以复杂度为 $O(n^2)$。
### Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=20005;

int n,m,top=0;
struct point{
	double x,y;
	int id;
}p[N],s[N];

int read(){
	int x=0,f=1;char c=getchar();
	while (c<'0'||c>'9') {if (c=='-') f=-1;c=getchar();}
	while (c>='0'&&c<='9') {x=x*10+c-'0';c=getchar();}
	return x*f;
}

double cross(point a,point b,point c){
	return (b.x-a.x)*(c.y-a.y)-(b.y-a.y)*(c.x-a.x);
}

bool cmp(point a,point b){
	return (a.x!=b.x)?a.x<b.x:a.y<b.y;
}

void Andrew(){
	sort(p+1,p+n+1,cmp);
	for (int i=1;i<=n;i++){
		while (top>1&&cross(s[top-1],s[top],p[i])<=0)
			top--;
		s[++top]=p[i];
	}
	int t=top;
	for (int i=n-1;i>=1;i--){
		while (top>t&&cross(s[top-1],s[top],p[i])<=0)
			top--;
		s[++top]=p[i];
	}
	m=top-1;
}

double rot_cal(){
	if (n<=3||m<=2)
		return 0;
	double res=0;
	if (m==3){
		res=fabs(cross(s[1],s[2],s[3]));
		double tmp=1e18;
		for (int i=1;i<=n;i++){
			if (p[i].id==s[1].id||p[i].id==s[2].id||p[i].id==s[3].id)
				continue;
			if (fabs(cross(s[1],s[2],p[i]))<tmp)
				tmp=fabs(cross(s[1],s[2],p[i]));
			if (fabs(cross(s[2],s[3],p[i]))<tmp)
				tmp=fabs(cross(s[2],s[3],p[i]));
			if (fabs(cross(s[1],s[3],p[i]))<tmp)
				tmp=fabs(cross(s[1],s[3],p[i]));
		}
		return (res-tmp)/2.0;
	}
	for (int i=1;i<=m;i++){
		int a=i,b=i%m+1;
		for (int j=i+1;j<=m;j++){
			while (a%m+1!=j&&cross(s[i],s[j],s[a%m+1])<cross(s[i],s[j],s[a]))
				a=a%m+1;
			while (b%m+1!=j&&cross(s[i],s[j],s[b%m+1])>cross(s[i],s[j],s[b]))
				b=b%m+1;
			res=max(res,-cross(s[i],s[j],s[a])+cross(s[i],s[j],s[b]));
		}
	}
	return res/2.0;
}

signed main(){
	n=read();
	for (int i=1;i<=n;i++){
		cin >>p[i].x>>p[i].y;
		p[i].id=i;
	}
	Andrew();
	double ans=rot_cal();
	printf("%.3lf\n",ans);
	return 0;
}
```
