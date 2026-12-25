这道题还是很板的，~~但是让蒟蒻体验到了当神犇的感觉。~~

这道题做过类似题目的都知道，从原点出发，到达任一整点且不经过其它点当且仅当该点横坐标纵坐标互质，下面给出反证法证明。

假设不成立，设这个点为 $(ax,ay)$，$a$ 为两个坐标的最大公因数，$a\not=0$。

则存在 $(x,y)$，因为 $a\not=1$，因此 $(x,y),(ax,ay)$ 不是一个点。

原点的直线到 $(x,y)$ 延长为 $2$ 倍为到 $(2x,2y)$，$3$ 倍为 $(3x,3y)\dots$ 延长 $a$ 倍为 $(ax,ay)$，这之前经过了 $(x,y)$，不成立，因此要求互质。

那么同理，我们同样可以得到有多少经过某个点的直线能经过的点。

显然每个点只会经过一次，可以想象一条直线旋转，表示所有直线，能想象出只会经过一个点。

我们设经过的第一个点为 $(x,y)$，$\gcd(x,y)=1$。

那么经过的第 $k$ 个点为 $(kx,ky)$，显然有 $kx,ky\le n$。

移项得到 $k\le \frac n x,k\le \frac n y$。

由于 $k$　为整数，因此向下取整，$k\le \lfloor\frac n x\rfloor,k\le \lfloor\frac n y\rfloor$。

合并得到 $k\le \min(\lfloor\frac n x\rfloor,\lfloor\frac n y\rfloor)$。

答案为 $\sum\limits_{x=1}^{n}\sum\limits_{y=1}^{x}[\gcd(x,y)=1]\min(\lfloor\frac n x\rfloor,\lfloor\frac n y\rfloor)^2$。

扫兴的是 $\min$ 非常难以消掉，我们不妨设 $y\le x$，显然对于 $x<y$ 和 $y<x$ 答案相同，$x=y$ 也能轻松处理。

则 $k\le \min(\lfloor\frac n x\rfloor,\lfloor\frac n y\rfloor)\to k\le \lfloor\frac n x\rfloor$。

答案变为 $\sum\limits_{x=1}^{n}\sum\limits_{y=1}^{x}[\gcd(x,y)=1]\lfloor\frac n x\rfloor^2$。

显然 $y$ 与 $\lfloor\frac n x\rfloor^2$ 与无关，可以变为 $\sum\limits_{x=1}^{n}(\sum\limits_{y=1}^{x}[\gcd(x,y)=1])\lfloor\frac n x\rfloor^2$。

对于 $(\sum\limits_{y=1}^{x}[\gcd(x,y)=1])$，我们发现这和欧拉函数定义相同，可以写成 $\varphi(x)$。

那么就变成了 $\sum\limits_{x=1}^{n}\varphi(x)\lfloor\frac n x\rfloor^2$。

这时你能拿到 $50$ 分的好成绩。

我们发现如果只有 $\lfloor\frac n x\rfloor^2$，可以整数分块处理。

但是还有 $\varphi(x)$，每一块由于编号是连续的，可以用杜教筛算出每一块的这部分和，另一部分由于块内相同，因此由乘法分配律可以直接乘。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int __int128
map<int,int> b;
const int N=10000000;
bool vis[N+9];
int q[N+9];
int inn;
int bb[N+9];
int phi(int t){//杜教筛
	if(t<=N){
		return bb[t];
	}
	if(t==1){
		return 1;
	}
	if(b[t]){
		return b[t];
	}
	int ans;
	ans=(t*t+t)/2;
	int r;
	r=1;
	for(int l=2;l<=t;l=r+1){
		r=t/(t/l);
		ans-=(r-l+1)*phi(t/l);
	}
	b[t]=ans;
	return ans;
}
void inite(){//杜教筛初始化
	vis[1]=1;
	bb[1]=1;
	for(int i=2;i<=N;i++){
		if(!vis[i]){
			q[++inn]=i;
			bb[i]=i-1;
		}
		for(int j=1;j<=inn&&q[j]*i<=N;j++){
			vis[q[j]*i]=1;
			bb[q[j]*i]=bb[i]*(q[j]-1);
			if(i%q[j]==0){
				bb[q[j]*i]=bb[i]*q[j];
				break;
			}
		}
	}
	for(int i=2;i<=N;i++){
		bb[i]+=bb[i-1];
	}
}
const int mod=1e9+7;
signed main(){
	inite();
	long long n;
	cin>>n;
	int ans;
	ans=0;
	for(int l=1,r=1;l<=n;l=r+1){
		r=n/(n/l);//整数分块
		ans+=(phi(r)%mod-phi(l-1)%mod+(int)(1e9)*mod)%mod*(n/l)%mod*(n/l)%mod;
		ans%=(int)(1e9+7);
	}
	cout<<(long long)((ans*2-n*n%mod+mod*(int)(1000))%(int)(1e9+7));//x<=y 的情况分成 x<y,x=y，翻倍后由于 x<y 与 y<x 答案同，因此为 x!=y,2(x=y)，减去 x=y，这是容易处理的，如代码所示，得到答案。
	return 0;
}
```
代码丑陋勿喷。
