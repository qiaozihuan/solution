提供一种暴力做法。

注意到答案即为圆内及圆上的整点数量与圆内整点数量的差值。

利用 **[P1676](https://www.luogu.com.cn/article/ur6uoz9i)** 的做法分别求出这两个值。

具体地说，考虑第一象限对答案的贡献，利用 Stern-Brocot 树构造一些向量拟合曲线，并利用 Pick 定理求出每个向量的贡献。

然后就做完了。

时间复杂度：~~O(能过)~~，据说打表出来点数是 $\mathcal{O}(n^{\frac{2}{3}})$ 的。

~~于是我们用黑题的算法薄纱了一道紫题。~~

Code。

```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
#define lint __int128

using namespace std;

int n;

lint ans1,ans2;

struct vec{
	int x,y;
};

inline int read(){
	int ret=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9')ret=ret*10+(ch&15),ch=getchar();
	return ret*f;
}

inline void write(lint x){
	if(x>=10)write(x/10);
	putchar(x%10+'0');
}

bool _chk(int x,int y){
	return (lint)(n-x)*(n-x)+(lint)(n-y)*(n-y)<=(lint)n*n;
}

bool _Chk(int x,int y){
	return (lint)(n-x)*(n-x)+(lint)(n-y)*(n-y)<(lint)n*n;
}

int _calc(int x,int p,int q){
	return x*q+(p-1)*(q+1)/2;
}

void _solve(){
	int m=floor((1.0-sqrtl(2)/2)*n);
	int X=ceil((double)n-sqrtl(2.0*((lint)n*m)-(lint)m*m))-1,Y=m+1;
	stack<vec>s;
	while(!s.empty())s.pop();
	s.push((vec){1,0}),s.push((vec){1,1});
	while(1){
		if((lint)Y*Y*Y<=(lint)n)break;
		vec l=s.top();
		s.pop();
		while(_chk(X+l.x,Y-l.y)){
			ans1+=(lint)_calc(X,l.x,l.y);
			X+=l.x,Y-=l.y;
		}
		if((lint)Y*Y*Y<=(lint)n)break;
		vec r=s.top();
		while(!_chk(X+r.x,Y-r.y)){
			l=r;
			s.pop();
			r=s.top();
		}
		while(1){
			vec mid=(vec){l.x+r.x,l.y+r.y};
			if(_chk(X+mid.x,Y-mid.y)){
				r=mid;
				s.push(r);
			}else{
				int _x=X+mid.x;
				if((lint)r.y*r.y*((lint)n*_x*2-(lint)_x*_x)>=(lint)r.x*r.x*(n-_x)*(n-_x))break;
				else l=mid;
			}
		}
	}
	for(int i=1;i<Y;i++)ans1+=(lint)ceil((double)n-sqrtl(2.0*((lint)n*i)-(lint)i*i))-1;
	ans1=ans1*2-(lint)m*m;
	ans1=(lint)n*n-ans1+2;
	ans1=ans1*4-(lint)n*4-3;
}

void _Solve(){
	int m=floor((1.0-sqrtl(2)/2)*n);
	int X=ceil((double)n-sqrtl(2.0*((lint)n*m)-(lint)m*m))-1,Y=m+1;
	stack<vec>s;
	while(!s.empty())s.pop();
	s.push((vec){1,0}),s.push((vec){1,1});
	while(1){
		if((lint)Y*Y*Y<=(lint)n)break;
		vec l=s.top();
		s.pop();
		while(_Chk(X+l.x,Y-l.y)){
			ans2+=(lint)_calc(X,l.x,l.y);
			X+=l.x,Y-=l.y;
		}
		if((lint)Y*Y*Y<=(lint)n)break;
		vec r=s.top();
		while(!_Chk(X+r.x,Y-r.y)){
			l=r;
			s.pop();
			r=s.top();
		}
		while(1){
			vec mid=(vec){l.x+r.x,l.y+r.y};
			if(_chk(X+mid.x,Y-mid.y)){
				r=mid;
				s.push(r);
			}else{
				int _x=X+mid.x;
				if((lint)r.y*r.y*((lint)n*_x*2-(lint)_x*_x)>=(lint)r.x*r.x*(n-_x)*(n-_x))break;
				else l=mid;
			}
		}
	}
	for(int i=1;i<Y;i++)ans2+=(lint)ceil((double)n-sqrtl(2.0*((lint)n*i)-(lint)i*i))-1;
	ans2=ans2*2-(lint)m*m;
	ans2=(lint)n*n-ans2+2;
	ans2=ans2*4-(lint)n*4-3;
	ans2-=4;
}

signed main(){
	n=read();
	_solve();
	_Solve();
	write(ans1-ans2);
	printf("\n");
	return 0;
}
```
