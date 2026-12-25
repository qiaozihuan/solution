## 题解：P3187 [HNOI2007] 最小矩形覆盖
### 题意
给你 $n$ 个点，求能把这 $n$ 个点围起来的最小矩形面积，并输出四个点的坐标。
### 思路
首先很容易想到要求把所有点围起来，肯定要先算凸包。  
好，然后呢，这个矩形要能把凸包围住，就要找出凸包中上下左右四个点，使矩形四个边分别经过这些点。但是如果你手绘一下就会发现，要使这样面积最小，就得使得矩形一条边在凸包上，否则你总是能通过旋转使得矩形面积更小，具体证明可以看第一篇题解，我太菜了，不会证。  
然后你就可以枚举每一条边，然后用叉积找出离当前边最远的点，也就是高，然后用点积找出最左边和最右边的两个点。  
最后在求出面积和坐标就好了。
### Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=5e4+5;
const double eps=1e-8;

int n,top=0;
struct point{
	double x,y;
}p[N],s[N],ans[4];

int read(){
	int x=0,f=1;char c=getchar();
	while (c<'0'||c>'9') {if (c=='-') f=-1;c=getchar();}
	while (c>='0'&&c<='9') {x=x*10+c-'0';c=getchar();}
	return x*f;
}

point add(point a,point b){
	return {a.x+b.x,a.y+b.y};
}

point sub(point a,point b){
	return {a.x-b.x,a.y-b.y};
}

double cross(point a,point b,point c){
	return (b.x-a.x)*(c.y-a.y)-(b.y-a.y)*(c.x-a.x);
}

double dot(point a,point b){
	return a.x*b.x+a.y*b.y;
}

bool cmp(point a,point b){
	return (a.x!=b.x)?a.x<b.x:a.y<b.y;
}

int judge(double x){
	if (fabs(x)<eps)
		return 0;
	return x<0?-1:1;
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
	n=top-1;
}

double rot_cal(){
	if (n==1){
		ans[0]=ans[1]=ans[2]=ans[3]=s[1];
		return 0;
	}
	if (n==2){
		double w=dot(sub(s[1],s[2]),sub(s[1],s[2]));
		ans[0]=ans[1]=s[1];
		ans[2]=ans[3]=s[2];
		return 0;
	}
	s[n+1]=s[1];
	double res=1e18;
	int up=2,ri=2,le=0;
	for (int i=1;i<=n;i++){
		point d=sub(s[i+1],s[i]);
		double len=sqrt(dot(d,d));
		while (judge(cross(s[i],s[i+1],s[up%n+1])-cross(s[i],s[i+1],s[up]))>=0)
			up=up%n+1;
		while (1){
			point ri0=sub(s[ri],s[i]);
			point ri1=sub(s[ri%n+1],s[i]);
			if (judge(dot(d,ri1)-dot(d,ri0))>0)
				ri=ri%n+1;
			else
				break;
		}
		if (i==1)
			le=ri;
		while (1){
			point le0=sub(s[le],s[i]);
			point le1=sub(s[le%n+1],s[i]);
			if (judge(dot(d,le1)-dot(d,le0))<=0)
				le=le%n+1;
			else
				break;
		}
		point dl=sub(s[le],s[i]);
		point dr=sub(s[ri],s[i]);
		double left_dot=dot(d,dl)/len;
		double right_dot=dot(d,dr)/len;
		double height=cross(s[i],s[i+1],s[up])/len;
		double width=right_dot-left_dot;
		width=(judge(width)<0)?0:width;
		height=(judge(height)<0)?0:height;
		double S=width*height;
		if (judge(S-res)<0){
			res=S;
			point du={d.x/len,d.y/len};
			point dn={-du.y,du.x};
			ans[0]={s[i].x+du.x*left_dot,s[i].y+du.y*left_dot};
			ans[1]={s[i].x+du.x*right_dot,s[i].y+du.y*right_dot};
			ans[2]={ans[1].x+dn.x*height,ans[1].y+dn.y*height};
			ans[3]={ans[0].x+dn.x*height,ans[0].y+dn.y*height};
		}
	}
	return res;
}

int main(){
	n=read();
	for (int i=1;i<=n;i++)
		cin >>p[i].x>>p[i].y;
	Andrew();
	double S=rot_cal();
	printf("%.5lf\n",(fabs(S)<1e-5)?0:S);
	for (int i=0;i<4;i++){
		printf("%.5lf ",(fabs(ans[i].x)<1e-5)?0:ans[i].x);
		printf("%.5lf\n",(fabs(ans[i].y)<1e-5)?0:ans[i].y);
	}	
	return 0;
}
```
