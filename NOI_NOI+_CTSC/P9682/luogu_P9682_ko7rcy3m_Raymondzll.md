## P9682 Electro Master

以下为赛时做法。但我赛时出了一个小问题导致大样例怎么也过不去。赛后一发过了。与标程想法不太一样，给大家参考。

### 解题思路

拿到题目知道是思维转化加 DP 题。那我们先来看怎么简化模型。

观察 1：电性是固有的属性，而粒子种类是由过程决定的。

观察 2：一个粒子只会和其左右粒子相撞，换言之，粒子相对位置不变。

观察 3：每发生一次有效（电性不同的粒子）碰撞，两个参与碰撞的粒子种类 switch 一下。

由以上，我们发现，一个粒子最后的种类和两个量有关：它自己电性和左右电性的异同，它和左右的碰撞次数。有效碰撞次数为奇数的会变成 B 粒子。

观察 4：向左运动的粒子总数不变。

观察 5：最后向左运动的粒子都在最左侧。

所以如果每个粒子电性已知，那最后运动方向也已知。但怎么分别计算和左边、右边的碰撞次数呢？我们需要模拟一下。

![](https://cdn.luogu.com.cn/upload/image_hosting/ucoo2xzb.png)

手画图。红色表示碰撞。

## 观察 6：相邻间隙中的碰撞次数最多差 1。

原因：考虑这个弯弯绕绕的 S 形，容易证明这个结论。

观察 7：这个差由初始方向和结束方向决定。

由此我们知道了一个确定电性下的做法：确定了（其实就是数出了）末尾向左的粒子个数，从头开始对比初始方向、结束方向加一减一，然后按照观察 3 后写的判断是 A 还是 B。

**在之后我将以“边”代替两个粒子之间的碰撞数，“格子”代替粒子方向。1 代表向左，0 向右。由于有无贡献只和奇偶性相关，1、0 也代表奇、偶。**

考虑一个 $O(n^2)$ 的 DP。记 $dp_{i,j}$ 为假设总共有 $i$ 个正粒子，并且前 $i$ 个粒子中有 $j$ 个设定为正电的总贡献（左侧收集到的 B 粒子数）

为了转移我想到的是加更多变量辅助转移。由于“贡献”由多个变量决定，我记录了三个量：$p$ 为格子值，$q$ 为边权，$r$ 为半边的有效碰撞数（记录 $r$ 是因为只靠半边没办法确定是否有贡献），三者都是 01 值。

![](https://cdn.luogu.com.cn/upload/image_hosting/xsx73v6n.png)

考虑转移。首先 $q'=p\oplus q\oplus 1$，根据观察 7 及推论，由于有贡献的粒子最后肯定向左，因此如果初始向左对边权没有改变，向右（$p=0$）会边权取反。因此有上式。

有效需要边权为 $1$ 且两边的格子初始方向不同。$r'=q'\&(p\oplus t)$。

我们写出了 $dp_{i,j,t,p',r'}=dp_{i,j-t,p,q,r}+r\oplus r'$ 这个式子。然后我赛时天真地止步于此，大样例测出 2061。人崩溃了。

注意到 dp 数组其实不是一种贡献，而是多种贡献的和。只要是前 $i$ 个里 $j$ 个正的都算进来了。没什么好的解决办法，就加了一个计数的数组 k，每次转移 k 并进来，并且用小的 k 乘上 $r\oplus r'$。

$Ans=\sum\limits_{i,j}(\sum\limits_{p,q,r}dp_{i,j,p,q,r})\times \dbinom{\text{i之后的?数}}{\text{i-1-j-(i之后的+数)}}$

那个组合数我思考了一会儿。由于 $dp_i$ 是没算上 $i$ 这个位置的贡献的，所以这里借 $dp_{i,j,p,q,r}$，来表示前 $i-1$ 个最终为正的贡献。因此有一个减一。请读者仔细思考。

然后不用为 $n$ 个全正担心。这样的话没有碰撞，也就没有贡献。

也不用为全负担心，都往右边动，自然没贡献。

跑的不错，单点150ms。

```cpp
#include <bits/stdc++.h>
#define fr(i,a,b) for(int i=a;i<=b;i++)
using namespace std;
typedef long long ll;
int n;string s;
ll f[2010][2010][2][2][2],k[2010][2010][2][2][2];
ll sufque[2010],sufplu[2010];
const int M=998244353;
bool tru(int i){return s[i]=='+'||s[i]=='?';}
bool fal(int i){return s[i]=='-'||s[i]=='?';}
ll ksm(ll a,ll b){ll res=1;while(b){if(b&1)(res*=a)%=M;(a*=a)%=M;b>>=1;}return res;}
ll fac[2010],inv[2010];
void init(){
    fac[0]=1;for(int i=1;i<=2000;i++)fac[i]=fac[i-1]*i%M;
    inv[2000]=ksm(fac[2000],M-2);for(int i=2000;i>=1;i--)inv[i-1]=inv[i]*i%M;
}
ll C(ll x,ll y){
    if(y<0||y>x||x<0)return 0;
    if(y==0||y==x)return 1;
    return fac[x]*inv[y]%M*inv[x-y]%M;
}
int main(){
	init();
	cin>>s;n=s.size();s=" "+s;
	for(int i=n;i>=1;i--){
		sufque[i]=sufque[i+1];
		sufplu[i]=sufplu[i+1];
		if(s[i]=='?')sufque[i]++;
		if(s[i]=='+')sufplu[i]++;
	}
	if(tru(1))k[1][1][1][0][0]=1;
	if(fal(1))k[1][0][0][0][0]=1;
	fr(i,2,n)fr(j,0,i)
		fr(p,0,1)fr(q,0,1)fr(r,0,1)
			fr(t,0,1){
				if(t&&(!j||!tru(i)||!k[i-1][j-1][p][q][r]))continue;
				if(!t&&(!fal(i)||!k[i-1][j][p][q][r]))continue;
				int b=p^q^1,g=b&(p^t);
				(f[i][j][t][b][g]+=f[i-1][j-t][p][q][r]+(r^g)*k[i-1][j-t][p][q][r])%=M;
				(k[i][j][t][b][g]+=k[i-1][j-t][p][q][r])%=M;
			}
//	for(int i=1;i<=n;i++){
//		for(int j=0;j<=i;j++){
//			cout<<i<<" "<<j<<" | ";
//			fr(p,0,1)fr(q,0,1)fr(r,0,1)cout<<f[i][j][p][q][r]<<" ";cout<<endl;
//		}
//	}
	ll F=0;
	fr(i,2,n)fr(j,0,i-1){
		ll tmp=0;fr(p,0,1)fr(q,0,1)fr(r,0,1)(tmp+=max(0ll,f[i][j][p][q][r]))%=M;
		(F+=tmp*C(sufque[i+1],i-1-j-sufplu[i+1]))%=M;
	}
	cout<<F;
	return 0;
}
```
