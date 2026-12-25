[题目](https://www.luogu.com.cn/problem/P4919)

考虑离线询问，然后按右端点把询问排序。

从左往右处理询问，假如现在扫到一个右端点 $R$：

对于每种颜色，考虑此时它有贡献的左端点。我们可以提前处理一种颜色在整个序列的出现次数 $cnt_i$。假如对于一个 $L$，$[L,R]$ 中第 $i$ 中颜色的出现次数为 $x_i$。如果颜色 $i$ 对这个 $L$ 有贡献，按照题意有：

:::align{center}

$|2x_i-cnt_i|\le k$

:::

整理得

:::align{center}

$\frac{cnt_i-k}{2}\le x_i \le \frac{cnt_i+k}{2}$

:::

显然任何 $x_i$ 随着 $L$ 左移单调不降。既然 $x_i$ 的取值是一段区间，那么某种颜色能有贡献的左端点也是一段区间。

开一颗线段树维护这个东西。当右端点右移到 $i$ 时，颜色 $a_i$ 所对应的贡献区间会右移。预处理出每个位置右边第一个同颜色的位置，每次区间右移直接从 $[l_i,r_i]$ 到 $[nxt_{l_i},nxt_{r_i}]$。

```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
const int N = 1001000;
int n,m,k,a[N],nxt[N],lst[N];
int tree[N*4],tag[N*4],len[N*4];
int pl[N],pr[N],fst[N];
int cnt[N],kl[N],kr[N];
inline void push_up(int x){
	tree[x]=tree[x<<1]+tree[(x<<1)|1];
	return; 
}
inline void push_down(int x){
	if(tag[x]){
		tag[x<<1]+=tag[x];
		tag[x<<1|1]+=tag[x];
		tree[x<<1]+=tag[x]*len[x<<1];
		tree[x<<1|1]+=tag[x]*len[x<<1|1]; 
	}
	tag[x]=0;
	return;
}
inline void build(int l,int r,int x){
	tag[x]=0,len[x]=r-l+1;
	if(l==r) return;
	int mid=l+r>>1;
	build(l,mid,x<<1);
	build(mid+1,r,x<<1|1);
	return;
}
inline void update(int l,int r,int L,int R,int d,int x){
	if(L>R) return;
	if(l>=L && r<=R){
		tree[x]+=d*len[x];
		tag[x]+=d;
		return;
	}
	push_down(x);
	int mid=l+r>>1;
	if(mid>=L) update(l,mid,L,R,d,x<<1);
	if(mid+1<=R) update(mid+1,r,L,R,d,x<<1|1);
	push_up(x);
	return;
}
int query(int l,int r,int p,int x){
	if(l==r) return tree[x];
	push_down(x);
	int mid=l+r>>1,ans=0;
	if(mid>=p) ans+=query(l,mid,p,x<<1);
	if(mid+1<=p) ans+=query(mid+1,r,p,x<<1|1);
	return ans;
}
struct ask{
	int l,r,id;
};
vector <ask> q[N];
int ans[N];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin>>n>>m>>k;
	build(1,n,1);
	for(int i=1;i<=n;i++){
		cin>>a[i];
		if(!fst[a[i]]) fst[a[i]]=i;
	}
	for(int i=1;i<N;i++) lst[i]=n+1;
	for(int i=n;i>=1;i--){
		nxt[i]=lst[a[i]];
		lst[a[i]]=i;
		cnt[a[i]]++;
	}
	for(int i=1;i<N;i++){
		kl[i]=max(1,(cnt[i]-k+1)/2);
		kr[i]=(cnt[i]+k)/2;
	}
	for(int i=1;i<=m;i++){
		int l,r;
		cin>>l>>r;
		q[r].push_back((ask){l,r,i});
	}
	memset(cnt,0,sizeof(cnt));
	for(int i=1;i<=n;i++){
		cnt[a[i]]++;
		if(kl[a[i]]<=kr[a[i]]){
			if(cnt[a[i]]==kl[a[i]]){
				pr[a[i]]=fst[a[i]];
				update(1,n,pl[a[i]]+1,pr[a[i]],1,1);
			}
			else if(cnt[a[i]]==kr[a[i]]+1){
				update(1,n,pl[a[i]]+1,pr[a[i]],-1,1);
				pl[a[i]]=fst[a[i]];
				pr[a[i]]=nxt[pr[a[i]]];
				update(1,n,pl[a[i]]+1,pr[a[i]],1,1);
			}else{
				update(1,n,pl[a[i]]+1,pr[a[i]],-1,1);
				pl[a[i]]=nxt[pl[a[i]]];
				pr[a[i]]=nxt[pr[a[i]]];
				update(1,n,pl[a[i]]+1,pr[a[i]],1,1);
			}
		}
		for(int j=0;j<q[i].size();j++){
			ask t=q[i][j];
			ans[t.id]=query(1,n,t.l,1);
		}
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
