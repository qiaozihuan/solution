神秘错误调了一百万年。  
## 思路流程
~~你见过 https://www.luogu.com.cn/problem/P15741 ，然后那题结论直接套上来就行。~~  
好吧还是要证明一下的。  
记 $Max,Sec$ 分别为数组中最大与严格次大值，$U$ 为数组中所有数形成的集合，对于数 $x$，定义 $g(x)=f(U-\{x\})$。  
1. 若 $Sec$ 不存在，则数组全为 $Max$，由于 $n\ge 2$，则答案为 $2Max$；
2. 否则，答案为 $\max(Max+g(Max)),Sec+g(Sec)$，即分别把 $Max,Sec$ 提出来单独放在一个集合的答案。

::::info[证明]  
第一种情况显然。  
注意以下讨论可能混淆部分 $\le$ 与 $<$，但是不影响答案最优性，无需困扰。  
:::info[Hint1] 
$\gcd(a,b)\le a-b(a>b)$，因为 $\gcd(a,b)=\gcd(b,a-b)\le a-b$。
:::
:::info[Hint2]
然后就是一组中只有只有某一个数是最优的。这个比较显然。因为若否，则有 $f(A),f(B)\le\frac{Max}{2}$，$f(A)+f(B)\le Max<Max+g(Max))$，一定不优。  
:::  
:::info[Hint3]
考虑从 $U$ 中选一个数 $x<Sec$，那么 $U-\{x\}$ 一定包含 $Max,Sec$，所以 $g(x)\le \gcd(Max,Sec)\le Max-Sec$，也即 $x+g(x)\le x+Max-Sec<Max<Max+g(Max)$，依然不优。
:::
综上，结论成立。
::::  
然后咋维护呢。你发现由于数组重复数字是无用的，于是维护 ```set``` 支持查询、删除数字，查询 $Max,Sec$，然后对于 $g(Max),g(Sec)$，发现它们在值域上是连续的一段，所以离散化后在值域线段树上操作，支持单点修改、查询前缀 $\gcd$ 即可。  
时间复杂度 $O(n\log n\log V)$，$\gcd$ 自带一只老哥，虽然可能以一些像 ST 表维护 $\gcd$ 一样的，奇奇怪怪的方式没掉但无所谓。  
## 代码实现  
代码极其诡异搞笑，因为一开始用的 ```pair``` 然后强行改成 ```struct```，虽然 ```mutable``` 没快多少就是了。  
```cpp
#include<bits/stdc++.h>
using namespace std;
#define debug(i) cout<<"Cute_MKS "<<i<<' '
#define pii node
#define mkp(a,b) make_pair(a,b)
#define ll long long
#define fi first
#define sc second
#define ls k<<1
#define rs k<<1|1
const int N=5e5+10;
int n,a[N],q,opt[N][2],b[N]; 
struct node
{
	int first;
	mutable int second;
	bool operator<(const node &x)const{return first!=x.first?first<x.first:second<x.second;}
};
set< pii >s;
struct Segment
{
	int l,r,s;
	#define l(i) SGT[i].l
	#define r(i) SGT[i].r
	#define s(i) SGT[i].s
}SGT[N<<2];
void build(int k,int l,int r)
{
	l(k)=l;r(k)=r;s(k)=-1;
	if(l==r) return;
	int mid=l+r>>1;
	build(ls,l,mid);build(rs,mid+1,r);
}
inline int gcd(int a,int b)
{
	if(a==-1) return b;
	if(b==-1) return a;
	return __gcd(a,b);
}
void upt(int k,int p,int v)
{
	int l=l(k),r=r(k);
	if(l==r){s(k)=v;return;}
	int mid=l+r>>1;
	if(p<=mid) upt(ls,p,v);
	else upt(rs,p,v);
	s(k)=gcd(s(ls),s(rs));
}
int que(int k,int p)
{
	if(p<1) return -1;
	int l=l(k),r=r(k);
	if(r<=p) return s(k);
	int mid=l+r>>1;
	if(p<=mid) return que(ls,p);
	else return gcd(s(ls),que(rs,p));
}
inline void ans()
{
	auto it=s.end();it--;
	if(it!=s.begin())
	{
		int sum=que(1,(it->fi)-1)+b[it->fi],mx=it->fi;
		it--;
		cout<<max(sum,gcd(que(1,(it->fi)-1),b[mx])+b[(it->fi)])<<'\n';
	 } 
	else cout<<2*b[it->fi]<<'\n';
	//debug(b[it->fi])<<'\n';
}
inline void add(int x)
{
	pii t=(node){x,0};
	auto it=s.lower_bound(t);
	if(it!=s.end()&&it->fi==x) it->sc++;
	else upt(1,x,b[x]),s.insert((node){x,1});
}
inline void del(int x)
{
	pii t=(node){x,0};
	auto it=s.lower_bound(t);
	if((it->sc)!=1) it->sc--;
	else upt(1,x,-1),s.erase(it);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;int m=0;
	for(int i=1;i<=n;i++) cin>>a[i],b[++m]=a[i];
	cin>>q;
	for(int i=1;i<=q;i++) cin>>opt[i][0]>>opt[i][1],b[++m]=opt[i][1];
	sort(b+1,b+m+1);m=unique(b+1,b+m+1)-b-1;
	for(int i=1;i<=n;i++) a[i]=lower_bound(b+1,b+m+1,a[i])-b;
	for(int i=1;i<=q;i++) opt[i][1]=lower_bound(b+1,b+m+1,opt[i][1])-b;
	build(1,1,m);
	for(int i=1;i<=n;i++) add(a[i]);
	ans();
	for(int i=1;i<=q;i++)
	{
		del(a[opt[i][0]]);a[opt[i][0]]=opt[i][1];add(a[opt[i][0]]);
		ans();
	}
}

```
