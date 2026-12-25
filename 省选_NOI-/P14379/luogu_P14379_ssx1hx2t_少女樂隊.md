好题，中位蓝吧。

读题细节还挺多的，可以先自己读一下理解一下题意。

大概就是求这个：

单点修改，整体查询。

$\sum_{i=1}^{n} \sum_{j=i+1}^{n} \max_{k=i}^{j-1}[\text{mex}_{p=i}^{k}a_p\neq \text{mex}_{p=k+1}^{j}a_p]$。

数据范围见题面。

其中 $\text{mex}$ 表示一个集合中没有出现的最小正整数。$[]$ 为艾弗森括号（括号内条件成立时取值为 $1$，否则为 $0$）。

这个题意转化不难吧。

考虑很多情况下，都能找到一个 $k$ 满足艾弗森括号，所以不妨考虑一下什么时候找不到一个 $k$ 来满足。

手摸一下分类讨论，于是得知：
- 当对 $\forall i \in [l,r]$ 都有 $a_i \neq 1$ 的时候，不存在 $k\in[l,r]$ 使得艾弗森括号成立。这是因为不管在哪里截断，前后两段的 $\text{mex}$ 都是 $1$，不会改变。
- 当 $a_l=1,a_r=1$ 且对于 $\forall i \in [l+1,r-1]$ 都有 $a_i \neq 2$ 的时候，不存在 $k \in [l,r]$ 使得艾弗森括号成立。这是因为，两段的长度不为 $0$，切成两段之后又保证了其中有 $1$ 没有 $2$，前后两段的 $\text{mex}$ 都是 $2$，不会改变。

不难知道这就讨论完全了，因为我们按照有没有 $1$ 分了类。

把原式变成可以这样求的方式：

$\frac{n \times (n-1)}{2}-\sum_{i=1}^{n} \sum_{j=i+1}^{n} \max_{k=i}^{j-1}[\text{mex}_{p=i}^{k}a_p = \text{mex}_{p=k+1}^{j}a_p]$。

考虑如何统计这样的贡献。

对于第一类，在每一对 $1$ 之间统计贡献即可：令 $c=\max(r-l+1-2,0)$，即 $\frac{c\times(c-1)}{2}$。

对于第二类，在两个 $2$ 之间统计，令 $c=\sum_{i=l+1}^{r-1}[a_i=1]$，即 $\frac{c\times(c-1)}{2}$，对于这个 $1$ 个数的统计，因为是单点修改，树状数组即可。

修改操作分类讨论实现（对应了代码）：

若修改成了原来的数，直接无视这个操作。

如果我们把原来是 $1$ 的数改掉了：
- 会合并它两边最近的 $1$ 的贡献（$1 \ldots 1 \ldots 1$ 变成 $1 \ldots 1$）。
- 会对它两边最近的 $2$ 的贡献产生影响。

如果我们把数改成 $1$ 了：

- 会分裂它两边最近的 $1$ 的贡献（$1 \ldots 1$ 变成 $1 \ldots 1 \ldots 1$）。
- 会对它两边最近的 $2$ 的贡献产生影响。

如果我们把原来是 $2$ 的数改掉了：
- 会合并它两边最近的 $2$ 的贡献（$2 \ldots 2 \ldots 2$ 变成 $2 \ldots 2$）。

如果我们把数改成 $2$ 了：

- 会分裂它两边最近的 $2$ 的贡献（$2 \ldots 2$ 变成 $2 \ldots 2 \ldots 2$）。

可以想到用线段树乱搞，但是有点难写。

但是其实 set 就可以解决问题，开两个 set 分别存 $1$ 的下标和 $2$ 的坐标。按照上面的分类讨论用 find 和 lower_bound 获得 set 中的迭代器，然后用迭代器的 `++` 和 `--` 来获得前驱和后继，最后用 insert 和 erase 进行插入和删除。结束了。

感觉是个练习分讨和 STL 的好题。

```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;++i)
#define Rof(i,j,k) for(int i=j;i>=k;--i)
#define eb emplace_back
#define debug cerr<<"DE"<<endl;
using namespace std;
using ll=long long;
using db=double;
using vi=vector<int>;
using si=set<int>;
using sii=si::iterator;
const int N=1e6+10;
int n,q,a[N];
si s1,s2;
struct BIT{
	int tr[N];
	int lb(int x){return x&-x;}
	void mdf(int p,int x){for(;p<=n;p+=lb(p))tr[p]+=x;}
	int q1(int p){
		int ret=0;
		for(;p>0;p-=lb(p))ret+=tr[p];
		return ret;
	}
	int qry(int l,int r){
		if(l>r)return 0;
		return q1(r)-q1(l-1);
	}
}b;
ll get1(int l,int r){
	int c1=b.qry(l+1,r-1);
	return 1ll*c1*(c1-1)/2;
}
ll get2(int l,int r){
	int c=max(r-l+1-2,0);
	return 1ll*c*(c-1)/2;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	For(i,1,n){
		cin>>a[i];
		if(a[i]==1){
			s1.insert(i);
			b.mdf(i,1);			
		}
		if(a[i]==2)s2.insert(i);
	}
	ll ans=0,tot=1ll*n*(n-1)/2;
	int pr=0;
	s1.insert(0),s1.insert(n+1),s2.insert(0),s2.insert(n+1);
	for(sii it=s2.begin();it!=s2.end();it++){
		ans+=get1(pr,*it);
		pr=*it;
	}
	pr=0; 
	for(sii it=s1.begin();it!=s1.end();it++){
		ans+=get2(pr,*it);
		pr=*it;
	}
	For(i,1,q){
		int p,x; cin>>p>>x;
		if(a[p]==x){
			cout<<tot-ans<<'\n';
			continue;
		}
		if(a[p]==1){
			sii it=s1.find(p),pr,nx;
			it--; pr=it; it++; it++; nx=it; it -- ;
			ans-=get2(*pr,*it)+get2(*it,*nx);
			ans+=get2(*pr,*nx);
			sii it2=s2.lower_bound(p),pr2;
			it2--; pr2=it2; it2++;
			ans-=get1(*pr2,*it2);
			b.mdf(*it,-1);
			ans+=get1(*pr2,*it2);
			s1.erase(it);
		}
		if(a[p]==2){
			sii it=s2.find(p),pr,nx;
			it--; pr=it; it++; it++; nx=it; it -- ;
			ans-=get1(*pr,*it)+get1(*it,*nx);
			ans+=get1(*pr,*nx);
			s2.erase(it);
		}
		if(x==1){
			s1.insert(p);
			sii it=s1.find(p),pr,nx;
			it--; pr=it; it++; it++; nx=it; it -- ;
			ans+=get2(*pr,*it)+get2(*it,*nx);
			ans-=get2(*pr,*nx);
			sii it2=s2.lower_bound(p),pr2;
			it2--; pr2=it2; it2++;
			ans-=get1(*pr2,*it2);
			b.mdf(*it,1);
			ans+=get1(*pr2,*it2);
		}
		if(x==2){
			s2.insert(p);
			sii it=s2.find(p),pr,nx;
			it--; pr=it; it++; it++; nx=it; it -- ;
			ans+=get1(*pr,*it)+get1(*it,*nx);
			ans-=get1(*pr,*nx);
		}
		a[p]=x;
		cout<<tot-ans<<'\n';
	}
	return 0;
}
```
