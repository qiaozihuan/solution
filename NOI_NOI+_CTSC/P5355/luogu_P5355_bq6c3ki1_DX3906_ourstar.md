可能是现存最水 Ynoi？

## 思路

询问可以离线且不带修，于是想到莫队。

考虑莫队内部维护什么。发现询问本质上都针对询问区间内数的出现情况，于是想到维护一个 $01$ 串 $f$，其中 $f_x$ 表示 $x$ 在当前区间中是否出现过。$f$ 的维护是不难的。

### 操作 $1,2$

先考虑操作 $2$ 的暴力。我们维护两个指针 $L,R$ 来枚举是哪两个数和为 $x$，初始时 $L=0,R=x$，每轮令 $L\leftarrow L+1,R\leftarrow R-1$ 即可（比较像坐跷跷板）。如果整个过程中某一次的 $L,R$ 满足 $f_L$ 和 $f_R$ 均为真，那么询问的答案为真；否则为假。

~~数据水，把这个暴力放过去了。~~ 我们要访问一个 $01$ 串中连续的一段，因此想到用 `bitset` 优化。每次询问相当于是把 $f$ 的长为 $x$ 的前缀拿出来，左右翻转后和自身按位与起来，再看得到的 `bitset` 里有没有 $1$。

取出前缀是容易的，移位即可，考虑如何翻转。可以在维护 $f$ 的同时维护一个 $f^{\prime}$，使得 $f^{\prime}$ 和 $f$ 左右对称，这样取 $f^{\prime}$ 的一个后缀相当于取了 $f$ 的一个被翻转过的前缀，也就实现了翻转。于是单次操作 $2$ 的复杂度就为 $O(\frac{n}{w})$。

操作 $1$ 同理，暴力做法是初始时令 $L=0,R=x$，每轮令 $L\leftarrow L+1,R\leftarrow R+1$，用 `bitset` 优化就是取 $f$ 的长为 $V-x$ 的后缀，再和等长的前缀再与起来。复杂度同样为 $O(\frac{n}{w})$。

### 操作 $3$

发现一个重要性质：**任意正整数 $x$ 的最小因子不超过 $O(\sqrt x)$。** 

借助这个性质，我们可以枚举 $x$ 的不超过 $\sqrt x$ 的因子 $v$，然后判断 $f_v$ 与 $f_{x/v}$ 是否同时为真。这一操作的复杂度为 $O(\sqrt n)$。

至此，[P3674](https://www.luogu.com.cn/problem/P3674) 的所有操作就讲完了。~~快去水经验。~~

### 操作 $4$

看到除法，自然联想到根号分治。

设阈值 $B=\sqrt V$，对于 $x\ge B$ 和 $x<B$ 分别考虑。

若 $x\ge B$，则 $\frac{V}{x}\le B$；因此我们可以枚举 $v\in[1,\lfloor\frac{V}{x}\rfloor]$，然后判断 $f_v$ 与 $f_{x\cdot v}$ 是否同时为真。这样的复杂度为 $O(\sqrt n)$。

若 $x<B$，似乎不太好直接在莫队的框架里考虑。所以我们把这部分询问单独拎出来。此时本质不同的 $x$ 至多有 $O(B)$ 种，所以我们将 $x$ 相同的询问划进同一组；对于每一组，以 $O(n)$ 以内的代价求解。

对于同一组的询问，维护数组 $\operatorname{lst}$ 和 $\operatorname{res}$，其中 $\operatorname{lst}_{v,i}$ 表示前缀 $i$ 中，$v$ 最后一次出现的位置；$\operatorname{res}_i$ 表示前缀 $i$ 中能够形成匹配的若干对数中，最靠右的左侧位置。若不存在，则两者值为 $0$。

::::info[形式化地]

$$
\begin{align*}
\operatorname{lst}_{i,v}&=\max\limits_{j=1}^i[a_j=v]j\\
\operatorname{res}_i&=\max\limits_{j\le k\le i}\Big[(a_j\cdot x=a_k)\lor (a_k\cdot x=a_j)\Big]j\\
&=\max\Big\{ \operatorname{res}_{i-1},[a_i\cdot x\le V]\operatorname{lst}_{i,a_i\cdot x},[x\mid a_i]\operatorname{lst}_{i,a_i/x}\Big\}
\end{align*}
$$

::::

按照上面的式子，$\operatorname{lst}$ 和 $\operatorname{res}$ 都不难维护；对 $[l,r]$ 的询问的答案即为 $l\le \operatorname{res}_r$。

注意 $\operatorname{lst}$ 实际上可以开成一维的（因为 $\operatorname{lst}_{v,i}$ 只在求 $\operatorname{res}_i$ 时产生一次贡献），对于每个前缀 $i$ 动态维护即可。

对于每组询问，我们扫了一遍整个序列，因此复杂度为 $O(n)$；一共有 $O(B)$（也就是 $O(\sqrt n)$）组，因此这部分询问的总复杂度为 $O(n\sqrt n)$。

于是本题做完了。时间 $O(n\sqrt n+\frac{n^2}{w})$，空间线性。

## 代码

::::info[点击展开]
```
#include<iostream>
#include<bitset>
#include<cmath>
#include<cstring>
#include<vector>
#include<algorithm>
//#pragma target("avx512f")
using namespace std;

const int N=1e5+5;
const int M=320;

int n,m;

int a[N];

namespace OIfast{
	
	char buf[1<<21],*p1,*p2,buffer[1<<21];
	#define getchar()(p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?0:*p1++)
	#define gc getchar()
	
	inline int read(){
		int n(0);static char c(gc);
		while(!isdigit(c))c=gc;
		while(isdigit(c))n=(n<<3)+(n<<1)+(c^48),c=gc;
		return n;
	}
	
}using namespace OIfast;


namespace MD{
	
	#define qid qu[i].id
	#define ql qu[i].l
	#define qr qu[i].r
	#define qid qu[i].id
	#define qx qu[i].x
	#define qop qu[i].op
	
	const int B=320;
	const int V=1e5;
	int tot;
	
	int L[M],R[M];
	short loc[N];
	int res[N],lst[N];
	vector<int>vec[N],v;
	bool used[N];
	
	inline void getmx(int &a,int b){
		return a=(a>b?a:b),void();
	}
	
	inline void init(){
		tot=ceil((1.0*n)/(1.0*B));
		for(int i=1;i<=tot;++i){
			L[i]=R[i-1]+1,R[i]=min(n,L[i]+B-1);
			for(int j=L[i];j<=R[i];++j)loc[j]=i;
		}
		return ;
	}
	
	struct query{
	
		int id,op,l,r,x;
		
		friend bool operator <(const query a,const query b){
			if(loc[a.l]^loc[b.l])return a.l<b.l;
			return(loc[a.l]&1)?(a.r<b.r):(a.r>b.r);
		}
		
	}qu[N];
	
	bitset<N>vis,vis_;
	int cnt[N];
	bool ans[N];
	
	inline void add(int val){
		return ++cnt[val],vis[val]=1,vis_[V-val]=1,void();
	}
	
	inline void del(int val){
		if(!--cnt[val])vis[val]=vis_[V-val]=0;
		return ;
	}
	
}using namespace MD;

signed main(){
//	freopen("in.txt","r",stdin),freopen("out.txt","w",stdout);
	n=read(),m=read();
	for(int i=1;i<=n;++i)a[i]=read();
	init();
	for(int i=1;i<=m;++i)qid=i,qop=read(),ql=read(),qr=read(),qx=read();
	sort(qu+1,qu+m+1);
	int l=1,r=0;
	for(int i=1;i<=m;++i){
		while(l>ql)add(a[--l]);
		while(r<qr)add(a[++r]);
		while(l<ql)del(a[l++]);
		while(r>qr)del(a[r--]);
		if(1==2)puts("wow");
		else if(qop==1)ans[qid]=((vis<<qx)&vis).any();
		else if(qop==2)ans[qid]=((vis<<(V-qx))&vis_).any();
		else if(qop==3){
			if(!qx){ans[qid]=vis[0];continue ;}
			for(int x=1;x<330;++x){if((!(qx%x))&&vis[x]&&vis[qx/x]){ans[qid]=1;break ;}}
		}else if(qop==4){
			if(qx>=B){for(int j=1;1LL*j*qx<=V;++j)if(vis[j*qx]&&vis[j]){ans[qid]=1;break ;}}
			else{
				if(!qx){ans[qid]=0;continue ;}
				vec[qx].push_back(i);
				if(!used[qx])used[qx]=1,v.push_back(qx);
			}
		}
	}
	for(auto x:v){
		memset(lst,-1,sizeof lst);
		memset(res,-1,sizeof res);
		int maxL=-1;
		for(int i=1;i<=n;++i){
			lst[a[i]]=i;
			if(a[i]*x<=V)getmx(maxL,lst[a[i]*x]);
			if(!(a[i]%x))getmx(maxL,lst[a[i]/x]);
			res[i]=maxL;
		}
		for(auto i:vec[x])ans[qid]=(ql<=res[qr]);
	}
	for(int i=1;i<=m;++i)printf(ans[i]?"yuno\n":"yumi\n");
	return 0;
}

```
::::
