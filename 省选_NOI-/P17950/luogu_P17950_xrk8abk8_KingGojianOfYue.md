一年前联考的题，当时唐诗写了个和哈希判断区间相等不知道自己在干啥。

考虑启发式并查集，边只会修改 $O(n\log n)$ 次。

维护正序和倒序哈希，用树状数组支持单点修改，二分判断出第一个不在一个集合的对称的两点然后启发式并查集合并即可。

询问的话显然长度不等肯定不等，长度相等则判断正倒哈希值相等，不相等时为 `unknown`。

$n,q$ 视为同阶，复杂度是 $O(n\log^3n)$ 的，不过跑得飞快。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=2e5+5;
mt19937 rnd(time(NULL));
long long rn[N];
int n,q,f[N],siz[N];
vector<int>e[N];
constexpr int mod=998244353;
inline int lowbit(int x){return x&(-x);}
struct lowbit_tree{
	long long tree1[N],tree2[N];
	long long base[N];
	inline void add(int pos,long long x){
		long long w1=base[pos]*x%mod,w2=base[n-pos+1]*x%mod;
		while(pos<=n){
			tree1[pos]+=w1,tree2[pos]+=w2;
			if(tree1[pos]>=mod)tree1[pos]-=mod;
			if(tree2[pos]>=mod)tree2[pos]-=mod;
			pos+=lowbit(pos);
		}
	}
	inline void build(){
		base[0]=1;
		for(int i=1;i<=n;++i)base[i]=((base[i-1]<<2)+base[i-1])%mod;
	}
	inline long long query1(int l,int r){
		--l;long long suml=0,sumr=0,_r=r;
		while(r)sumr+=tree1[r],r^=lowbit(r);
		while(l)suml+=tree1[l],l^=lowbit(l);
		return ((sumr-suml)%mod+mod)*base[n-_r]%mod;
	}
	inline long long query2(int l,int r){
		--l;long long suml=0,sumr=0,_l=l;
		while(r)sumr+=tree2[r],r^=lowbit(r);
		while(l)suml+=tree2[l],l^=lowbit(l);
		return ((sumr-suml)%mod+mod)*base[_l]%mod;
	}
}tree;
inline void merge(int x,int y)
{
	x=f[x],y=f[y];
	if(x==y)return;
	if(siz[x]<siz[y])swap(x,y);
	siz[x]+=siz[y];
	for(auto i:e[y]){
		e[x].push_back(i);
		tree.add(i,rn[x]-rn[y]);
		f[i]=x;
	}
	e[y].clear();
}
inline int read()
{
	int x=0;
	char c;
	while(((c=getchar())^48)>9);c^=48;
	while(c<10)x=(x<<1)+(x<<3)+c,c=getchar()^48;
	return x;
}
signed main()
{
	n=read(),q=read();
	tree.build();
	for(int i=1;i<=n;++i)rn[i]=rnd()%100000000+1,f[i]=i,e[i].push_back(i),tree.add(i,rn[i]),siz[i]=1;
//	for(int i=1;i<=n;++i)printf("%lld ",tree.query1(i,i));printf("\n");
//	for(int i=1;i<=n;++i)printf("%lld ",tree.query2(i,i));printf("\n");
	
	int op,l,r,x,y,len,ans;
	while(q--){
		op=read(),l=read(),r=read();
		if(op==1){
			len=(r-l+1)>>1;
			while(tree.query1(l,l+len-1)!=tree.query2(r-len+1,r)){
				ans=0;
				for(int j=len-1,mid;ans<=j;){
					mid=(ans+j)>>1;
					if(tree.query1(l,l+mid)==tree.query2(r-mid,r))ans=mid+1;
					else j=mid-1;
				}
//				cout<<ans<<' ';
				merge(l+ans,r-ans);
//				printf("%lld %lld\n",tree.query1(1,3),tree.query2(4,6));
//				for(int i=1;i<=n;++i)printf("%lld ",tree.query1(i,i));printf("\n");
			}
		}else{
			x=read(),y=read();
			if(r-l+1!=y-x+1){
				putchar('N'),putchar('o'),putchar('t'),putchar(' ');
				putchar('e'),putchar('q'),putchar('u'),putchar('a'),putchar('l'),putchar('\n');
			}else if(tree.query1(l,r)==tree.query1(x,y)){
				putchar('E'),putchar('q'),putchar('u'),putchar('a'),putchar('l'),putchar('\n');
			}else{
				putchar('U'),putchar('n'),putchar('k'),putchar('n'),
				putchar('o'),putchar('w'),putchar('n'),putchar('\n');
			}
		}
		
	}
	return 0;
}
```
