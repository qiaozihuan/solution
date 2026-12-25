「我也好想和你一起去往远方啊。」

---

当两个题做。

下文中 $w=32$。

- $T=1$

  设 $x$ 的最高位是 $i$，那么方案一定是保证答案的第 $i$ 位为 $1$，即所有第 $i$ 位为 $0$ 的数都异或，而第 $i$ 位为 $1$ 的数不异或。

  于是离线下来处理最高位相同的 $x$。把第 $i$ 位为 $0$ 和第 $i$ 位为 $1$ 的数分开，那么我们需要做的是维护后者的区间与和，前者的区间每一个数异或一个相同的数再计算与和。

    后面这个东西，按位去考虑每一位的答案。什么时候答案的这一位是 $1$？如果所有数这一位上都是 $1$，那么 $x$ 的这一位需要是 $0$；如果所有数这一位上都是 $0$，那么 $x$ 的这一位需要是 $1$。那么也能简单的维护出来，具体见代码。

  时间复杂度是 $O(nw + q\log{n})$，空间线性。


-   $T=2$

     自己并没有看出来怎么做，堂飞了。

    只要考虑 $x$ 上为 $1$ 的这些位，设有 $k$ 位。对于一个数，异或还是不异或，取 $1$ 的位会完全相反，那么两种方案里有一种 $1$ 的个数至少是 $\lceil \frac{k}{2} \rceil $。于是你每有一个数，就可以把目前还没取 $1$ 的位的个数减半。顶多只需要 $\log k$ 个数，所有位就都能取 $1$。

    也就是说区间长度超过 $\log w$ 就直接计算区间或和或上 $x$，区间长度小于 $\log w$ 就直接暴力。

    时间复杂度是 $O(q\log{n})$ 或 $O(qw)$，空间线性。


::::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
inline long long read(){
	long long x=0;char ch=getchar();
	for(;ch<'0'||ch>'9';ch=getchar());
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<3)+(x<<1)+(ch^48);
	return x;
}

#define ui unsigned int

int T;
int n,q;
unsigned long long ans=0;
const int w=31;
const ui b=(1ll<<32)-1;

namespace sub1{
	struct node{
		ui x;int id;
		bool operator < (const node &x)const{
			return id<x.id;
		}
		
	}a[500010];
	vector<node> s0,s1;
	struct SGT{
		ui s[2000010];
		inline int ls(int x){return (x<<1);}
		inline int rs(int x){return (x<<1)|1;}
		inline void pushup(int x){s[x]=s[ls(x)]&s[rs(x)];}
		inline void build(int x,int l,int r){
			if(l==r){
				s[x]=s1[l-1].x;
				return ;
			}
			int mid=(l+r)>>1;
			build(ls(x),l,mid),build(rs(x),mid+1,r);
			pushup(x);
		}
		inline void build1(int x,int l,int r){
			if(l==r){
				s[x]=s0[l-1].x;
				return ;
			}
			int mid=(l+r)>>1;
			build1(ls(x),l,mid),build1(rs(x),mid+1,r);
			pushup(x);
		}
		inline void build2(int x,int l,int r){
			if(l==r){
				s[x]=s0[l-1].x^b;
				return ;
			}
			int mid=(l+r)>>1;
			build2(ls(x),l,mid),build2(rs(x),mid+1,r);
			pushup(x);
		}
		
		inline ui qry(int x,int l,int r,int ql,int qr){
			if(ql<=l&&r<=qr)return s[x];
			int mid=(l+r)>>1;
			if(mid>=ql&&mid<qr)return qry(ls(x),l,mid,ql,qr)&qry(rs(x),mid+1,r,ql,qr);
			else if(mid>=ql)return qry(ls(x),l,mid,ql,qr);
			else return qry(rs(x),mid+1,r,ql,qr);
		}
	}T1,T2,T3;
	ui s[500010];
	vector<int> Q[40];
	int ql[500010],qr[500010];
	void main(){
		for(int i=1;i<=n;i++)a[i].x=read(),a[i].id=i,s0.push_back(a[i]);
		
		for(int i=1;i<=q;i++)
			ql[i]=read(),qr[i]=read(),s[i]=read(),Q[__lg(s[i])].push_back(i);
		
		for(int i=w;i>=0;i--){
			s1.clear(),s0.clear();
			for(int j=1;j<=n;j++){
				if((a[j].x>>i)&1)s1.push_back(a[j]);
				else s0.push_back(a[j]);
			}
			
			int l0=s0.size(),l1=s1.size();
			
			if(l1)T1.build(1,1,l1);
			if(l0)T2.build1(1,1,l0),T3.build2(1,1,l0);
			for(int j=0;j<Q[i].size();j++){
				int id=Q[i][j],l=ql[id],r=qr[id];ui x=s[id];
				int f0l=lower_bound(s0.begin(),s0.end(),(node){0,l})-s0.begin()+1,
					f0r=upper_bound(s0.begin(),s0.end(),(node){0,r})-s0.begin(),
					f1l=lower_bound(s1.begin(),s1.end(),(node){0,l})-s1.begin()+1,
					f1r=upper_bound(s1.begin(),s1.end(),(node){0,r})-s1.begin();
				ui as=b;
				if(f1l<=f1r)as=T1.qry(1,1,l1,f1l,f1r);
				if(f0l<=f0r){
					ui k=(T2.qry(1,1,l0,f0l,f0r)&(x^b))|(T3.qry(1,1,l0,f0l,f0r)&x);
					as&=k;
				}
				ans+=(unsigned long long)id*as;
			}
		}
	}
	
	
}

const int B=5;

namespace sub2{
	ui a[500010];
	struct SGT1{
		ui s[2000010];
		inline int ls(int x){return (x<<1);}
		inline int rs(int x){return (x<<1)|1;}
		inline void pushup(int x){s[x]=s[ls(x)]|s[rs(x)];}
		inline void build(int x,int l,int r){
			if(l==r){
				s[x]=a[l];
				return ;
			}
			int mid=(l+r)>>1;
			build(ls(x),l,mid),build(rs(x),mid+1,r);
			pushup(x);
		}
		inline ui qry(int x,int l,int r,int ql,int qr){
			if(ql<=l&&r<=qr)return s[x];
			int mid=(l+r)>>1;
			if(mid>=ql&&mid<qr)return qry(ls(x),l,mid,ql,qr)|qry(rs(x),mid+1,r,ql,qr);
			else if(mid>=ql)return qry(ls(x),l,mid,ql,qr);
			else return qry(rs(x),mid+1,r,ql,qr);
		}
	}T;
	
	ui mx=0;
	ui k=0;
	
	void dfs(int x,int l,int r,ui p){
		if(x==r+1){
			mx=max(k,mx);
			return ;
		}
		ui las=k;
		k|=a[x]^p;dfs(x+1,l,r,p);k=las;
		k|=a[x];dfs(x+1,l,r,p);k=las;
	}
	
	void main(){
		for(int i=1;i<=n;i++)a[i]=read();
		T.build(1,1,n);
		for(int i=1;i<=q;i++){
			int l=read(),r=read();
			ui x=read();
			if(r-l+1>B){
				ui as=T.qry(1,1,n,l,r)|x;
				ans+=(unsigned long long)as*i;
			}
			else {
				k=0,mx=0;
				dfs(l,l,r,x);
				ans+=(unsigned long long)mx*i;
			}
		}
		
	}
	
}


signed main(){
	T=read();
	n=read(),q=read();
	if(T==1)sub1::main();
	if(T==2)sub2::main();
	cout<<ans;
	return 0;
}


```


::::
