首先难点在于读题，所以不给简化题意。

考虑异或差分之后区间修改变为两个单点修改。

然后对于一些顶点相同的包含修改，我们给他转化一下，具体的，对于序列下标 $ a,b,c $，若我们的操作有 $ [a,c] $ 和 $ [b,c] $ 的修改，我们将他等价转化为修改 $ [a,b] $ 和 $ [b,c] $。

这样转化之后考虑连边，每个操作从小的向大的连边，连完边之后整个序列的形态是一棵树。

发现这棵树里面，除了根节点以外的所有值都可以变成 0，然后我们就可以用数棵树的根来刻画一个序列的值吗，这样就做完了。

用并查集维护这棵树，然后哈希判断是否相等即可，时间复杂度 $ O(q\alpha(n) + nm) $。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO...
} using namespace fast_IO;
typedef unsigned long long ull;
const int N=5e6+10;
const ull p=13331;

int n,m,q;
ull hs[N],fac[N];
int rt[N];
string s;
vector<int> e[N];
int fa[N],siz[N];
inline int find(int x) {return (x==fa[x])?(x):(fa[x]=find(fa[x]));}
inline void merge(int x,int y) {
	x=find(x),y=find(y);
	if (x==y) return ;
	if (siz[x]<siz[y]) swap(x,y);
	fa[y]=x,rt[x]|=rt[y];
	return ;
}
signed main() {
	cin>>n>>m>>q;
	cin>>s;s=" "+s;
	fac[0]=1;
	rep(i,1,m+1) {
		fa[i]=rt[i]=i;
		fac[i]=fac[i-1]*p;
	}
	rep(i,1,n) {
		Rep(j,m,2) s[(i-1)*m+j]=(s[(i-1)*m+j]==s[(i-1)*m+j-1]?'0':'1');
		hs[i]=0;
		rep(j,1,m) hs[i]=hs[i]*p+s[(i-1)*m+j];
	}
	while (q--) {
		int op,l,r;cin>>op>>l>>r;
		if (op==1) {
			l=find(l),r=find(r+1);
			if (l==r) continue;
			if (rt[l]>rt[r]) swap(l,r);
			int x=rt[l],y=rt[r];
			rt[l]=0,merge(l,r);
			rep(i,1,n) if (s[(i-1)*m+x]=='1') {
				hs[i]=hs[i]-fac[m-x]*s[(i-1)*m+x];
				s[(i-1)*m+x]='0';
				hs[i]=hs[i]+fac[m-x]*s[(i-1)*m+x];
				if (y<=m) {
					hs[i]=hs[i]-fac[m-y]*s[(i-1)*m+y];
					s[(i-1)*m+y]=s[(i-1)*m+y]=='1'?'0':'1';
					hs[i]=hs[i]+fac[m-y]*s[(i-1)*m+y];
				}
			}
		} else cout<<(hs[l]==hs[r]?"Masuko":"Haru")<<endl;
	}
	return (0-0);
} 
```
