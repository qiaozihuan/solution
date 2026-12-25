目前洛谷最优解（$2023.8.20$）。

我感觉是常数小的写法导致的。

首先我们肯定希望只关注这条鱼吃若干轮小鱼后吃到比当初的自己大的鱼这个过程，因为这样只需要 $\log$ 轮即可。

所以我们考虑每次求出再吃多少条鱼就可以达到下一个目标（这个目标可以是吃到比自己大的鱼或者达到真正的目标）。

那么贪心的想，在达到这个目标前只能吃比自己小的连续一段鱼，如果比自己小的全吃了也达不到就寄。

但是你发现已经吃过的区间不能再吃了。

所以我们每次在线段树上 `query` 的同时把 `query` 到的区间顺便清空。

（对于多条鱼重合在一个节点的情况，我们需要吃一部分，特判一下。）

注意线段树上二分时如果要取一整段，不能直接把答案加上一整段后递归另一边，还是要装模作样的递归一下这一边（虽然递归一层就会返回），目的是把清空操作执行掉。

注意我们的 `query` 是独立的，所以我们下次 `query` 的时候还得还原回来。

直接采用简洁的时间戳写法，对清空的节点打一个时间戳标记，下次递归过来如果时间戳显示不是本轮清空的就把该节点还原，注意 `pushup()` 需要用到儿子的正确值，所以到一个点的时候要检查时间戳，`pushup()` 的时候也要检查儿子的时间戳。

然后我们还要实现求最近的比 $x$ 大的一条鱼，需要维护每个节点的 $\max$（注意不止需要 $size$）然后线段树上二分。

为什么清空一个节点不需要递归下传懒标记把子节点也清空呢？

因为询问是越来越往右的，即询问的区间总包含上一段询问区间。

Code：
```cpp
#include<bits/stdc++.h>
#define F(i,a,b) for(int i(a),i##end(b);i<=i##end;i++)
#define gc getchar
#define l(x) (x<<1)
#define r(x) (x<<1|1)
#define mid (L+R>>1)
#define fd(x) (lower_bound(V+1,V+vnt+1,x)-V)
using namespace std;using ll=long long;
ll read() {
	ll s=0;char c=gc(),w=0;
	while(c<'0'||c>'9') w|=c=='-',c=gc();
	while(c>='0'&&c<='9') s=s*10+(c^48),c=gc();
	return w?-s:s;
} const int N=4e5+5,C=N<<2;
int n,vnt,q,op[N],t[C],T,re;
ll V[N],c1[C],s1[C],mx[C],c[C],s[C],w[N],u[N],v[N];
void reb(int d) {if(t[d]^T) t[d]=T,c1[d]=c[d],s1[d]=s[d];}
void up(int d) {reb(l(d));reb(r(d));c1[d]=c1[l(d)]+c1[r(d)];s1[d]=s1[l(d)]+s1[r(d)];}
void clr(int d) {t[d]=T;c1[d]=s1[d]=0;}
void ins(int x,int b,int L=1,int R=vnt,int d=1) {
	c[d]+=b,s[d]+=b*V[x];if(L==R) return mx[d]=c[d]?V[L]:0,void();
	x<=mid?ins(x,b,L,mid,l(d)):ins(x,b,mid+1,R,r(d));mx[d]=max(mx[l(d)],mx[r(d)]); 
}
ll upd(int r,ll ned,int L=1,int R=vnt,int d=1) {
	ll res=0;reb(d);if(R<=r&&s1[d]<=ned) return res=s1[d],re+=c1[d],clr(d),res;
	if(L==R) return re+=(res=(ned+V[L]-1)/V[L]),c1[d]-=res,s1[d]-=res*V[L],res*V[L];
	if(r<mid+1) return res=upd(r,ned,L,mid,l(d)),reb(r(d)),up(d),res;
	return (res=upd(r,ned,mid+1,R,r(d)))<ned&&(res+=upd(r,ned-res,L,mid,l(d))),up(d),res;
}
int qr(ll x,int L=1,int R=vnt,int d=1) {
	if(L==R) return mx[d]>=x?L:vnt+1;
	return mx[l(d)]>=x?qr(x,L,mid,l(d)):qr(x,mid+1,R,r(d));
}
int main() {
	n=read();
	F(i,1,n) V[++vnt]=w[i]=read();
	F(i,1,q=read()) {
		op[i]=read();
		if(op[i]==1) u[i]=read(),v[i]=read();
		else V[++vnt]=u[i]=read();
	} sort(V+1,V+vnt+1);vnt=unique(V+1,V+vnt+1)-V-1;
	F(i,1,n) ins(fd(w[i]),1);
	F(i,1,q) {
		if(op[i]==1) {
			re=0;++T;ll k,ned,num;while(u[i]<v[i]&&(k=qr(u[i]))>1) {
				u[i]+=(num=upd(k-1,ned=min(v[i]-u[i],k<=vnt?V[k]-u[i]+1:(ll)1e18)));
				if(num<ned) break;
			} printf("%d\n",u[i]>=v[i]?re:-1);
		} else if(op[i]==2) ins(fd(u[i]),1);
		else ins(fd(u[i]),-1);
	}
	return 0;
} 
```
