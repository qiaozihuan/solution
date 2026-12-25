首先把能量不守恒的判掉。

接着按温度从大到小将 $a,b$ 两组水排序。

现在我们假设有一杯我们能构造出来温度最高的水 $c_i$，质量和 $b_i$ 相等。  
如果 $c_i$ 的温度小于 $b_i$，则无解；  
如果对于 $1\le i\le n$ 都有解，则原问题有解。

证明比较显然，考虑以下不等式组：

$$
\begin{cases}
\sum^{n}_{i=1}{c_i}=\sum^{n}_{i=1}{b_i}\\
c_i\ge b_i & i\in[1,n]
\end{cases}
$$

易知

$$
\begin{cases}
c_i= b_i & i\in[1,n]
\end{cases}
$$

是一组解且只有这一组解。

注意到温度是分数不好存，于是我们存储总能量。

我们造一个结构体，存一杯水的质量 $V$ 和总能量 $W=V\times T$。

```cpp
struct wtr{
	int v,t;
	wtr(ci a=0,ci b=0){v=a,t=b;}
	const wtr operator+(const wtr w){return wtr(v+w.v,t+w.t);};
	bool operator<(const wtr x)const{return t*x.v>x.t*v;}
}a[N],b[N],bot;
//wtr->water
//bot->bottle
```

我们用一个瓶子存 $a$ 里面的水，一直往瓶子里倒水，质量直接相加，能量也直接相加，直到瓶子里的水和 $b_i$ 里的水质量相同。  
此时如果瓶子里的水的能量低于 $b_i$，则原问题无解；  
否则瓶子里的水的质量和能量分别减去 $b_i$ 的质量和能量，重复执行直到结束，因为我们开始就判了能量守恒，所以最后不会剩下能量。

时间复杂度 $O(\sum{n\log n})$，瓶颈在排序。  
空间复杂度 $O(\max{n})$。

代码（附两组 hack）：

```cpp
/*
Tips:
1. 代码里的 a/b[i].t 实际上是 v*t。
2. 极限情况下变量计算时的最大大小可能达到 1e23 的量级，
   会爆 long long，所以保险起见开 __int128。
3. 减完质量一定要减能量！
*/
#include<stdio.h>
#include<math.h>
#include<stdlib.h>
#include<time.h>
#include<unordered_map>
#include<set>
#include<bitset>
#include<string.h>
#include<queue>
#include<algorithm>
#include<random>
#define getchar getchar_unlocked
#define ci const int
#define iv inline void
#define ic inline ci
#define ull unsigned long long
#define ll long long
#define int __int128
#define mod 998244353ll
ic re();iv pr(ci x);iv prs(ci x);iv prn(ci x);
iv swp(int&a,int&b){a^=b^=a^=b;}
ic Abs(ci a){return a>0?a:-a;}
ic Max(ci A,ci B){return A>B?A:B;}
iv gma(int&A,ci B){A=Max(A,B);}
ic Min(ci A,ci B){return A<B?A:B;}
iv gmi(int&A,ci B){A=Min(A,B);}
#define N 100003
struct wtr{
	int v,t;
	wtr(ci a=0,ci b=0){v=a,t=b;}
	const wtr operator+(const wtr w){return wtr(v+w.v,t+w.t);};
	bool operator<(const wtr x)const{return t*x.v>x.t*v;}
}a[N],b[N],bot;
int n;
iv work(){
	n=re();
	int l1=0;
	for(int i=1,l,x,y;i<=n;++i){
		l=re(),x=re(),y=re();
		l1+=l*(x-y);
		a[i]=wtr(l,l*x),b[i]=wtr(l,l*y);
	}if(l1){puts("NIE");return;}//能量守恒
	std::sort(a+1,a+n+1);
	std::sort(b+1,b+n+1);
	bot=a[1];
	for(int i=1,j=2;i<=n;++i){
		if(bot.v<b[i].v){
			while(j<=n&&bot.v+a[j].v<=b[i].v)
				bot=bot+a[j],++j;
			if(j<=n&&bot.v<b[i].v){
				ci dltv=b[i].v-bot.v,tt=a[j].t;
				a[j].t=a[j].t/a[j].v*(a[j].v-dltv),//注意 a[j].t 一定是 a[j].v 的倍数
				a[j].v-=dltv;
				bot=bot+wtr(dltv,tt-a[j].t);
			}
		}
		if(bot.t*b[i].v>=b[i].t*bot.v){
			bot.v-=b[i].v;bot.t-=b[i].t;
			//Q：这里为什么可以直接减？
			//A：可以假装现在已经和后面的冷水混好了，但实际上还没混，反正效果是一样的。
		}else{puts("NIE");return;}
	}puts("TAK");
}
/*
hack_in:
2
3
1 10000 9800
100 100 101
100 9998 9999
8
1 9999 9998
2 9998 9997
3 9997 9996
4 9996 9995
5 9995 9994
10 100 199
10 100 1
15 1 2
hack_out:
NIE
NIE
*/
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	for(int T=re();T--;)work();
}
void pri(ci x){if(x>9)pri(x/10);putchar(x%10^48);}
iv pr(ci x){if(x<0)putchar('-'),pri(-x);else pri(x);}
iv prs(ci x){pr(x);putchar(32);}
iv prn(ci x){pr(x);putchar(10);}
ic re(){
	int x=0;char c=getchar(),f=0;
	while(c<48||c>57)f|=(c=='-'),c=getchar();
	while(c>47&&c<58)x=x*10+(c^48),c=getchar();
	return f?-x:x;
}
```
