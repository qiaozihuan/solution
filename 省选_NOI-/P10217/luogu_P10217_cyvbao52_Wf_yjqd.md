花了三个半小时，细节错爆零了。祭之。

------------

可以理解为初始在 $(0,0)$，求最小 $m$ 使得 $|x-\sum\limits_{i=0}^{m-1}x_{i\mod n}|+|y-\sum\limits_{i=0}^{m-1}y_{i\mod n}|\le k\times m$，即飘 $m$ 天后与 $(x,y)$ 的曼哈顿距离最多为 $
k\times m$。

我们设 $m=n\times z+i(0\le i<n)$，并求出 $x_i$ 的前缀和 $X_i=\sum\limits_{j=0}^{i-1}x_j$，$y_i$ 的前缀和 $Y_i=\sum\limits_{j=0}^{i-1}y_j$，上式变为 $|x-X_n\times z-X_i|+|y-Y_n\times z-Y_i|\le k\times(n\times z+i)$。

我们分讨 $4$ 种情况去掉绝对值（即枚举绝对值内数的正负），然后解出不等式的解，$k$ 即为下界的最小值，求出相应的 $m$ 更新答案即可。

以下以均非负的情况示例。

$X_n\times z\le x-X_i$，$Y_n\times z\le y-Y_i$，讨论 $X_n,Y_n$ 与 $0$ 的关系，维护 $z$ 的上下界。

上式变为 $x+y-X_i-Y_i-k\times i\le z\times(k\times n+X_n+Y_n)$，同理讨论 $k\times n+X_n+Y_n$ 与 $0$ 的关系。

------------

考场错误在代码中指出。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll maxn=1e5+26,inff=2e13+26,inf=3e18+26;
namespace Sherry_IO{
	inline ll read(){
		char c=getchar();
		ll x=0,f=1;
		while(c<'0'||c>'9'){
			if(c=='-')
				f=-1;
			c=getchar();
		}
		while(c>='0'&&c<='9'){
			x=x*10+c-'0';
			c=getchar();
		}
		return x*f;
	}
	inline void write(ll x){
		if(x>9)
			write(x/10);
		putchar(x%10+'0');
		return ;
	}
}
using namespace Sherry_IO;
ll T,n,k,x,y,xx[maxn],yy[maxn],ans,l,r;
inline ll uc(ll x,ll y){
	if((x<0)^(y<0))
		return x/y;
	if(x<0)
		return uc(-x,-y);
	if(!x)//考场没判
		return 0;
	return (x-1)/y+1;
}
inline ll dc(ll x,ll y){
	if((x<0)^(y<0))
		return -uc(-x,y);
	if(x<0)
		return dc(-x,-y);
	return x/y;
}
int main(){
	// freopen("gen.txt","r",stdin);
	// freopen("A.txt","w",stdout);
	T=read();
	while(T--){
		n=read();
		k=read();
		x=read();
		y=read();
		for(int i=1;i<=n;i++){
			xx[i]=xx[i-1]+read();
			yy[i]=yy[i-1]+read();
		}
		ans=inf;
		for(int i=0;i<n;i++){
			//<0 <0 xx[i]+yy[i]-x-y-i*k<=z*(n*k-xx[n]-yy[n])
			l=0;
			r=inff;
			if(!xx[n])
				l=(x<=xx[i]?0:inff);
			else if(xx[n]>0)
				l=max(l,uc(x-xx[i],xx[n]));
			else
				r=min(r,dc(x-xx[i],xx[n]));
			if(!yy[n])
				l=max(l,y<=yy[i]?0:inff);
			else if(yy[n]>0)
				l=max(l,uc(y-yy[i],yy[n]));
			else
				r=min(r,dc(y-yy[i],yy[n]));
			if(n*k-xx[n]-yy[n]>0)
				ans=min(ans,(max(uc(xx[i]+yy[i]-x-y-i*k,n*k-xx[n]-yy[n]),l)<=r?max(uc(xx[i]+yy[i]-x-y-i*k,n*k-xx[n]-yy[n]),l):inff)*n+i);
			else if(n*k-xx[n]-yy[n]<0)
				ans=min(ans,(min(dc(xx[i]+yy[i]-x-y-i*k,n*k-xx[n]-yy[n]),r)>=l?l:inff)*n+i);
			else if(xx[i]+yy[i]-x-y-i*k<=0)
				ans=min(ans,(l<=r?l:inff)*n+i);
			//<0 >=0 xx[i]-yy[i]-x+y-i*k<=z*(n*k-xx[n]+yy[n])
			l=0;
			r=inff;
			if(!xx[n])
				l=(x<=xx[i]?0:inff);
			else if(xx[n]>0)
				l=max(l,uc(x-xx[i],xx[n]));
			else
				r=min(r,dc(x-xx[i],xx[n]));
			if(!yy[n])
				l=max(l,yy[i]<y?0:inff);
			else if(yy[n]<0)
				l=max(l,dc(y-yy[i],yy[n])+1);
			else
				r=min(r,uc(y-yy[i],yy[n])-1);
			if(n*k-xx[n]+yy[n]>0)
				ans=min(ans,(max(uc(xx[i]-yy[i]-x+y-i*k,n*k-xx[n]+yy[n]),l)<=r?max(uc(xx[i]-yy[i]-x+y-i*k,n*k-xx[n]+yy[n]),l):inff)*n+i);
			else if(n*k-xx[n]+yy[n]<0)
				ans=min(ans,(min(dc(xx[i]-yy[i]-x+y-i*k,n*k-xx[n]+yy[n]),r)>=l?l:inff)*n+i);
			else if(xx[i]-yy[i]-x+y-i*k<=0)
				ans=min(ans,(l<=r?l:inff)*n+i);//考场为 ans=min(ans,l*n+i)，以下相应位置犯了相同错误。
			//>=0 <0 x-y-xx[i]+yy[i]-i*k<=z*(n*k+xx[n]-yy[n])
			l=0;
			r=inff;
			if(!xx[n])
				l=(xx[i]<x?0:inff);
			else if(xx[n]<0)
				l=max(l,dc(x-xx[i],xx[n])+1);
			else
				r=min(r,uc(x-xx[i],xx[n])-1);
			if(!yy[n])
				l=max(l,y<=yy[i]?0:inff);
			else if(yy[n]>0)
				l=max(l,uc(y-yy[i],yy[n]));
			else
				r=min(r,dc(y-yy[i],yy[n]));
			if(n*k+xx[n]-yy[n]>0)
				ans=min(ans,(max(uc(x-y-xx[i]+yy[i]-i*k,n*k+xx[n]-yy[n]),l)<=r?max(uc(x-y-xx[i]+yy[i]-i*k,n*k+xx[n]-yy[n]),l):inff)*n+i);
			else if(n*k+xx[n]-yy[n]<0)
				ans=min(ans,(min(dc(x-y-xx[i]+yy[i]-i*k,n*k+xx[n]-yy[n]),r)>=l?l:inff)*n+i);
			else if(x-y-xx[i]+yy[i]-i*k<=0)
				ans=min(ans,(l<=r?l:inff)*n+i);
			//>=0 >=0 x+y-xx[i]-yy[i]-i*k<=z*(n*k+xx[n]+yy[n])
			l=0;
			r=inff;
			if(!xx[n])
				l=(xx[i]<x?0:inff);
			else if(xx[n]<0)
				l=max(l,dc(x-xx[i],xx[n])+1);
			else
				r=min(r,uc(x-xx[i],xx[n])-1);
			if(!yy[n])
				l=max(l,yy[i]<y?0:inff);
			else if(yy[n]<0)
				l=max(l,dc(y-yy[i],yy[n])+1);
			else
				r=min(r,uc(y-yy[i],yy[n])-1);
			if(n*k+xx[n]+yy[n]>0)
				ans=min(ans,(max(uc(x+y-xx[i]-yy[i]-i*k,n*k+xx[n]+yy[n]),l)<=r?max(uc(x+y-xx[i]-yy[i]-i*k,n*k+xx[n]+yy[n]),l):inff)*n+i);
			else if(n*k+xx[n]+yy[n]<0)
				ans=min(ans,(min(dc(x+y-xx[i]-yy[i]-i*k,n*k+xx[n]+yy[n]),r)>=l?l:inff)*n+i);
			else if(x+y-xx[i]-yy[i]-i*k<=0)
				ans=min(ans,(l<=r?l:inff)*n+i);
		}
		if(ans>=n*inff)
			puts("-1");
		else{
			write(ans);
			putchar('\n');
		}
	}
	return 0;
}
/*
4
1 2 2 2
1 1
1 2 -2 -2
1 1
1 2 0 0
1 1
2 100000000 100000000 100000000
-99999999 0
-100000000 0

11:53 ��������

������������л������ 
*/
```
