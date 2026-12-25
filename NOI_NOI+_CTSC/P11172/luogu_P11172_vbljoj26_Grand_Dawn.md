## mex2 题解

小清新构造题。欢迎踩部分分。

首先可以证明在该题数据范围内一定有解，证明请参考以下的构造方式获得构造性证明。

以下提供正解的构造方式，可能不唯一：

首先构造前面有 $x$ 个 $0$，后面有 $y$ 个从 $1\sim y$ 的正整数。

左右端点都在第一段对答案的贡献有 $\frac{x(x+1)}{2}$。而左右端点在不同的两端的贡献显然为 $x$ 的倍数。

则先调整第一段使得其剩下的贡献为 $x$ 的倍数。第一段中将连续的长度为 $z$ 的一段改为 $\max$ 值会使答案减去 $\frac{z(z+1)}{2}$。

每次都取最大的 $z$，对 $x\le 3000$ 都成立。

左右端点在不同的两端的贡献为 $x\frac{(y+1)(y+2)}{2}$。

若在 $z$ 之后加入一个相同的数，对答案有贡献 $x(z+1)$，其中 $z\in[1,y]$。

则唯一形如 $x\frac{y^2+3y+4}{2}$ 的数有问题，则调整 $x$ 即可。

大概 $x=\frac{1}{3}n,y=\frac{2}{3}n$ 时有最大值 $\frac{2}{27}n^3$，刚好满足条件。

存在一些更强的做法可以做到 $\frac{1}{12}n^3$，请参考其它题解。

```cpp
#include<bits/stdc++.h>
#define N 3009
using namespace std;
void write(int x){
	if(x>9)write(x/10);
	putchar(x%10+'0'); 
}
int pre[N],a[N],n,c;
void init(){
	for(int i=1;i<N;i++)
		for(int j=1;j*(j-1)/2<=i;j++)pre[i]=j;
}
bool trial(int c,int dif=0){
	fill(a,a+N,0);n=1;
	if(c==0)return a[1]=1;
	for(;c>0&&n<=1000+dif;n++)c-=n;n--;
	int now=1,t=(c<=0?-c:c/n*n+n-c);
	while(t){
		for(int i=now;i<now+pre[t]-1;i++)a[i]=3000;
		now+=pre[t];
		t-=pre[t]*(pre[t]-1)/2;
	}
	if(c>0){
		c=c/n+2;int p=0;n--;
		for(p=1;c>=p;p++)c-=p;p--;
		if(c==1)return 0;//need troubleshooting
		for(int i=1;i<=p;i++){
			a[++n]=i-1;
			if(i==c)a[++n]=i-1;
		}			
	}
	return 1;
}
void print(){
	write(n);putchar('\n');
	for(int i=1;i<=n;i++)write(a[i]),putchar(' '); 
	putchar('\n');
} 
void solve(){
	int c;cin>>c;
	if(trial(c))return print();
	for(int dif=0;;dif++){
		if(trial(c,dif))return print();
		if(trial(c,-dif))return print();
	}
	assert(0);
}
int main(){
	//freopen("4.in","r",stdin);
	//freopen("a.out","w",stdout);
	init();
	int t;cin>>t;
  while(t--)solve();
	return 0;
}
```
