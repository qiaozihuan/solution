> **这是一道交互题。**
>
> 有一个长度为 $n$ 的隐藏序列 $a_0\sim a_{n-1}$，保证 $a_i\in [0,10^{18}]$ 且随机生成。
>
> 你可以进行 $A$ 次询问，每次询问可以给出不超过 $B$ 个二元组 $(x_i,y_i)$，交互库返回 $a_{x_i}+a_{y_i}$ 构成的集合（从小到大返回，不知道和与二元组的对应关系）。
>
> 要求还原这个序列。
>
> $T=20,5\le n\le 500$，你要满足 $A\le 2,B\le n-1,x_i\not=y_i$，每个 $(x_i,y_i)$ 在所有询问中至多出现 $1$ 次来获得满分。

因为 $a_i$ 随机生成，我们可以认为任意两个不恒等的表达式取值不同。

显然因为只能询问 $2$ 次考虑特殊结构，链和菊花。

但是返回结果已被排序，我们希望识别出每个和对应的二元组。

第一次询问菊花，询问 $(0,1)\sim (0,n-1)$，但发现 $(0,1)$ 链要询问，所以询问 $(0,2)\sim (0,n-1)$。

定义 $S_i=a_0+a_i(2\le i\le n-1)$，于是第一次询问返回的集合为 $R_1=\{S_2,S_3,\cdots,S_{n-1}\}$。

第二次询问链，询问 $(0,1),(1,2)\sim (n-2,n-1)$。

定义 $P_i=a_i+a_{i+1}(0\le i\le n-2)$，于是第二次询问返回的集合为 $R_2=\{P_0,P_1,\cdots,P_{n-2}\}$。

若我们知道 $x=P_0=a_0+a_1,y=S_2=a_0+a_2,z=P_1=a_1+a_2$，可以解出 $\begin{cases}a_0=\frac{x+y-z}{2}\\a_1=\frac{x+z-y}{2}\\a_2=\frac{y+z-x}{2}\end{cases}$。

然后我们由发现 $S_p+P_{p-1}-S_{p-1}=2a_p$，考虑能不能解出 $a_0\sim a_2$ 之后递推求出所有 $a$。

我们希望找到 $P_0=a_0+a_1,P_1=a_1+a_2$，发现 $P_0-P_1=a_0-a_2$，然后发现 $a_0-a_2$ 这个差也可以由 $S_3-P_2$ 得到。

于是枚举 $x\in R_1,y\in R_2$，将二元组 $(x,y)$ 放入编号为 $x-y$ 的桶 $V_{x-y}$ 中，在数据随机下，$V_{P_0-P_1}$ 的大小应该为 $1$。

然后发现还有类似恒等式 $P_2-P_1=a_3-a_1,S_3-P_0=a_3-a_1$，此时 $V_{P_2-P_1}$ 的大小也应该是 $1$。

因此在所有二元对 $(P_i,P_j)$ 中，满足 $|V_{P_i-P_j}|=1$ 的只有 $(P_0,P_1)$ 和 $(P_2,P_1)$。

于是枚举所有 $(P_i,P_j)$，假设找到了这样的二元组，不妨先假设其对应 $(P_0,P_1)$。

但是此时我们不知道哪个数是 $S_2$，因此我们枚举 $R_1$ 中每个数，设 $k=S_2=a_0+a_2$。

若 $k+P_0+P_1$ 为奇数那么不合法，否则带入前面的式子解出 $a_0,a_1,a_2$。

取出 $X=S_3=a_0+a_3,Y=P_2=a_2+a_3$，此时 $X+Y-k=2a_3$，则 $a_3=\frac{X+Y-k}{2}$。

我们尝试递推恢复后续元素，我们维护 $u=S_{p-1},v=S_{p},w=P_{p-1}$。

此时 $u-w=a_0-a_{p}$，然后发现 $a_0-a_p$ 这个差还可以由 $S_{p+1}-P_{p}$ 得到，也就是 $V_{u-w}$ 中应该恰好有 $2$ 个元素，$(S_{p-1},P_{p-1}),(S_{p+1},P_{p})$。

如果有 $\not=2$ 个元素那么不合法，否则令 $x=S_{p+1},y=P_{p}$，此时我们有 $x=S_{p+1}=a_0+a_{p+1},y=P_{p}=a_{p}+a_{p+1},v=S_{p}=a_{0}+a_{p}$，可以解出 $a_{p+1}=\frac{x+y-v}{2}$。

然后更新 $u'=v,v'=x,w'=y$。

时间复杂度 $\mathcal{O}(n^2)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<ll,ll>
using namespace std;

unordered_map<ll,vector<PII> >V;

std::vector<long long> game(int n);
std::vector<long long> ask(std::vector<int> x,std::vector<int> y);

vector<ll> game(int n){
	V.clear();
	vector<ll>a(n);
	vector<int>X,Y;
	FL(i,2,n-1) X.push_back(0),Y.push_back(i);
	vector<ll>res1=ask(X,Y);
	X.clear(),Y.clear();
	FL(i,0,n-2) X.push_back(i),Y.push_back(i+1);
	vector<ll>res2=ask(X,Y);
	for(ll i:res1)
		for(ll j:res2)
			V[i-j].push_back({i,j});
	for(ll i:res2)
		for(ll j:res2)
			if(V.count(i-j)&&(int)V[i-j].size()==1){
				for(ll k:res1){
					if((k+i+j)&1) continue;
					ll u=k,v=V[i-j][0].first,w=V[i-j][0].second;
					a[0]=(i-j+k)/2,a[1]=(i+j-k)/2,a[2]=(-i+j+k)/2,a[3]=(v+w-k)/2;
					bool fg=1;
					FL(p,4,n-1){
						if(!V.count(u-w)||(int)V[u-w].size()!=2){
							fg=0;
							break;
						}
						auto it=V[u-w][V[u-w][0]==(PII){u,w}];
						ll x=it.first,y=it.second;
						if((x+y-v)&1){
							fg=0;
							break;
						}
						a[p]=(x+y-v)/2;
						u=v,w=y,v=x;
					}
					if(fg) return a;
				}
			}
	assert(0);
	return {};
}
```
