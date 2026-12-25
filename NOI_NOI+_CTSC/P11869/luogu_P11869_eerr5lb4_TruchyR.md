BSGS 板子，写题五分钟卡常两小时系列。

除了 $a=b$ 且 $c=d$ 的情况外可以证明周期是偶数。但是我特判完 WA 了，可能是因为题目说的是时钟周期，百度百科说它以时间动作重复的最小周期来度量。

假设先进行 $x\leftarrow (ax+c)\bmod n$。

周期是偶数就可以给每两次操作绑起来，相当于进行最少次 $x\leftarrow (abx+bc+d)\bmod n$ 使得任意 $x$ 都变回 $x$。

先进行 $x\leftarrow (bx+d)\bmod n$ 同理。要同时满足就两个分别求个周期再取个 $\operatorname{lcm}$ 即可。

原问题相当于问进行最少次 $x\leftarrow (Ax+B)\bmod n$ 使得任意 $x$ 都变回 $x$。

这个先乘再加实际上可以看作对初始为 $(1,0)$ 的二元组进行操作。每次把 $(x,y)$ 变成 $(Ax\bmod n,(Ay+B)\bmod n)$。最后如果这个二元组是 $(x,y)$ 就代表 $z$ 操作完会变成 $(zx+y)\bmod n$。

如果 $y\ne 0$ 显然 $z=0$ 不满足条件。这之后如果 $x\ne 1$ 显然 $z=1$ 不满足条件。

所以就变成对 $(1,0)$ 最少进行多少次这个操作重新变回 $(1,0)$。

考虑类似 BSGS 的方法。处理出 $1\sim B$ 次操作后的结果存在哈希表里，然后对 $kB$ 次操作后的结果找到能让它变回 $(1,0)$ 的操作在哈希表里查询。

对于 $(x,y)$ 要找到让它变回 $(1,0)$ 的操作是简单的。第一个数显然是 $x$ 的逆元，然后由第一个数推第二个数即可。

$\gcd(A,n)\ne 1$ 第一个数显然不会变回 $1$。我们来粗略的证一下其他情况下操作次数不超过 $n$：
  - $A=1$ 时显然次数不超过 $n$ 次，略过。
  - 假设我们一共操作了 $m$ 次。
  - 如果操作 $m$ 次 $(A,1)$ 后能复原，操作 $m$ 次 $(A,B)$ 后也能复原。
    - 因为后者结束时第二个数是前者的 $B$ 倍。
  - 操作 $m$ 次 $(A,1)$ 后第二个数能复原，就有 $\sum\limits_{i=0}^{m-1} A^i\equiv 0\pmod n$。
  - 左右两边同时乘 $A-1$ 再加 $1$ 得到 $A^m\equiv 1\pmod n$。
    - 即第二个数复原的时候第一个数也会复原。
  - 对于复原第二个数，抽象到图上，每个点 $i$ 连向点 $(Ai+1)\bmod n$，由于 $A$ 与 $n$ 互质可得每个点出度入度均为 $1$。所以从点 $0$ 一定能操作回点 $0$ 且次数不超过 $n$。
  - 所以操作 $(A,1)$ 的次数不超过 $n$，操作 $(A,B)$ 的次数不超过 $n$，证完了。

于是 BSGS 取 $B=\sqrt n$ 就做完了，时间复杂度 $O(T\sqrt n)$，注意卡常。

::::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N=10000247;int read();
int B,n;
int bgcd(int x,int y){
	if(!y) return x;
	return bgcd(y,x%y);
}
void exgcd(int a,int b,int&x,int&y){
	if(!b){
		x=(a==1),y=0;
	}else{
		exgcd(b,a%b,y,x);
		y-=x*(a/b);
	}
}
int inv(int a,int b){
	int x,y;exgcd(a,b,x,y);
	return (x%n+n)%n;
}
class Hash{public:
	struct{int p,h;}e[N];bitset<N> b;int sft,m,ls[N];
	int hsh(int x){return 1ll*(x%N)*sft%N;}
	void clear(){while(m){b[ls[--m]]=0;}}
	void add(int x,int y){
		int k=hsh(x);
		while(b[k]){
			if(e[k].p==x) return;
			k=(k+1<N)?(k+1):0;
		}b[k]=1,e[k]={x,y},ls[m++]=k;
	}
	int query(int x){
		int k=hsh(x);
		while(b[k]){
			if(e[k].p==x) return e[k].h;
			k=(k+1<N)?(k+1):0;
		}return 0;
	}
}H;
int Solve(int k,int b){
	H.clear();
	int ax=1,ay=0,az=1;
	int ny=inv(k,n);
	if(!ny) return -1;
	for(int i=1;i<=B;i++){
		ax=ax*k%n;ay=(ay*k+b)%n;az=az*ny%n;
		H.add(ax*n+ay,i);
	}
	int by=0,bz=1;
	for(int i=0;i<=n;i+=B){
		int cx=bz,cy=(n-by*bz%n)%n;
		int cz=H.query(cx*n+cy);if(cz) return i+cz;
		by=(by*ax+ay)%n,bz=bz*az%n;
	}printf("o.o\n");return -1;
}
signed main(){
	mt19937 rnd(388);H.sft=rnd()%N;
	int T=read();while(T--){
		n=read();B=sqrt(n);
		int a=read();int b=read();int c=read();int d=read();
		int ax=a*b%n,ay=(c*b+d)%n;int az=Solve(ax,ay);if(az<0){printf("inf\n");continue;}
		int bx=a*b%n,by=(d*a+c)%n;int bz=Solve(bx,by);if(bz<0){printf("inf\n");continue;}
		printf("%lld\n",az*bz*2/bgcd(az,bz)); 
	}
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```
::::
