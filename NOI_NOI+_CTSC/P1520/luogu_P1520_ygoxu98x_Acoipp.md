## 分析

在 $Z[x]$ 上对 $x^n-1$ 进行分解，容易发现：

$$
x^n-1=\prod_{d \mid n}\phi_d(x)
$$

还有：

$$
\phi_n(x)=\prod_{d \mid n}(x^d-1)^{\mu(\frac nd)}
$$

上面的两个是分圆多项式的基本知识，这里不再赘述，感兴趣的同学可以左转 [_HofFen 的博客园](https://www.cnblogs.com/AllWeKnow/p/13518485.html)。

我们重点讲解如何快速把上面的式子求出来。

我们可以化简一下形式：

$$
\begin{aligned}

\phi_n(x)&=\prod_{d \mid n}(x^d-1)^{\mu(\frac nd)} \\
&=(-1)^{\sum_{d \mid n}\mu(\frac nd)}\prod_{d \mid n}(1-x^d)^{\mu(\frac nd)} \\
&=(-1)^{[n=1]}\prod_{d \mid n}(1-x^d)^{\mu(\frac nd)} \\
\end{aligned} 
$$

所以暴力枚举每个 $d \mid n$ 计算 $\phi_d(x)$ 即可。

**注意：$n=1$ 的时候要反号。**

对于每个 $\phi_n(x)$，枚举 $d \mid n$ 计算后面的一堆连乘就可以了。

先让 $A=1,B=1$。

- 若 $\mu(\frac nd)=0$，不管他就可以了。

- 若 $\mu(\frac nd)=1$，那么让 $A \gets A(1-x^d)$ 即可。

- 否则让 $B \gets B(1-x^d)$ 即可。

我们要求出多项式 $C$ 满足 $A=BC$，于是我们考虑 $A,B$ 的形式，那么我们发现这是一个二项式，每次可以取前面的 $1$ 或者后面一项 $-x^d$。

先把前面的 $A$ 的多项式用 01 背包展开，然后我们要对 01 背包用 $B$ 中的元素做撤销操作，于是用 01 背包的“逆元”完全背包撤销即可。

最后的结果就是 $C$ 展开之后的样子。

注意 01 背包转移的时候是做减法，不是加法，因为 $x^d$ 前面有负号。

## 代码

代码如下，时间复杂度严格低于 $O(n^2)$，甚至在 $n\le 10^5$ 的时候都跑得飞快。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 6005
#define M 205
#define K 100005
using namespace std;
struct vec{vector<ll> op;}p[M],a,b,c,emp;
bool cmp(vec a,vec b){
	if(a.op.size()!=b.op.size()) return a.op.size()<b.op.size();
	for(ll i=a.op.size()-1;i>=0;i--){
		if(abs(a.op[i])!=abs(b.op[i])) return abs(a.op[i])<abs(b.op[i]);
		if(a.op[i]!=b.op[i]) return a.op[i]<b.op[i];
	}
	return 1;
}
ll n,i,pri[K],tot,mu[K],vis[K],ttt;
inline void init(){
	mu[1] = 1;
	for(ll i=2;i<=1e5;i++){
		if(!vis[i]) pri[++tot] = i,mu[i] = -1;
		for(ll j=1;j<=tot;j++){
			if(i*pri[j]>1e5) break;
			vis[i*pri[j]] = 1;
			if(i%pri[j]==0){
				mu[i*pri[j]] = 0;
				break;
			}
			else mu[i*pri[j]] = -mu[i];
		}
	}
}
inline void print(vec a){
	ll fron = 0;
	for(ll i=a.op.size()-1;i>=0;i--){
		if(!a.op[i]) continue;
		if(fron) if(a.op[i]>0) cout<<"+";
		fron=1;
		if(a.op[i]==-1) cout<<"-";
		else if(a.op[i]!=1) cout<<a.op[i];
		if(i==0){
			if(abs(a.op[i])==1) cout<<1;
			continue;
		}
		if(i==1) cout<<"x";
		else cout<<"x^"<<i;
	}
}
inline vec solve(ll x){
	vector<ll> a,b;
	a.clear(),b.clear(),c.op.clear();
	c.op.resize(x+1);
	c.op[0] = 1;
	for(ll i=1;i*i<=x;i++){
		if(x%i!=0) continue;
		if(mu[x/i]==1) a.push_back(i);
		if(mu[x/i]==-1) b.push_back(i);
		if(i!=x/i){
			if(mu[i]==1) a.push_back(x/i);
			if(mu[i]==-1) b.push_back(x/i);
		}
	}
	for(ll i=0;i<a.size();i++) for(ll j=x;j>=a[i];j--) c.op[j] -= c.op[j-a[i]];
	for(ll i=0;i<b.size();i++) for(ll j=b[i];j<=x;j++) c.op[j] += c.op[j-b[i]];
	if(x==1) for(ll i=0;i<c.op.size();i++) c.op[i]=-c.op[i];
	while(c.op.back()==0) c.op.pop_back();
	return c;
}
int main(){
	init();
	cin>>n;
	for(i=1;i*i<=n;i++){
		if(n%i!=0) continue;
		p[++ttt] = solve(i);
		if(n/i!=i) p[++ttt] = solve(n/i);
	}
	sort(p+1,p+ttt+1,cmp);
	if(ttt==1) return print(p[ttt]),0;
	for(i=1;i<=ttt;i++) cout<<'(',print(p[i]),cout<<')';
	return 0;
}
/*
Input:
2

Output:
(x-1)(x+1)
*/
```
