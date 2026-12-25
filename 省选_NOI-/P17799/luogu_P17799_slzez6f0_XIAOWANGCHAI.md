模拟赛题水个题解。

不难发现 $x,y$ 的顺序无关，钦定 $x<y$。

考虑两个基础的性质：

1. 如果 $T_1,T_2,\dots,T_m$ 为合法括号串，显然首尾拼接 $T_1T_2T_3\dots T_m$ 也是合法括号串，**反之同理**，即如果 $S,T$ 是合法括号串，且 $S$ 是 $T$ 的后缀或前缀，则 $T$ 去除 $S$ 后依旧是合法括号串。

2. 考虑括号串 $S$，将左括号视作 $1$ 右括号视作 $-1$，则前缀和数组 $T$ 满足 $\lvert T_i-T_{i+1} \rvert=1$。

下面区间 $[l,r]$ 合法指 $l \sim r$ 的字符组成合法括号串，$[a,b]-[c,d]$ 表示区间 $[a,b]$ 去除区间 $[c,d]$ 后的区间。

- $s_x=\texttt{\{},s_y=\texttt{\{}$。

容易发现一定是找一个 $s_z=\texttt{\}}$ 且 $z>y$。路径为 $x \to z \to y$。

如果 $x$ 反复横跳且每次都合法，用性质 1 可以拆开。于是等价于 $[x,z],[y,z]$ 合法，用性质 1 可以得到 $[x,z]-[y,z]=[x,y-1]$ 合法。考虑如何找到 $z$，这个 $z$ 即满足区间 $[y,z]$ 的和为 $0$ 且前缀和无负数。

然后有个很强的点，考虑找区间 $[y,n]$ 前缀和**第一个为**负数的地方，容易发现这个位置一定是 $-1$，并且根据性质 2 可以得出这个位置前一个位置前缀和一定为 $0$ 了，并且由于是**第一个负数**，那么前面肯定没负数。那么只要区间 $[y,n]$ 的前缀和有负数就可以了，等价于 $[y,n]$ 的前缀最小值不大于 $0$。

- $s_x=\texttt{\{},s_y=\texttt{\}}$。

性质 1 得出 $x$ 跳到 $y$ 后面再回来一定不优秀，所以即为直接从 $x$ 到 $y$，判断 $[x,y]$ 是否合法即可。路径为 $x \to y$。

- $s_x=\texttt{\}},s_y=\texttt{\{}$。

易得找出 $p,q$ 满足 $p<x<y<q$，路径为 $x \to p \to q \to y$，可以发现即为 $[x,y]-[p,x]-[y,q]=[x+1,y-1]$ 合法且可以找出 $p,q$。可以发现找出 $q$ 即为第一个情况，而找出 $p$ 我们类似的思路可以得到是后缀最大值。

- $s_x=\texttt{\}},s_y=\texttt{\}}$。

和第一种情况类似，找出前面那一个和第三种情况找 $p$ 一样的。

---

考虑如何维护，由于我不会维护前缀和所有我维护单点是啥。

然后你发现区间和，前缀 $\min,\max$ 后缀 $\min,\max$ 都是好维护的，做完了。

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define debug(a,n)\
		cerr<<#a<<":";\
		for(int i=1;i<=n;i++) cerr<<#a<<"["<<i<<"]="<<a[i]<<" ";\
		cerr<<"\n";
#define debug2(a,n,m)\
		cerr<<#a<<":\n";\
		for(int i=1;i<=n;i++){\
			for(int j=1;j<=m;j++) cerr<<#a<<"["<<i<<"]["<<j<<"]="<<a[i][j]<<" ";\
			cerr<<"\n";\
		}\
		cerr<<"\n";
#define ls (k<<1)
#define rs (k<<1|1)
#define mid ((l+r)>>1)
#define ull unsigned long long
#define pii pair<int,int>
#define inf 0x3f3f3f3f
using namespace std;
template<typename T>
inline void read(T &x){
	x=0;
	char ch=getchar();
	bool f=0;
	while(ch<'0'||ch>'9'){
		if(ch=='-') f=1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9') x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	if(f) x=-x;
}
template<typename T,typename ...Args>
inline void read(T &tmp,Args &...tmps){
	read(tmp);
	read(tmps...);
}
int T=1;
int n,m;
const int N=2e5+10;
int a[N];
string st;
struct nodes{
	int sum,pmax,pmin,smax,smin;
}s[N<<2];
nodes max(nodes A,nodes B){
	nodes ret={0,-inf,inf,-inf,inf};
	ret.sum=A.sum+B.sum;
	ret.pmax=max(A.pmax,A.sum+B.pmax);
	ret.pmin=min(A.pmin,A.sum+B.pmin);
	ret.smax=max(B.smax,B.sum+A.smax);
	ret.smin=min(B.smin,B.sum+A.smin);
	return ret;
}
inline void pushup(int k){
	s[k]=max(s[ls],s[rs]); 
}
void build(int k,int l,int r){
	if(l==r) s[k]={a[l],a[l],a[l],a[l],a[l]};
	else{
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(k);
	}
}
bool tag[N<<2];
inline void node(int k,int l,int r){
	s[k].sum=-s[k].sum;
	s[k].pmax=-s[k].pmax;
	s[k].pmin=-s[k].pmin;
	swap(s[k].pmax,s[k].pmin);
	s[k].smax=-s[k].smax;
	s[k].smin=-s[k].smin;
	swap(s[k].smax,s[k].smin);
	tag[k]^=1;
}
inline void pushdown(int k,int l,int r){
	if(!tag[k]) return;
	node(ls,l,mid);
	node(rs,mid+1,r);
	tag[k]^=1;
}
void seg(int k,int l,int r,int x,int y){
	if(x>r||y<l) return;
	else if(x<=l&&y>=r) node(k,l,r);
	else{
		pushdown(k,l,r);
		seg(ls,l,mid,x,y);
		seg(rs,mid+1,r,x,y);
		pushup(k);
	}
}
nodes ask(int k,int l,int r,int x,int y){
	if(x>r||y<l) return {0,-inf,inf,-inf,inf};
	else if(x<=l&&y>=r) return s[k];
	else{
		pushdown(k,l,r);
		nodes A=ask(ls,l,mid,x,y),B=ask(rs,mid+1,r,x,y);
		return max(A,B);
	}
}
bool is1(int l,int r){//区间[l,r]是否合法 
//	cout<<"is1:["<<l<<" "<<r<<"]:";
	if(l>r){
//		cout<<1<<"\n";
		return true;
	}
	nodes P=ask(1,1,n,l,r);
//	cout<<(P.sum==0&&P.pmin>=0)<<"\n";
	return P.sum==0&&P.pmin>=0; 
}
bool is2(int l,int r){
//	cout<<"is2:["<<l<<" "<<r<<"]:";
	nodes P=ask(1,1,n,l,r);
//	cout<<(P.pmin<=0)<<"\n";
	return P.pmin<=0;
}
bool is3(int l,int r){
//	cout<<"is3:["<<l<<" "<<r<<"]:";
	nodes P=ask(1,1,n,l,r);
//	cout<<(P.smin<=0)<<"\n";
	return P.smax>=0;
}
void solve(){
	read(n,m);
	cin>>st;
	st='#'+st;
	for(int i=1;i<=n;i++) a[i]=(st[i]=='('?1:-1);
	build(1,1,n);
	for(int i=1,op,x,y;i<=m;i++){
		read(op,x,y);
		if(op==1) seg(1,1,n,x,y);
		else{
			if(x>y) swap(x,y);
			int a=ask(1,1,n,x,x).sum,b=ask(1,1,n,y,y).sum;
//			cout<<"a="<<a<<",b="<<b<<"\n";
			if(x==y){
				cout<<0<<"\n";
				continue;
			}
			if(a==1&&b==1){
				bool f=is1(x,y-1)&&is2(y,n)&&y!=n;
				cout<<(f?2:-1)<<"\n";
			}
			if(a==1&&b==-1){
				bool f=is1(x,y);
				cout<<(f?1:-1)<<"\n";
			}
			if(a==-1&&b==1){
				bool f=is1(x+1,y-1)&&is2(y,n)&&is3(1,x)&&x!=1&&y!=n;
				cout<<(f?3:-1)<<"\n";
			}
			if(a==-1&&b==-1){
				bool f=is1(x+1,y)&&is3(1,x)&&x!=1;
				cout<<(f?2:-1)<<"\n";
			}
		}
	}
}
signed main(){
//	freopen("sunny6.in","r",stdin);
//	freopen("sunny6.out","w",stdout);
//	read(T);
	while(T--) solve();
	return 0;
}
```
