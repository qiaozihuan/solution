别的题解直接构造太抽象了，为什么不是 dp 出最优解啊。

测试点 $1$ 显然就是 $1000$ 个点之间两两连边，这样出度为 $N-1$ 的点一定就是最大值（定义 $u\to v$ 为 $a_u>a_v$，边的方向由交互库决定）

一个显然的结论是，如果想要立刻，即 $t=1$ 的找出一组数中的最大值，必须使用两两连成完全图的方式。

注意到 $s=1099944$ 是一个很死的限制，我们可以直接考虑在 $t$ 给定的情况下**最优化**询问组数。这时不应该去直接构造，因为这样很难调整出底层的最优解，可以考虑动态规划出解。

令 $f_{n,k}$ 为 $t=k$ 时，$n$ 个点询问出最大值，最少需要多少次询问。我们考虑在这一层中，将 $n$ 个点划分成 $p$ 组，我们在第 $t$ 层中要干的事情就是要将 $n$ 个点中找出最大值，变为 $p$ 个点中找出最大值。


转移即为：

$$f_{n,k}=\min_{p=1}^n \lbrace f_{p,k-1}+\text{cost}(n,p)\rbrace$$


其中 $\text{cost}(n,p)$ 代表立刻从 $n$ 个点中缩减为 $p$ 个点的最小询问次数。


那么本层所需要的代价，就是考虑每组的点数为 $b_1,b_2,\cdots,b_p,\sum b_i=n$，此时的代价为 $\sum\dfrac{b_i(b_i-1)}{2}$。这是一个二次项，由基础的不等式知识可以得到，$b_i$ 一定满足尽量均分，并且极差 $\leq 1$，否则可以调整极差 $>1$ 的一组得到更优的询问次数。此时下一层的代价可以动态规划求出，就是 $f_{p,t-1}$。

换而言之，下一层 $b_i$ 应该满足，有 $n\bmod p$ 个等于 $\lfloor \dfrac{n}{p}\rfloor+1$；有 $p-(n\bmod p)$ 个等于 $\lfloor \dfrac{n}{p}\rfloor$。那么我们可以 $O(1)$ 计算本层所需的代价。

事实上，这是一道提交答案题，我们可以将**本地**找出的最优解决方案直接填进答案文件。但是这里仍然介绍找出最优解的更优复杂度代码。


考虑现在的复杂度是 $O(Tn^2)$，那么考虑到 $p$ 的 $\text{cost}$ 与 $\lfloor\dfrac{n}{p}\rfloor$ 有关，那么我们可以考虑整除分块。对于 $\lfloor\dfrac{n}{p}\rfloor$，考虑使得其值相同的 $p$ 的区间是 $[l,r]$，由基础的整除分块知识，这样的 $[l,r]$ 只有 $O(\sqrt n)$ 段，我们**断言**有用的 $p$ 只有所有的 $l$ 和所有的 $r$。这样可以保证 $\text{cost}$ 取在两个极端上。

事实证明这是对的，因为可以搜出来 $s=1099944$ 的解。我们可以猜测前四次都是两两分组，将 $n$ 降到 $125000$，本地跑出解的复杂度上界是 $O(Tn\sqrt n)$。

**【寻找最优解代码】**

```cpp

ll f[maxn][10],a[maxn];
int lst[maxn][10];
ll dfs(int n,int k){
	if(f[n][k])return f[n][k];
	if(k==1)return a[n];
	vector<int>vec;
	for(int l=1,r=0;l<=n;l=r+1){
		r=n/(n/l);
		if(l>1)vec.pb(l);
		if(l^r)vec.pb(r);
	}
	f[n][k]=infll;
	for(int x:vec){
		if(x==1)continue;
		ll val=0;
		int p=n/x,q=n%x,p1=p+1;
		val+=1ll*q*a[p1];
		val+=1ll*(x-q)*a[p];
		val+=dfs(x,k-1);
		if(val<f[n][k])f[n][k]=val,lst[n][k]=x;
	}return f[n][k];
}
signed main(){
	F(i,1,maxn-3)a[i]=(1ll*i*(i-1))>>1;
	cout<<dfs(1000000,8)<<endl;
	int u=8,n=1000000;
	for(;u>0;--u){
		cout<<u<<' '<<n<<endl;
		n=lst[n][u];
	}
}
```


**【最优解序列】**

```
8 1000000
7 500000
6 250000
5 125000
4 62500
3 20833
2 3472
1 183
```

第二个数代表每次求出的 $p$。

**【答案代码】**


```cpp
// 私は猫です

#include"richest.h"
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define pb push_back
#define mkp make_pair
#define fi first
#define se second
#define inf 1000000000
#define infll 1000000000000000000ll
#define pii pair<int,int>
#define rep(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define per(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define dF(i,a,b) for(int i=(a);i>=(b);i--)
#define cmh(sjy) while(sjy--)
#define lowbit(x) (x&(-x))
#define HH printf("\n")
#define eb emplace_back
#define poly vector<int>
using namespace std;
const int maxn=1000005;
int cnt[maxn];
int getmax(vector<int>vec){
	vector<int>A,B;
	int siz=vec.size();
	if(siz==1)return vec[0];
	F(i,0,siz-2)F(j,i+1,siz-1)A.push_back(vec[i]),B.push_back(vec[j]);
	vector<int>res=ask(A,B);
	for(int i:res)++cnt[i];
	int rt=0;
	for(int i:vec)if(cnt[i]==siz-1)rt=i;
	for(int i:res)--cnt[i];
	return rt;
}
vector<int>qa,qb;
array<int,3>pushquery(vector<int>vec){
	const int siz=vec.size(),l=qa.size();
	F(i,0,siz-2)F(j,i+1,siz-1)qa.push_back(vec[i]),qb.push_back(vec[j]);
	const int r=qa.size()-1;
	return {l,r,siz};
}
vector<int>getnxt(vector<int>vec,int nxt){
	qa.clear(),qb.clear();
	const int n=vec.size();
	vector<int>res;
	const int p=n/nxt,p1=p+1,q=(nxt-n%nxt),q1=n%nxt;
	int c0=0,c1=0,ord=0,st=0;
	vector<int>qu;
	vector<array<int,5>>qwq;
	F(i,0,n-1){
		++ord,qu.push_back(vec[i]);
		if(ord==p&&c0<q){
			array<int,3>tmp=pushquery(qu);
			++c0,ord=0,qwq.push_back({tmp[0],tmp[1],tmp[2],st,i});
			qu.clear();
			st=i+1;
		}
		if(ord==p1&&c1<q1){
			array<int,3>tmp=pushquery(qu);
			++c1,ord=0,qwq.push_back({tmp[0],tmp[1],tmp[2],st,i});
			qu.clear();
			st=i+1;
		}
	}
	vector<int>qres=ask(qa,qb);
	for(auto [l,r,siz,st,ed]:qwq){
		F(i,l,r)++cnt[qres[i]];
		F(i,st,ed)if(cnt[vec[i]]==siz-1)res.push_back(vec[i]);
		F(i,l,r)--cnt[qres[i]];
	}
	return res;
}
int richest(int N, int T, int S){
	vector<int>vec;
	F(i,0,N-1)vec.push_back(i);
	if(N==1000)return getmax(vec);
	vec=getnxt(vec,500000);
	vec=getnxt(vec,250000);
	vec=getnxt(vec,125000);
	vec=getnxt(vec,62500);
	vec=getnxt(vec,20833);
	vec=getnxt(vec,3472);
	vec=getnxt(vec,183);
	return getmax(vec);
}
// g++ grader.cpp richest.cpp -o a -O2 -std=c++14 -static
```

已经在 QOJ 上测试通过。
