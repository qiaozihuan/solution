推式子。

首先我们考虑从 $(0,0,0)$ 走到 $(a,b,c)$ 的方案数，这个问题等价于 $a+b+c$ 操作中先取 $a$ 个 $x$ 方向操作，再在剩下 $b+c$ 个操作中取 $b$ 个 $y$ 方向操作，答案就是
$$\binom{a+b+c}{a}\binom{b+c}{b}$$

然后我们考虑从 $(0,0,0)$ 走到 $(a,b,c)$ 的概率，总的方案数为 $3^{a+b+c}$，即 $3$ 个方向的操作随便选，则概率为
$$\frac{1}{3^{a+b+c}}\binom{a+b+c}{a}\binom{b+c}{b}$$

显然，从 $(A,B,C)$ 走到 $(x,y,z)$ 的概率为
$$\frac{1}{3^{(A-x)+(B-y)+(C-z)}}\binom{(A-x)+(B-y)+(C-z)}{A-x}\binom{(B-y)+(C-z)}{B-y}$$

现在我们考虑如何计算答案，假设我们撞到墙的坐标为 $(0,y,z)$（其他两面同理），则概率为
$$\frac{1}{3^{A+(B-y)+(C-z)}}\binom{A+(B-y)+(C-z)}{A}\binom{(B-y)+(C-z)}{B-y}$$

距离的 $k$ 次方为
$$(y+z)^k$$

期望为
$$\frac{1}{3}\sum_{y=0}^B\sum_{z=0}^C\frac{(y+z)^k}{3^{A+(B-y)+(C-z)}}\binom{A+(B-y)+(C-z)}{A}\binom{(B-y)+(C-z)}{B-y}$$

:::info[为什么要除以 $3$？]
考虑到撞墙时的方向不确定，而只有从垂直于平面的方向撞墙才是合法的。因为三种撞墙方式对称，所以要除以 $3$。
:::

直接做是平方级别的，考虑如何优化：

考虑换元 $t=y+z$
$$ans=\sum_{t=0}^{B+C}\frac{t^k}{3^{A+B+C-t}}\binom{A+B+C-t}{A}\sum_{y=0}^t\binom{B+C-t}{B-y}$$

对于 $\sum_{y=0}^t\binom{B+C-t}{B-y}$，考虑递推求解，设 $f_i=\sum_{j=0}^i\binom{B+C-i}{B-j}$，我们先打表找规律：
$$f_0=\binom{B+C}{B}$$
$$f_1=\binom{B+C-1}{B}+\binom{B+C-1}{B-1}$$
$$f_2=\binom{B+C-2}{B}+\binom{B+C-2}{B-1}+\binom{B+C-2}{B-2}$$
$$\cdots$$

这使我们联想到杨辉三角，我们考虑 $f_{i+1}\to f_i$ 的转移：
$$2f_{i+1}=2\sum_{j=0}^{i+1}\binom{B+C-i-1}{B-j}$$
$$=\binom{B+C-i-1}{B}+\binom{B+C-i-1}{B-i-1}+\sum_{j=0}^i[\binom{B+C-i-1}{B-j-1}+\binom{B+C-i-1}{B-j}]$$
$$=\binom{B+C-i-1}{B}+\binom{B+C-i-1}{C}+\sum_{j=0}^i\binom{B+C-i}{B-j}$$
$$=\binom{B+C-i-1}{B}+\binom{B+C-i-1}{C}+f_i$$

整理一下：
$$f_{B+C}=1$$
$$f_i=2f_{i+1}-\binom{B+C-i-1}{B}-\binom{B+C-i-1}{C}$$
$$ans=\frac{1}{3}\sum_{t=0}^{B+C}\frac{t^k}{3^{A+B+C-t}}\binom{A+B+C-t}{A}f_t$$

对于 $ABC$ 都做一遍，求和则为最终的答案，总时间复杂度 $O(A+B+C+V\log\log V)$。

实现注意点：

1.预处理阶乘和阶乘逆元（递推预处理）

2.预处理 $3^i$ 逆元（递推预处理）

3.预处理 $i^k$（埃氏筛预处理）

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(auto i=j;i<=k;i++)
#define dFor(i,j,k) for(auto i=j;i>=k;i--)
using namespace std;
#define MAXN 15000005
#define Mod 998244353
int a,b,c,k,fra[MAXN],inv[MAXN],Pow3[MAXN],inv3[MAXN],pk[MAXN];
bool vis[MAXN];
int Pow(int x,int y){
	int ans=1;
	while(y){
		if(y&1){
			ans=1ll*ans*x%Mod;
		}
		x=1ll*x*x%Mod;
		y>>=1;
	}
	return ans;
}
void init(){
	cin>>a>>b>>c>>k;
	fra[0]=1;
	For(i,1,15000000){
		fra[i]=1ll*fra[i-1]*i%Mod;
	}
	inv[15000000]=Pow(fra[15000000],Mod-2);
	dFor(i,14999999,0){
		inv[i]=1ll*inv[i+1]*(i+1)%Mod;
	}
	Pow3[0]=1;
	For(i,1,15000000){
		Pow3[i]=1ll*Pow3[i-1]*3%Mod;
	}
	inv3[15000000]=Pow(Pow3[15000000],Mod-2);
	dFor(i,14999999,0){
		inv3[i]=1ll*inv3[i+1]*3%Mod;
	}
	For(i,1,15000000){
		pk[i]=1;
	}
	For(i,2,15000000){
		if(!vis[i]){
			pk[i]=Pow(i,k);
			For(j,2,15000000/i){
				pk[i*j]=1ll*pk[i]*pk[j]%Mod;
				vis[i*j]=1;
			}
		}
	}
}
int C(int n,int m){
	if(m>n) return 0;
	return 1ll*fra[n]*inv[n-m]%Mod*inv[m]%Mod;
}
int f[MAXN];
int work(int a,int b,int c,int k){
	f[b+c]=1;
	dFor(i,b+c-1,0){
		f[i]=f[i+1]*2%Mod;
		f[i]=(f[i]-C(b+c-i-1,b)+Mod)%Mod;
		f[i]=(f[i]-C(b+c-i-1,c)+Mod)%Mod;
	}
	int ans=0;
	For(t,0,b+c){
		ans=(ans+1ll*pk[t]*inv3[a+b+c-t]%Mod*C(a+b+c-t,a)%Mod*f[t]%Mod)%Mod;
	}
	ans=1ll*ans*inv3[1]%Mod;
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	init();
	cout<<((work(a,b,c,k)+work(b,c,a,k))%Mod+work(c,a,b,k))%Mod<<endl;
	return 0;
}
```
:::
