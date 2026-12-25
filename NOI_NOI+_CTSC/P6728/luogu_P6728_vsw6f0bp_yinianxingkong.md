完全不一样的解法？

$O(n\log n)$ 做法。

---

首先考虑 $a_i$ 互不相同，想到[超级钢琴](https://www.luogu.com.cn/problem/P2048)。

记 `solve(i,h)` 表示当前子序列以 $i$ 结尾，目前哈希值 $h$。我们希望按照字典序顺序遍历后续所有子序列。

第一步肯定是以 $(i,n]$ 的最小值 $mn$ 开头。加入这个子序列后，由于互不相同，以 $mn$ 开头的子序列一定更优。这一部分就是子问题 `solve(mn,nowh)`。

下一步就是找次小。这一步可以用超级钢琴的 trick：最开始看作区间 $[i,n]$，每次选了最小值后分裂。

在 $k$ 处截断。

每次只会加入 $O(1)$ 个区间，用堆维护复杂度 $O(n\log n)$。

---

$a_i$ 相同一个恶心的点是需要一次性处理多个区间。

思路不变，还是尝试按照字典序查找。只是这次我们将所有 $mn$ 值一样的一口气一起加入。

加入完以后这一部分变成子问题，放进堆里一起处理。

所以记 `solve(q,h)` 表示所有前缀相同的一起放在堆 $q$ 里，当前哈希 $h$ 的答案。

说起来比较抽象，但代码还是很简单的。

::::info[代码]
```cpp
/*
黑黑的天空低垂
亮亮的繁星相随
虫儿飞 虫儿飞
你在思念谁
天上的星星流泪
地上的玫瑰枯萎
冷风吹 冷风吹
只要有你陪
虫儿飞 花儿睡
一双又一对才美
不怕天黑 只怕心碎
不管累不累
也不管东南西北
*/
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
/*
cirno /se /se
furina /se /se
yanami /se /se
yamada /se /se
sayaka /se /se
konata /se /se
蓝仙未未 /se /se 
*/
namespace Fast_io{
	#define IOSIZE 1000000
	char ibuf[IOSIZE],obuf[IOSIZE],*p1=ibuf,*p2=ibuf,*p3=obuf;
	#ifndef Hazuki
	#define getchar() (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?EOF:*p1++)
	#define putchar(x) (p3==obuf+IOSIZE&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
	#endif
	struct Fast_IO{inline~Fast_IO(){fwrite(obuf,p3-obuf,1,stdout);}}Furina;
}using namespace Fast_io;
namespace TYX_YNXK{
	#define il inline
	#define vd void
	#define bl bool
	#define ll long long
	#define ull unsigned ll
	#define db double
	#define ldb long db
	#define pii pair<int,int>
	#define fi first
	#define se second
	#define MP make_pair
	#define pb push_back
	#define N 1000005
	#define INF 0x3f3f3f3f
	#define DEBUG cerr<<"\tfurina begin:\n"
	#define END cerr<<"\tyanami end.\n"
	#define c ch=getchar()
	il unsigned read(){
		unsigned x=0;char c;
		for(;ch<48||ch>57;c);
		for(;ch>47&&ch<58;c)x=(x<<3)+(x<<1)+(ch^48);
		return x;
	}
	il vd write(unsigned x){
		static int st[20],top;top=0;
		do st[++top]=x%10,x/=10;while(x);
		while(top)putchar(st[top--]^48);
	}
	#undef c
	int base,mod;
	il int add(int a,int b){return (a+=b)>=mod&&(a-=mod),a;}
	il vd Add(int&a,int b){(a+=b)>=mod&&(a-=mod);}
	il int del(int a,int b){return (a-=b)<0&&(a+=mod),a;}
	il vd Del(int&a,int b){(a-=b)<0&&(a+=mod);}
	il int qpow(int a,int b){int r=1;for(;b;b>>=1,a=1ll*a*a%mod)if(b&1)r=1ll*r*a%mod;return r;}
	int n,k,a[N],st[20][N];
	il int CMP(int i,int j){return a[i]<=a[j]?i:j;}
	il int RMQ(int l,int r){int D=__lg(r-l+1);return CMP(st[D][l],st[D][r-(1<<D)+1]);}
	struct state{int l,r,d;bl operator<(const state&b)const{return a[d]>a[b.d];}};
	il vd solve(int h,std::priority_queue<state>&q){
		while(!q.empty()&&k){
			std::priority_queue<state>q1;
			state now=q.top();q.pop();
			int mn=a[now.d],nowh=(1ll*h*base+mn)%mod;
			if(now.d!=n)q1.push((state){now.d+1,n,RMQ(now.d+1,n)});
			if(now.l<now.d)q.push((state){now.l,now.d-1,RMQ(now.l,now.d-1)});
			if(now.d<now.r)q.push((state){now.d+1,now.r,RMQ(now.d+1,now.r)});
			--k,write(nowh),putchar('\n');
			while(k&&!q.empty()&&a[q.top().d]==mn){
				state now=q.top();q.pop();
				--k,write(nowh),putchar('\n');
				if(now.d!=n)q1.push((state){now.d+1,n,RMQ(now.d+1,n)});
				if(now.l<now.d)q.push((state){now.l,now.d-1,RMQ(now.l,now.d-1)});
				if(now.d<now.r)q.push((state){now.d+1,now.r,RMQ(now.d+1,now.r)});
			}
			solve(nowh,q1);
		}
	}
	signed main(){
		n=read(),k=read(),base=read(),mod=read();
		for(int i=1;i<=n;i++)a[i]=read();
		for(int i=1;i<=n;i++)st[0][i]=i;
		for(int j=1;(1<<j)<=n;j++)for(int i=1;i+(1<<j)-1<=n;i++)st[j][i]=CMP(st[j-1][i],st[j-1][i+(1<<j-1)]);
		std::priority_queue<state>q;
		q.push((state){1,n,RMQ(1,n)});
		solve(0,q);
		return 0;
	}
}signed main(){
//	freopen("subsequence.in","r",stdin);
//	freopen("subsequence.out","w",stdout);
	TYX_YNXK::main();
	return 0;
}/*
y^2=ax^3+bx+c 椭圆曲线保佑
TL: 2.0s
ML: 512MB
*/
/*
找到前 k 小的子序列，依次输出哈希值。
需要设计一种每次只会加 O(1) 个元素的归并法。

考虑排列。
先找到 1，然后相当于问 1 后面跟 [l,r] 区间内的数。
显然这里会先找到一个点，然后递归。
回来以后 k 还有剩余的话就把区间劈开，继续做。
每层一个堆，但每个堆内元素都可接受所以没问题。

考虑非排列。直接离散化转排列，不然做集贸。
转集贸不能转。相同权值短的优先。
那做集贸啊。
先写个 A。

A 过了。

模拟一下。
当前是 (1,n)。
你会先出一个 mn，然后划分。我们反复划分直到出不了 mn。
此时所有 mn 后面跟元素肯定比其它优。
反正处理完这些 mn 以后接下来是类似的。
处理这些 mn，进入一个新的 solve，所有 mn 后面可以跟某个加入。
还是一口气出完。 
*/
```
::::
