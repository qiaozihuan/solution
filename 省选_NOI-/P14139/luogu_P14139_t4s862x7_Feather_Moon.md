[题目传送门](https://www.luogu.com.cn/problem/P14139)

MO 题。这里讲种我场上几何证明做法，感觉这种做法还挺妙的。

注：本题解中的所有图均由几何画板绘制。
## 思路

首先如果我们把 $\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor $ 和 $\sum_{x=1}^{n} \left\lfloor \sqrt{nx} \right\rfloor$ 拆开来算无论看哪项都是很不可做的。这启示我们寻找两者之间的关系。

然后我们可以注意到一个事情：函数 $y=\frac{x^2}{n}$ 和 $y=\sqrt{nx}$ 是反函数。然后这题就做完了。不懂的可以看下面的举例。

比如我们拿 $n=12$ 举例：

我们画出函数 $y=\dfrac{x^2}{n}$，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/dg6ub7mm.png)

容易理解 $\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor$ 就是蓝色多边形所包含的整点数量。（包含多边形边界，不含 $x$ 轴上的整点。）

同理，如下图，我们画出函数 $y=\sqrt{nx}$ 的图像，图像下的棕色多边形包含的整点数量即为 $\sum_{x=1}^{n} \left\lfloor \sqrt{nx} \right\rfloor$。（包含多边形边界，不含 $x$ 轴上的整点。）

![](https://cdn.luogu.com.cn/upload/image_hosting/mzcae64y.png)

我们交换一下第二幅图的 $x$ 轴和 $y$ 轴，函数变成 $x=\sqrt{ny}$，如下图。所要求的 $\sum_{x=1}^{n} \left\lfloor \sqrt{nx} \right\rfloor$ 就是函数左边的棕色多边形包含的整点数量。（包含多边形边界，不含 $y$ 轴上的整点。）

![](https://cdn.luogu.com.cn/upload/image_hosting/nqapusc2.png)

然后我们发现一件事：
$$
x=\sqrt{ny} \Leftrightarrow y=\dfrac{x^2}{n} (x>0,y>0)
$$

也就是第一幅图和第三幅图的函数在第一象限其实是等价的。

我们将第一幅图和第三幅图“拼”在一起：
![](https://cdn.luogu.com.cn/upload/image_hosting/vdy9uu7t.png)

所有不在函数上、非 $x,y$ 轴上的整点恰好被覆盖了一次，而在函数上的点被覆盖了两次。

故原式可化为 $n^2+ \sum_{x=1}^{n}\left[n \mid x^2\right]$。

然后跑一遍 pollard-rho 就过了。

::::success[code]
```cpp
#include<bits/stdc++.h>
#define int __int128
using namespace std;
const int plen=12,tt=1e9+7;
const int p[]={2,3,5,7,11,13,17,19,23,29,31,37};
int read(){
	int ret=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-f;ch=getchar();}
	while(ch>='0'&&ch<='9')ret=ret*10+ch-'0',ch=getchar();
	return ret*f;
}
void write(int x){
	if(x<0)putchar('-'),x=-x;
	if(x>9)write(x/10);
	putchar(x%10+'0');
}
int gcd(int a,int b){return (b==0)?a:gcd(b,a%b);}
int QSM(int x,int y,int TT){int w=x,s=1;while(y){if(y%2==1)s=s%TT*w%TT;w=w%TT*w%TT;y/=2;}return s;}
int brand(){int now=rand();for(int i=0;i<4;i++)now=(now<<15|rand());return now;}
int seed;
int f(int x,int TT){return ((x%TT)*(x%TT)%TT+seed)%TT;}
int floyd(int n){
	seed=brand()%n;
	int p1,p2;p1=p2=brand()%n;p1=f(p1,n);
	while(p1!=p2){
		int ret=gcd(p1-p2+n,n);
		if(ret!=1)return ret;
		p1=f(f(p1,n),n);p2=f(p2,n);
	}
	return 1;
}
bool Miller_Rabin(int x){
	if(x==1)return 0;
	for(int i=0;i<plen;i++){
		if(x==p[i])return 1;
		int flg=0,now=x-1;
		while((now&1)==0)now>>=1;
		int ret=QSM(p[i],now,x);
		if(ret==1)continue;
		while(now<x-1){
			if(ret==x-1){flg=1;break;}
			now<<=1;ret=(__int128)ret%x*ret%x;
		}
		if(flg)continue;
		return 0;
	}
	return 1;
}
map<int,int> cnt;
void Pollard_rho(int n){
	if(n==1)return;
	if(Miller_Rabin(n)){cnt[n]++;return;}
	int p=1;while(p==1)p=floyd(n);
	Pollard_rho(p);Pollard_rho(n/p);
}
int n;
signed main(){
	srand(time(0));
	int T=read();
	while(T--){
		n=read();cnt.clear();
		Pollard_rho(n);int ans=1; 
		for(map<int,int>::iterator it=cnt.begin();it!=cnt.end();it++){
//			write(it->first);putchar(' ');write(it->second);cout<<endl;
			int t=it->second;ans=ans*QSM(it->first,(t)/2,n+1);
		}
		ans=(ans+(n%tt)*(n%tt)%tt)%tt;
		write(ans),putchar('\n');
	}
	return 0;
}
```

::::
