### 题意
维护非负整数序列，支持末尾追加，区间求和，全局异或，全局排序。
### 分析
比较有道理的题。

容易想到可以对 sorted 的和 unsorted 的分开来维护，每个数从 unsorted 变为 sorted 只有至多一次，所以暴力修改是可接受的。

然后你考虑 unsorted 部分末尾追加，全局异或，区间求和怎么实现。

好的前缀和就好了，可以让末尾追加很平凡。

具体是拆位做前缀和，维护个全局 xor tag，算贡献的时候带上 tag 的影响即可。

然后是 sorted 部分，因为要全局排序，所以容易想到一些基于权值维护的 ds，可以自动排序。然后要全局异或那就直接上 01-trie 了。区间求和就弄个子树拆位以后的总和方便修改，然后 01-trie 上二分求个前 $k$ 大之和差分一下。考虑排序和异或的细节：先排序再异或顺序不会变，但是贡献会变，所以可以维护两个 tag，一个表示排序系数，在查询时跳儿子用；另一个表示全部的异或系数，子树求和用。

于是就做完了，注意 xor tag 之间的区别，不要相互影响。时间复杂度 $O(n\log^2 V)$。
### 代码
给一份自认为比较清楚的代码 qwq。

```cpp
//From: ifffer_2137
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define inf 0x7fffffff
#define eb emplace_back
#define pii pair<int,int>
#define mkpr make_pair
#define fir first
#define sec second
inline int read(){
	char ch=getchar();int x=0,w=1;
	while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
	while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+ch-48,ch=getchar();return w==1?x:-x;
}
mt19937 rnd(time(NULL));
const int maxn=2e5+5;
const int W=30;
class Bit_Trie{
public:
	int ch[maxn*W][2],siz[maxn*W],sm[maxn*W][W],tot;
	int tag1,tag2;
	void change(int u,int x){
		siz[u]++;
		for(int i=0;i<W;i++) if((x>>i)&1) sm[u][i]++;
	}
	void insert(int x){
		int u=0;x^=tag2;
		for(int i=W-1;i>=0;i--){
			int b=(x>>i)&1;
			if(!ch[u][b]) ch[u][b]=++tot;
			u=ch[u][b];change(u,x);
		}
	}
	void update(int x){tag2^=x;}
	ll getsum(int u){
		ll res=0;
		for(int i=0;i<W;i++){
			if((tag2>>i)&1) res+=1ll*(siz[u]-sm[u][i])*(1<<i);
			else res+=1ll*sm[u][i]*(1<<i);
		}
		return res;
	}
	ll query(int k){
		if(k<=0) return 0;
		int u=0;ll res=0;
		for(int i=W-1;i>=0;i--){
			if((tag1>>i)&1){
				if(siz[ch[u][0]]>k) u=ch[u][0];
				else res+=getsum(ch[u][0]),k-=siz[ch[u][0]],u=ch[u][1];
			}else{
				if(siz[ch[u][1]]>k) u=ch[u][1];
				else res+=getsum(ch[u][1]),k-=siz[ch[u][1]],u=ch[u][0];
			}
		}
		if(k) res+=1ll*getsum(u)/siz[u]*k;
		return res;
	}
}tr;
class Pre_Sum{
public:
	int a[maxn],sm[W][maxn],cnt,tag;
	void add(int x){
		x^=tag;a[++cnt]=x;
		for(int i=0;i<W;i++) sm[i][cnt]=sm[i][cnt-1]+((x>>i)&1);
	}
	void update(int x){tag^=x;}
	ll query(int l,int r){
		if(r<l) return 0;
		ll res=0;
		for(int i=0;i<W;i++){
			int x=sm[i][r]-sm[i][l-1];
			if((tag>>i)&1) res+=1ll*(r-l+1-x)*(1<<i);
			else res+=1ll*x*(1<<i);
		}
		return res;
	}
}ps;
int n,m,q;
signed main(){
//	freopen("data.in","r",stdin);
//	freopen("test.out","w",stdout);
	cin.tie(0),cout.tie(0);
	n=read();
	for(int i=1;i<=n;i++){
		int x=read();
		ps.add(x);
	}
	q=read();
	while(q--){
		int op=read();
		if(op==1){
			int x=read();
			ps.add(x);
		}else if(op==2){
			int l=read(),r=read();ll ans=0;
//			cout<<m-l+1<<' '<<tr.query(m-l+1)<<'\n';
//			cout<<m-min(m,r)<<' '<<tr.query(m-min(m,r))<<'\n';
			if(l<=m) ans+=tr.query(m-l+1)-tr.query(m-min(m,r));
			if(r>=m+1) ans+=ps.query(max(m+1,l),r);
			cout<<ans<<'\n';
		}else if(op==3){
			int x=read();
			tr.update(x),ps.update(x);
//			for(int i=1;i<=m;i++) cout<<i<<' '<<tr.query(i)<<'\n';
//			cout<<'\n';
		}else{
			tr.tag1=tr.tag2;
			for(int i=m+1;i<=ps.cnt;i++) tr.insert(ps.a[i]^ps.tag);
			m=ps.cnt;
//			for(int i=1;i<=m;i++) cout<<i<<' '<<tr.query(i)<<'\n';
//			cout<<'\n';
		}
	}
	return 0;
}
```
