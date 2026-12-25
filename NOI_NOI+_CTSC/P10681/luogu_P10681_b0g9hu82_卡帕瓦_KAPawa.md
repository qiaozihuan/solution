感谢 zt17 大哥给我推的题喵！

来一发不太一样的生成函数做法喵！

首先能想到二分图建模。我们把每一行看成一个左部点，每一列看成一个右部点。如果 $A_{i,j}=1$，就把左边的 $i$ 号点连向右边的 $j$ 号点。题目条件转化为每个点的度数 $\in\{1,2\}$。

因为不会出现重边，所以若整张图合法，则每个连通块要么是一条路径，要么是一条长度不小于 $4$ 的偶环。

我们考虑用 $x$ 标记左部点，用 $y$ 标记右部点，尝试求出每个连通块的指数生成函数。

以下记 $z=xy$。

对于一个连通块，我们分几种情况。

1. 两端异侧的路径。如果有 $k$ 个左部点和 $k$ 个右部点，那么对应着 $(k!)^2$ 种路径。对应的 EGF 为 $\sum_{k=1}^{\infty}z^k$。
2. 两端都在左侧的路径。如果有 $k+1$ 个左部点和 $k$ 个右部点，对应着 $\frac{k!\times (k+1)!}{2}$ 种路径。对应的 EGF 为 $\sum_{k=1}^{\infty} \frac{xz^k}{2}$。
3. 两端都在右侧的路径。如果有 $k$ 个左部点和 $k+1$ 个右部点，对应着 $\frac{k!\times (k+1)!}{2}$ 种路径。对应的 EGF 为 $\sum_{k=1}^{\infty} \frac{yz^k}{2}$。
4. 一个偶环。如果有 $k$ 个左部点和 $k$ 个右部点，对应着 $\frac{(k!)^2}{2k}$ 种偶环（从环上每个点开始顺时针、逆时针可以得到本质相同的环），所以偶环对应的 EGF 为 $\sum_{k=2}^{\infty} \frac{z^k}{2k}$。

我们设一个连通块的 EGF 为 $C(x,y)$，那么有：

$$
C(x,y)=\frac{z}{1-z}\left(1+\frac{x+y}{2}\right)+\sum_{k\ge 2}\frac{z^k}{2k}
$$

所以若设整张图对应的生成函数是 $F(x,y)$，则有 $F(x,y)=\exp C(x,y)$。最后，答案就是 $N!M![x^Ny^M]F(x,y)$。

让我们把 $F$ 对 $x$ 求一个偏导。其中，$y$ 看作常数，但是 $z$ 会随 $x$ 变化而变化，所以我们换个元。因为 $\frac{\partial z}{\partial x}=y$，所以：

$$
z=xy=x\frac{\partial z}{\partial x}
$$

因此对于某一个 $z$ 的函数 $G(z)$，就有：

$$
x\frac{\partial}{\partial x}G(z)=zG'(z)
$$

然后我们把刚才生成函数的路径部分和偶环部分分开。

对于路径部分：

$$
\frac{d}{dz}\frac{z}{1-z}=\frac{1}{(1-z)^2}
$$

所以：

$$
x\partial_x\left[\frac{z}{1-z}\left(1+\frac{x+y}{2}\right)\right]=\frac{z}{(1-z)^2}\left(1+\frac{x+y}{2}\right)+\frac{xz}{2(1-z)}
$$

对于偶环部分：

$$
x\partial_x\sum_{k\ge 2}\frac{z^k}{2k}=\sum_{k\ge 2}\frac{z^k}{2}=\frac{z^2}{2(1-z)}
$$

所以就有：

$$
xF_x=(xC_x)F
$$

把上面两部分代回，得到：

$$
xF_x=\left[\frac{z}{(1-z)^2}\left(1+\frac{x+y}{2}\right)+\frac{xz+z^2}{2(1-z)}\right]F
$$

设 $f_{i,j},g_{i,j},h_{i,j}$ 分别是 $F,\frac{F}{1-z},\frac{F}{(1-z)^2}$ 的系数。

因为 $z=xy$，所以乘上 $\frac{1}{1-z}$ 相当于沿对角线做前缀和。所以有：

$$
g_{i,j}=g_{i-1,j-1}+f_{i,j}\\
h_{i,j}=h_{i-1,j-1}+g_{i,j}
$$

我们从刚才的求导式里提出 $[x^iy^j]$，则有：

$$
if_{i,j}=h_{i-1,j-1}+\frac{h_{i-2,j-1}+h_{i-1,j-2}+g_{i-2,j-1}+g_{i-2,j-2}}{2}
$$

初始 $f_{0,0}=1$，其余 $f_{0,j}=0$，$O(NM)$ 递推即可。只保留最近的三行可以做到空间复杂度 $O(M)$。成功抢到了最优解。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll int
using namespace std;
const ll N=3005,mod=1e9+7,inv2=(mod+1)>>1;

namespace IO{
	const static int _M=1e6+5,_K=2e6+5;
	char ibuf[_K],obuf[_K],_st[_K],*p1(0),*p2(0);
	static int _cnt=0,_top=0;
	inline void flush(){return fwrite(obuf,1,_cnt,stdout),_cnt=0,void();}
	struct AutoFlush{~AutoFlush(){flush();}}flusher;
	inline char gc(){return (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,_K,stdin),p1==p2)?EOF:*p1++);}
	template<typename T>inline void read(T&x){
		x=0;char c;bool f=0;
		do{c=gc();if(c=='-') f=1;}while(c<48);do{x=(x<<3)+(x<<1)+(c^48);c=gc();}while(c>=48);
		return(f?x=~x+1,void():void()),void();
	}
	template<typename T>inline void readmod(T&x,ll mod){
		x=0;char c;
		do{c=gc();}while(c<48);do{x=((x<<3)+(x<<1)+(c^48))%mod;c=gc();}while(c>=48);
		return;
	}
	inline bool read(string&s){
		s.clear();char c;
		do{c=gc();}while(c!=char(EOF)&&(unsigned char)c<=' ');
		while(c!=char(EOF)&&(unsigned char)c>' ') s.push_back(c),c=gc();
		return !s.empty();
	}
	inline bool read(char&c){
		do{c=gc();}while(c!=char(EOF)&&c<=' ');
		return c!=char(EOF);
	}
	inline void pc(char c){obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	inline void ps(string s){for(auto c:s)obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	template<typename T>inline void write(T x,char c='\0'){
		if(x<0) pc('-'),x=-x;
		do{_st[++_top]=(x%10)|48;}while(x/=10);while(_top)pc(_st[_top--]);
		return(c?pc(c):void()),void();
	}
}using namespace IO;

ll n,m,fac[N],infac[N],inv[N],f,g[3][N],h[3][N];
ll cur,pre1,pre2,inv2i,i,j,res;

inline ll ksm(ll a,ll b){
	
	res=1;
	while(b){if(b&1) res=1ll*res*a%mod;a=1ll*a*a%mod,b>>=1;}
	return res;
}

inline void init(ll n){
	
	fac[0]=inv[0]=1;
	for(i=1;i<=n;i++) fac[i]=1ll*fac[i-1]*i%mod;
	
	infac[n]=ksm(fac[n],mod-2);
	for(i=n-1;~i;i--) infac[i]=1ll*infac[i+1]*(i+1)%mod,inv[i+1]=1ll*infac[i+1]*fac[i]%mod;
	
	return;
}

int main(){
	
	read(n),read(m),init(max(n,m));
	
	f=0,g[0][1]=h[0][1]=1;
	for(i=1;i<=n;i++){
		
		cur=i%3,pre1=(i+2)%3,pre2=(i+1)%3,inv2i=1ll*inv2*inv[i]%mod;
		
		g[cur][1]=h[cur][1]=0;
		for(j=1;j<=m;j++){
			
			f=(2ll*h[pre1][j]+h[pre2][j]+h[pre1][j-1]+g[pre2][j]+g[pre2][j-1])%mod*inv2i%mod;
			g[cur][j+1]=(f+g[pre1][j])%mod,h[cur][j+1]=(g[cur][j+1]+h[pre1][j])%mod;
		}
	}
	
	write(1ll*f*fac[n]%mod*fac[m]%mod,'\n');
	
	return 0;
}

/*

给出 N,M，求有多少 N\times M 的 0/1 矩阵满足每行、每列都至少有一个 1 且至多有两个 1...
N,M\le 3000

我们考虑图论建模。行 -> 左部点 列 -> 右部点
看一下，合法当且仅当......

每个点度数 \in\{1,2\}

所以每个连通块都是长度至少为 4 的偶环或者一条路径！

我们尝试写出答案对应的二元指数生成函数~
用 x 标记左部点，y 标记右部点

一个偶环：
\sum_{k=2} \frac{x^ky^k}{2k}

两端异侧的路径：
\sum_{k=1} x^ky^k

两端都在左侧的路径：
\sum_{k=1} \frac{x^{k+1}y^k}{2}

两端都在右侧的路径：
\sum_{k=1} \frac{x^ky^{k+1}}{2}

那么一个连通块

C(x,y)=\frac{z}{1-z}\left(1+\frac{x+y}{2}\right)+\sum_{k\ge 2}\frac{z^k}{2k}

那么答案为 F(x,y)=e^{C(x,y)}.

导导导导导导导导导！对 x 求个偏导嘟嘟嘟

x\frac{\partial}{\partial x}G(z)=zG'(z)
就可以把 z 消掉了！

\frac{z}{1-z} -> \frac{z}{(1-z)^2}
1+\frac{x+y}{2} -> frca{x}{2}

偶环部分：

x\partial_x z^k=kz^k
所以 

\sum_{k\ge 2}\frac{z^k}{2k} -> \frac{z^2}{2(1-z)}

F_x 是 F 对 x 的偏导
F_x=FC_x

xF_x=\left[\frac{z}{(1-z)^2}\left(1+\frac{x+y}{2}\right)+\frac{xz+z^2}{2(1-z)}\right]F

设 f_{i,j} g_{i,j} h_{i,j} 分别是 F,\frac{F}{1-z},\frac{F}{(1-z)^2} 的系数

g_{i,j}=f_{i,j}+g_{i-1,j-1}
h_{i,j}=g_{i,j}+h_{i-1,j-1}

if_{i,j}=h_{i-1,j-1}+\frac{h_{i-2,j-1}+h_{i-1,j-2}+g_{i-2,j-1}+g_{i-2,j-2}}{2}

这百分之一个亿可以直接递推了吧
时间复杂度 O(NM)

答案是 n!m!f_{n,m}

*/
```
:::
