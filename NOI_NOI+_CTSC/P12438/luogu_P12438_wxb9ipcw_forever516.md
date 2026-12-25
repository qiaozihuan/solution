# 题意
题目简单清晰，不再赘述。

# 暴力
先考虑暴力，发现比较显然的一个事情：从左往右维护前缀最大和从右往左维护后缀最大，对于当前元素，它的蓄水量就是前后缀中的较小者减去当前元素的高，那么暴力思路就非常显然了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
const int N=2e5+10;
int n,q,a[N],lm[N],rm[N],ans=0;
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>q;
	F(i,1,n)cin>>a[i],lm[i]=max(lm[i-1],a[i]);
	DF(i,n,1)rm[i]=max(rm[i+1],a[i]);
	F(i,1,n)ans+=(min(lm[i],rm[i])-a[i]);
	cout<<ans<<"\n";
	for(int l,r;q--;){
		cin>>l>>r;ans=0;
		F(i,l,r)a[i]++;
		F(i,1,n)lm[i]=max(lm[i-1],a[i]);
		DF(i,n,1)rm[i]=max(rm[i+1],a[i]);
		F(i,1,n)ans+=(min(lm[i],rm[i])-a[i]);
		cout<<ans<<"\n";
	}
	return 0;
}
```
# 正解
这个思路肯定是对的，问题是怎么优化求解过程。

先对式子变换一下：设前缀最大为
$P_i$，后缀最大为
$Q_i$，则总积水为
$W=\sum_{i=1}^n(\min(P_i,Q_i))$。

发现
$a+b=\min(a,b)+\max(a,b)$，带入上面关于总积水的式子，就会变成
$W=\sum_{i=1}^nP_i+ \sum_{i=1}^nQ_i-n \cdot \max(P_i,Q_i)$。

现在只需要维护四个量了。

发现需要高效维护区间最大值以及最大值之和，且支持修改，考虑数据结构线段树。

开两颗线段树，一颗维护前缀最大值之和，另一颗维护后缀最大值之和，然后套上面的式子用线段树高效维护即可。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
const int N=2e5+10;
struct segtree{
	struct node{
		int sp,av,mx;//sp:∑_{i in [L,R]} P_i（P_i=前缀最高）；mx: 区间max；av: 区加tag
		void add(int v,int l){
			sp+=v*l,av+=v,mx+=v;
		}
	}t[N<<2];
	inline void pd(int p,int l,int r){
		int ls=p<<1,rs=p<<1|1,m=(l+r)>>1;
		int&a=t[p].av;
		if(a)t[ls].add(a,m-l+1),t[rs].add(a,r-m),a=0;
	}
	int up(int p,int l,int r,int pm){
		if(l==r)return max(t[p].sp,pm);
		pd(p,l,r);
		int ls=p<<1,rs=p<<1|1,m=(l+r)>>1;
		return t[ls].mx<=pm?pm*(m-l+1)+up(rs,m+1,r,pm):t[p].sp-t[ls].sp+up(ls,l,m,pm);
	}
	void add(int p,int l,int r,int ql,int qr,int v){
		int m=(l+r)>>1,ls=p<<1,rs=p<<1|1;
		node&x=t[p],&lx=t[ls],&rx=t[rs];
		if(ql<=l&&r<=qr)return x.add(v,r-l+1);
		pd(p,l,r);
		if(ql<=m)add(ls,l,m,ql,qr,v);
		if(qr>m)add(rs,m+1,r,ql,qr,v);
		x.mx=max(lx.mx,rx.mx),x.sp=lx.sp+up(rs,m+1,r,lx.mx);
	}
}p,q;
int n,qu,s=0;
int r(int x){return n-x+1;}
void out(){cout<<p.t[1].sp+q.t[1].sp-p.t[1].mx*n-s<<"\n";}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>qu;
	vector<int>a(n+1);
	F(i,1,n)cin>>a[i],s+=a[i];
	F(i,1,n)p.add(1,1,n,i,i,a[i]),q.add(1,1,n,i,i,a[r(i)]);
	out();
	for(int ql,qr;qu--;){
		cin>>ql>>qr;
		p.add(1,1,n,ql,qr,1),q.add(1,1,n,r(qr),r(ql),1);s+=qr-ql+1;
		out();
	}
	return 0;
}
```
