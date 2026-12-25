### Problem  
[传送门](https://www.luogu.com.cn/problem/P4559)

给定一个数组，与 $m$ 次询问，每次询问给定三个数 $l,r,k$，求将原数组区间 $[l,r]$ 任意排序后，最小化以下式子的值。
$$
\sum_{i=l}^{r}|a_i-(k+i-l)|
$$  
### solution  
虽然样例描述的不好，但是我们大胆猜测：将区间升序排序后即为最优答案。  
### proof
假设原数组区间 $[l,r]$ 排序后的数组为 $a_l,a_{l+1},\dots,a_r$ 满足 $\forall i<j,a_i<a_j$。假设将 $a_x,a_y$ 交换后存在更优解，不妨设 $x<y$ 即  
$$
|a_x-(k+x-l)|+|a_y-(k+y-l)|>|a_x-(k+y-l)|+|a_y-(k+x-l)|
$$
由不等式 $p<q,r<s$ 可推出 $|p-r|+|q-s|\le|p-s|+|q-r|$。  
而 $a_x<a_y,k+x-l<k+y-l$，所以 $|a_x-(k+x-l)|+|a_y-(k+y-l)|\le|a_x-(k+y-l)|+|a_y-(k+x-l)|$，矛盾。  
因此，不存在更优解。  
但这样时间复杂度只有 $O(nm\log n)$，只有 $40pts$。
### optimization
发现答案可以分两部分计算：$a_x<k+x-l$ 的，$a_x\ge k+x-l$ 的，需要找到中间点 $p$。  
考虑用权值主席树维护两个值：值域中值的个数，值域中值的和。  
每次二分一个 $mid$，若数组 $a_l$ 到 $a_r$ 中位于值域区间 $[1,mid]$ 的数的个数大于 $mid-k+1$，即区间 $[k,k+r-l]$ 与 $[1,mid]$ 的交集元素个数，就向右二分，否则向左二分。  
求出 $p$ 后，计算数组 $a_l$ 到 $a_r$ 中位于值域区间 $[1,p]$ 的数的值，位于值域区间 $[p+1,10^6]$ 的数的值，以及区间 $[k,k+r-l]$ 中位于值域区间 $[1,p]$ 的数的值，位于值域区间 $[p+1,2\times 10^6]$ 的数的值（注意：虽然题目给了 $k\le 10^6$，但不保证 $k+r-l\le 10^6$，所以值域应开到 $[0,2\times10^6]$，若开 $[1,2\times10^6]$ 会 `WA10pts`，若开 $[0,10^6]$ 会 `WA40pts`，~~调了一个小时，总是输出负数，警示后人~~）。
### code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define int ll
#define pint pair<int,int>
#define f first
#define s second
#define mp make_pair
inline ll read(){
	ll x=0;
	short f=1;
	char c=getchar();
	while(c>57||c<48){
		if(c==45) f=-1;
		c=getchar();
	}
	while(c<58&&c>47){
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}
inline void write(ll x){
	if(x>>63) putchar(45),x=~x+1;
	if(9-x>>63) write(x/10);
	putchar(x%10|48);
}
int n=read(),m=read();
int rt[500005];
int ls[25000007],rs[25000007],val[25000007],cnt[25000007],idx;
#define mid (l+r>>1)
int build(int l,int r){
	int id=++idx;
	if(l==r){
		return id;
	}
	ls[id]=build(l,mid);
	rs[id]=build(mid+1,r);
	return id;
}
int add(int pre,int l,int r,int p){
	int id=++idx;
	ls[id]=ls[pre];
	rs[id]=rs[pre];
	val[id]=val[pre]+p;
	cnt[id]=cnt[pre]+1;
	if(l==r) return id;
	if(p<=mid) ls[id]=add(ls[id],l,mid,p);
	else rs[id]=add(rs[id],mid+1,r,p);
	return id;
}
int sum(int id,int l,int r,int ql,int qr){//求主席树rt[x]=id(即a[1]~a[x])中值域位于[ql,qr]中的值
	if(l>qr||r<ql) return 0;
	if(ql<=l&&r<=qr) return val[id];
	else return sum(ls[id],l,mid,ql,qr)+sum(rs[id],mid+1,r,ql,qr);
}
int qfs(int f,int b,int l,int r,int ql,int qr,int nowv=0){//求中间点
	if(l==r) return l;
	int v=cnt[ls[b]]-cnt[ls[f]]+nowv;
	int qv=mid-ql+1;
	if(v<=qv){
		return qfs(ls[f],ls[b],l,mid,ql,qr,nowv);
	}
	else return qfs(rs[f],rs[b],mid+1,r,ql,qr,v);
}
signed main(){
	rt[0]=build(0,2e6+1);//习惯建一颗空树，当然你也可以不建。
	for(int i=1;i<=n;i++){
		rt[i]=add(rt[i-1],0,2e6+1,read());
//		printf("%d:%d\n",cnt[rt[i]],val[rt[i]]);
	}
	for(int i=1;i<=m;i++){
		int vl=read(),vr=read(),ql=read(),qr=ql+vr-vl;
		int p=qfs(rt[vl-1],rt[vr],0,2e6+1,ql,qr);
		int sf=sum(rt[vr],0,2e6+1,0,p)-sum(rt[vl-1],0,2e6+1,0,p),sb=sum(rt[vr],0,2e6+1,p+1,2e6+1)-sum(rt[vl-1],0,2e6+1,p+1,2e6+1);
		int sqf=(ql+p)*(p-ql+1)/2,sqb=(qr+p+1)*abs(qr-p)/2;//O(1)等差数列公式
//		printf("%d~%d %d~%d !%d |%d-%d| + |%d-%d| \n",vl,vr,ql,qr,p,sf,sqf,sb,sqb);
		int fv=sqf-sf+sb-sqb;
		write(fv),putchar(10);
	}
}
```
