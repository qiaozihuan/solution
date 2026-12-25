今天你要来点线段树吗？

---

显然没法直接做，考虑把每种颜色拆开算贡献。

那么每次就需要维护若干个 $k\times k$ 矩形的面积并状物。

---

面积并考虑扫描线，扫一维并维护 $a_i$ 表示当前 $i$ 被多少个矩形覆盖。这题要算到每个位置的贡献，最直观的想法是加删矩形时把 $a_i=0$ 的位置找出来，把对应贡献拍到差分数组上。

分析一下，由于矩形宽都为 $k$ 所以所有 $a_i>0$ 的连续段长度至少为 $k$，所以每次找长度为 $k$ 区间内 $a_i=0$ 的位置也必定是区间。

所以可以直接线段树维护 $a_i$，每个节点维护最大最小值。找 $a_i=0$ 的位置时，如果子节点有 $\min=0$ 则递归，一个节点 $\max=0$ 直接算贡献。

根据上面的分析这样做复杂度是正确的。那这题就做完了，时间复杂度 $O(nm\log m)$。洛谷的时限被砍了所以需要一些卡常。

::::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define GP pair<int,int>
#define MP make_pair
#define CKE if(CHECK)
#define FRE if(FIL)
using namespace std;
typedef long long ll;
const int CHECK=0,FIL=0;int read();
const int N=3005,M=100005;
int n,m,k,res[N][N],fl[N]; 
vector<GP> v[M];
vector<int> ad[N],er[N],qu;
class SegmentTree{public:
	struct{int mx,mn,lz;}tr[N*4];
	void add(int t,int w){
		tr[t].mx+=w,tr[t].mn+=w,tr[t].lz+=w;}
	void pushdown(int t){
		add(t<<1,tr[t].lz);add(t<<1|1,tr[t].lz);tr[t].lz=0;}
	void Add(int t,int l,int r,int L,int R,int w){
		if(L<=l && r<=R){
			if(!tr[t].mn) Upd(t,l,r,w);
			add(t,1);return;
		}
		int mid=(l+r)>>1;if(tr[t].lz) pushdown(t);
		if(L<=mid) Add(t<<1,l,mid,L,R,w);
		if(R>mid) Add(t<<1|1,mid+1,r,L,R,w);
		tr[t].mn=min(tr[t<<1].mn,tr[t<<1|1].mn);
		tr[t].mx=max(tr[t<<1].mx,tr[t<<1|1].mx);
	}
	void Era(int t,int l,int r,int L,int R,int w){
		if(L<=l && r<=R){
			add(t,-1);
			if(!tr[t].mn) Upd(t,l,r,-w);
			return;
		}
		int mid=(l+r)>>1;if(tr[t].lz) pushdown(t);
		if(L<=mid) Era(t<<1,l,mid,L,R,w);
		if(R>mid) Era(t<<1|1,mid+1,r,L,R,w);
		tr[t].mn=min(tr[t<<1].mn,tr[t<<1|1].mn);
		tr[t].mx=max(tr[t<<1].mx,tr[t<<1|1].mx);
	}
	void Upd(int t,int l,int r,int w){
		if(!tr[t].mx){
			int id=abs(w);w/=id;
			res[id][l]+=w;res[id][r+1]-=w;
			return;
		}
		int mid=(l+r)>>1;if(tr[t].lz) pushdown(t);
		if(!tr[t<<1].mn) Upd(t<<1,l,mid,w);
		if(!tr[t<<1|1].mn) Upd(t<<1|1,mid+1,r,w);
	}
}T;
signed main(){
	//ios::sync_with_stdio(false);
	//cin.tie(0);cout.tie(0);
	FRE freopen(".in","r",stdin);
	FRE freopen(".out","w",stdout);
	n=read();m=read();k=read();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			v[read()].emplace_back(MP(i,j));
		}
	}
	for(int t=1;t<=M-5;t++){
		if(!v[t].size()) continue;
		for(auto I:v[t]){
			int x=I.first,i=I.second;int y=min(n+1,x+k);
			ad[x].emplace_back(i);if(!fl[x]) fl[x]=1,qu.emplace_back(x);
			er[y].emplace_back(i);if(!fl[y]) fl[y]=1,qu.emplace_back(y);
		}sort(qu.begin(),qu.end());
		for(auto i:qu){
			fl[i]=0;
			for(auto l:er[i]){
				int r=min(m,l+k-1);
				T.Era(1,1,m,l,r,i);
			}er[i].clear();
			for(auto l:ad[i]){
				int r=min(m,l+k-1);
				T.Add(1,1,m,l,r,i);
			}ad[i].clear();
		}qu.clear();
	}
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) res[i][j]+=res[i][j-1];
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) res[i][j]+=res[i-1][j];
	int x=0;ll y=0;
	/*for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++)
		 	cout<<res[i][j]<<' ';
		cout<<'\n';
	}*/
	for(int i=k;i<=n;i++) for(int j=k;j<=m;j++)
		x=max(x,res[i][j]),y+=res[i][j];
	printf("%d %lld\n",x,y);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}

```

::::
