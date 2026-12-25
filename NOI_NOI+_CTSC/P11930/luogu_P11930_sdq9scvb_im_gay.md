好题啊，做完之后对操作分块的理解更深刻了。

首先先概括题意，有 $n$ 个二元组 $(a_i,b_i)$，你有两种操作：

+ 将前缀 $[1,L]$ 的 $b_i$ 加上 $w$；
+ 查询前缀 $[1,L]$ 中 $a_i \ge d$ 的部分的 $\sum b_i$。

设修改次数为 $m$，查询次数为 $z$，根据题意我们需要一个 $\mathcal O(\sqrt{nmz})$ 之类的算法，考虑**操作分块**，将每 $B$ 个**修改操作**分成一块，逐块考虑。

第 $i$ 个块内的查询操作可能受到哪些修改影响呢？显然是 $[1,i)$ 块的修改，以及第 $i$ 个块内的修改，分成两部分考虑（贡献独立）。

对于 $[1,i)$ 块的修改，由于每个修改操作实际上是前缀累加，考虑构建差分数组，这样可以做到 $\mathcal O(1)$ 修改，但是对于每个块需要 $\mathcal O(n)$ 重构出 $b_i'$，所以这部分复杂度 $\mathcal O(\dfrac{nm}{B}+m)$。

现在我们有了 $(a_i,b_i')$，考虑如何回答询问。我们的询问实际上是一个二维数点，所有 $i \le L \land a_i \ge d$ 的点的 $b_i$ 和 $^\dagger$。

对于块内的修改，考虑总共构成 $zB$ 次贡献，即 $[1,p_i]$ 前缀加上 $q_i$ 的修改，对于 $[1,x_i]$ 前缀查询 $a \ge y_i$ 的查询，贡献为 $q_i \times \sum\limits_{j=1}^{\min(x_i,p_i)} [a_j \ge y_i]$，本质上也是问一段前缀 $[1,L]$ 有多少 $a_i \ge d$，发现这个和上述规约到了同一个问题 $^\dagger$。

---

$^\dagger$：现在考虑这种二维数点问题是如何平衡复杂度的。

+ 共 $\mathcal O(\dfrac{nm}{B})$ 次修改，$\mathcal O(z)$ 次查询；
+ 共 $\mathcal O(zB)$ 次查询。

先考虑第一类问题，我们把所有的查询操作按照 $L$ 排序扫描线。对于当前 $L$，把所有 $\le L$ 的点都放进容器 $c$ 中，容器的下标是 $a_i$，令 $c_{a_i} \gets c_{a_i}+b_i$ 这类。我们每回要查一下 $\sum\limits_{x \ge d}c_x$ 这样的东西，三层分块平衡一下。

> 其实这里的排序可以直接把查询挂到对应的 $L$ 上，就不用带 $\log$ 的做法了。

具体地，由于 $\max(a_i) \le 10^6$，我们令 $T=100$ 建立三层分块，大块 $10^4$ 长度，小块 $10^2$ 长度。维护大、小块内部实时和即可，修改复杂度 $\mathcal O(1)$，查询复杂度 $\mathcal O(T)$。

再考虑第二类问题，还是把查询按照 $L$ 排序扫描线，但修改是令 $c_{a_i} \gets c_{a_i}+1$ 这类。我们每回要查一下 $\sum\limits_{x \ge d}c_x$ 这样的东西。

模仿上述做法，但是块内维护前后缀和，这样修改复杂度 $\mathcal O(T)$ 但是查询复杂度 $\mathcal O(1)$。

我们得到最终复杂度是 $\mathcal O(\dfrac{nm}{B} + zB + nT + zT)$ 的东西，平衡一下取 $B = \sqrt{\dfrac{nm}{z}}$ 得到复杂度 $\mathcal O(\sqrt{nmz}+(n+z)T)$，其中 $T=100$。这个复杂度由于利用了题目约束，比朴素暴力 $\mathcal O(n \sqrt n)$ 云云要更优。

代码贴一个中规中矩的常数。进一步优化可以考虑指令集，或者干脆重构。

```cpp
#include<bits/stdc++.h>
#define b1(x) ((x-1)/10000+1)
#define b2(x) ((x-1)/100+1)
#define fi first
#define se second
#define si static inline
using namespace std;
typedef pair<int,int> PII;
typedef long long ll;

namespace FastIO{
	#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<25,stdin),p1==p2)?EOF:*p1++)
	char*p1,*p2,buf[1<<25],ob[1<<25];
	int op,s[20];
	si void read(int&x){
		char c=gc();
		while(c<48)c=gc();
		while(c>=48){
			x=x*10+(c-'0');
			c=gc();
		}
	}
	si void write(ll x){
		int t=0;
		if(!x)s[++t]=0;
		while(x){s[++t]=x%10;x/=10;}
		while(t)ob[op++]=s[t--]^48;
		ob[op++]='\n';
	}
	si void Flush(){fwrite(ob,1,op,stdout);}
}
using namespace FastIO;

const int N=1e6+5;
int n,m,z,B,a[N],idm[N],idq[N];
ll ans[N],dif[N],c1[105],c2[10005],c3[N];
int d1[105],d2[10005],d3[N];
PII mod[N],que[N];

struct query{int d,id,w;};
vector<query>vec2[N];
int hd1[N];
struct Node1{int d,id,nxt;}E1[1000005];

si void modify(int x,ll val){
	c1[b1(x)]+=val;
	c2[b2(x)]+=val;
	c3[x]+=val;
}

si ll gets(int x){
	int B1=b1(x),B2=b2(x);
	ll res=0;
	for(int i=100;i>B1;--i)res+=c1[i];B1*=100;
	for(int i=B2+1;i<=B1;++i)res+=c2[i];B2*=100;
	for(int i=x;i<=B2;++i)res+=c3[i];
	return res;
}

si void modify2(int x){
	int B1=b1(x), B2=b2(x);
	for(int y=B1;y>0;--y)d1[y]++;
	B1=(B1-1)*100;
	for(int y=B2;y>B1;--y)d2[y]++;
	B2=(B2-1)*100;
	for(int y=x;y>B2;--y)d3[y]++;
}

si int gets2(int x){
	return d3[x]+(b2(x)%100==0?0:d2[b2(x)+1])+d1[b1(x)+1];
}

int main(){
	read(n), read(m), read(z);
	B=max(1,(int)sqrt((long double)n*m/z));
	for(int i=1;i<=n;i++)read(a[i]);
	int lM=0,lZ=0,cM=0,cZ=0,lst=1;
	for(int i=1,x; i<=m+z; i++){
		x=0;read(x);
		if(x==1)cM++,read(mod[cM].fi),read(mod[cM].se),idm[cM]=i;
		else cZ++,read(que[cZ].fi),read(que[cZ].se),idq[cZ]=i;
		if(i<m+z&&cM-lM<=B)continue;
		if(i<m+z)cM--; 
		while(lst<=lM){
			dif[1]+=mod[lst].se;
			dif[mod[lst].fi+1]-=mod[lst].se;
			lst++;
		}
		int t1=0;
		for(int j=cZ;j>lZ;j--){
			E1[++t1]={que[j].se,j,hd1[que[j].fi]};
			hd1[que[j].fi]=t1;
		}
		ll p=0;
		for(int o=1;o<=n;o++){
			p+=dif[o];modify(a[o],p);
			for(int e=hd1[o];e;e=E1[e].nxt)
				ans[E1[e].id]+=gets(E1[e].d);
		}
		p=0;
		for(int o=1;o<=n;o++){p+=dif[o];modify(a[o],-p);}
		for(int j=cZ;j>lZ;j--){
			hd1[que[j].fi]=0;
			for(int k=lM+1;k<=cM;k++){
				if(idq[j]<idm[k]) break;
				vec2[min(que[j].fi,mod[k].fi)].push_back({que[j].se,j,mod[k].se});
			}
		}
		lM=cM, lZ=cZ; cM++;
	}
	for(int o=1;o<=n;o++){
		modify2(a[o]);
		for(query j:vec2[o])
			ans[j.id]+=(ll)j.w*gets2(j.d);
	}
	for(int i=1;i<=z;i++)write(ans[i]);Flush();
}
```
