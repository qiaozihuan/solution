## 传送门
>
>[洛谷传送门](https://www.luogu.com.cn/problem/P4902)
>
## 思路
看一下求解的式子：
$$\prod_{i=A}^{B}\prod_{j=1}^{i}\left(\frac{i}{j}\right)^{\left\lfloor \frac{i}{j} \right\rfloor}\bmod 19260817$$
那么我们设一个 $P(n)$，
$$
P(n)=\prod_{i=1}^{n}\prod_{j=1}^{i}\left(\frac{i}{j}\right)^{\left\lfloor \frac{i}{j} \right\rfloor}
$$
则原式可写为：$\dfrac{P(B)}{P(A-1)}$，把 $P(n)$ 分母和分子分开，
$$
P(n)=\frac{U(n)}{V(n)}
$$
那么 $U(n)$ 的值为：
$$
U(n)=\prod_{i=1}^{n} i^{\sum_{j=1}^{i} \left \lfloor \frac{i}{j} \right \rfloor}\\
$$
在这里，$i$ 的指数可以继续变成：
$$
\sum_{j=1}^{i} \left \lfloor \frac{i}{j} \right \rfloor=\sum_{k=1}^{i} d(k)
$$
$d(k)$ 为 $k$ 的正因子个数。
>
>**证明**：\
>对于等式左边的 $\sum_{j=1}^{i} \left \lfloor \frac{i}{j} \right \rfloor$，\
>把它转换为：
>$$\sum_{j=1}^{i} \sum_{\substack{k=1 \\ j\mid k}}^{i} 1$$
>对于当前的式子，交换 $j$ 和 $k$ 的位置，变为：$$\sum_{k=1}^{i} \sum_{j\mid k} 1$$
>再对于等式右边的 $\sum_{k=1}^{i} d(k)$，\
>把它转换为：$$\sum_{k=1}^{i} \sum_{j\mid k} 1$$
>这时，与上面的式子相等，证毕。
>
$V(n)$ 则是：
$$
V(n)=\prod_{i=1}^{n} \prod_{j=1}^{i} j^{\left \lfloor \frac{i}{j} \right \rfloor}
$$
设 $G(i)$ 为 $\prod_{j=1}^{i} j^{\left \lfloor \frac{i}{j} \right \rfloor}$，\
则 $V(i)=\prod_{i=1}^{n} G(i)$。\
经过推算发现 $G(i)$ 满足如下递推式：
$$G(i)=G(i-1) \times (\prod_{d\mid i} d)$$
>
>**证明**：\
>比较 $G(i)$ 和 $G(i-1)$，\
>我们把两个函数的值写出来：
>$$G(i)=\prod_{j=1}^{i} j^{\left \lfloor \frac{i}{j} \right \rfloor}\\ G(i-1)=\prod_{j=1}^{i-1} j^{\left \lfloor \frac{i-1}{j} \right \rfloor}$$
>因为 $\left \lfloor \dfrac{i-1}{i} \right \rfloor=0$，我们为了与 $G(i)$ 的范围对其，\
>所以 $G(i-1)=\prod_{j=1}^{i} j^{\left \lfloor \frac{i-1}{j} \right \rfloor}$。\
>我们把 $G(i)$ 和 $G(i-1)$ 相减得到：$G(i)-G(i-1)=\prod_{j=1}^{i} j^{\left \lfloor \frac{i}{j} \right \rfloor-\left \lfloor \frac{i-1}{j} \right \rfloor}$
>现在分析一下 $j$ 的指数 $x_j=\left \lfloor \dfrac{i}{j} \right \rfloor-\left \lfloor \dfrac{i-1}{j} \right \rfloor$。\
>如果 $j\mid i$，那么有 $i=kj$，即 $\left \lfloor \dfrac{i}{j} \right \rfloor=k$，$\left \lfloor \dfrac{i-1}{j} \right \rfloor=k-1$，所以 $x_j=1$\
>如果 $j\nmid i$，那么$i-1,i\in [kj,(k+1)j)$，因此下取整相等，所以 $x_j=0$\
>所以有：$$
x_j=
\begin{cases}
1 & j\mid i \\
0 & j\nmid i
\end{cases}
$$\
>因此：
>$$\frac{G(i)}{G(i-1)}=\prod_{\substack{j=1 \\ j\mid i}}^{i} j=\prod_{d\mid i} d$$
>这时，有：
>$$G(i)=G(i-1)\times (\prod_{d\mid i} d)$$
>证毕。
>
很明显，$\prod_{d\mid i} d$ 我们还不知道怎么搞，所以拆成 $i \times P(i)$，\
这里的 $P(i)=\prod_{\substack{d\mid i \\ d<i}} d$，\
这里就能做了，所以有：$$G(i)=G(i-1) \times i \times P(i)$$
最后查询的结果为：
$$\frac{U(B)\cdot V(A-1)}{V(B)\cdot U(A-1)} \mod 19260817$$
完结！
## data([AC_link](https://www.luogu.com.cn/record/252453231)）
```CPP
///#pragma GCC optimize(2)
#include<bits/stdc++.h>
//#define gets(S) fgets(S,sizeof(S),stdin)
//#define f first
//#define s second
using namespace std;
typedef long long ll;
typedef pair<int, int> pii;
const int MAX=1e6+10,NAX=6e1+10,mod=19260817,INF=0x3f3f3f3f;
int t;
int a,b;
ll d[MAX],D[MAX];
ll F[MAX];
ll P[MAX];
ll G[MAX];
ll H[MAX];//代指V
ll quick_pow(ll a,ll b){
	ll ret=1;
	while(b){
		if(b&1){(ret*=a)%=mod;}
		(a*=a)%=mod;
		b>>=1;
	}return ret;
}
void Process(int n){
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j+=i){
			d[j]=(d[j]+1)%(mod-1);}
	}
    D[0]=0;
	for(int i=1;i<=n;i++){
        D[i]=(D[i-1]+d[i])%(mod-1);}
    F[0]=1;
	for(int i=1;i<=n;i++){
        F[i]=F[i-1]*quick_pow(i,D[i])%mod;}
	for(int i=1;i<=n;i++){P[i]=1;}
	for(int i=1;i<=n;i++){
		for(int j=i<<1;j<=n;j+=i){
            P[j]=P[j]*i%mod;}
    }
    G[1]=1;
	for(int i=2;i<=n;i++){
        G[i]=G[i-1]*i%mod*P[i]%mod;}
    H[0]=1;
	for(int i=1;i<=n;i++){
        H[i]=H[i-1]*G[i]%mod;}
}
int main(){
	scanf("%d",&t);
	Process(1000000);
	while(t--){
		scanf("%d%d",&a,&b);
		printf("%lld\n",(H[a-1]*F[b]%mod)*quick_pow(F[a-1]*H[b]%mod,mod-2)%mod);
	}
	return 0;
}
```
