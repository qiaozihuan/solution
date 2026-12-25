首先，转化题目。

操作 $[l,r,x]$ 可以理解为将所有 $j=0,1,\dots,x$，把 $l+j$ 和 $r+j$ 连通。

询问 $x$ 可以到的最小和最大位置可以理解为 $x$ 的连通块的最大节点和最小节点。

容易想到用并查集进行维护。

最大值和最小值在合并的过程中进行维护即可，所以询问是容易的。

那么怎么处理操作，一个一个合并显然会超时（时间复杂度为 $\mathcal{O(Qn)}$）。

如果每次合并的两个下标都是不连通的，那么最多只用合并 $n-1$ 次。

于是我们可以查找第一对不连通的下标，然后将它们合并后查找下一对不连通的下标，以此类推，直到没有为止。
查找考虑用二分和哈希。

若 $r_i$ 表示 $i$ 的连通块的根，那么哈希数组表示为 $h_i = r_i \cdot base^i$。

那么就可以 $\mathcal{O(1)}$ 判断一段区间是否与另一端区间的下标两两连通。

然后现在的任务就是动态维护哈希数组，考虑用 BIT 简单维护。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long

using namespace std;

const int N = 2e5+5,B = 233;

int n,Q;
int fa[N],siz[N];
int maxn[N],minn[N];
ull base[N],tr[N];
vector<int> vec[N];

int lowbit(int x){
	return x&(-x);
}
void update(int x,ull w){
	for(;x<=n;x+=lowbit(x))
		tr[x]+=w;
}
ull query(int x){
	ull res=0;
	for(;x;x-=lowbit(x))
		res+=tr[x];
	return res; 
}
int find(int x){
	return fa[x]==x ? fa[x] : fa[x]=find(fa[x]);
}

ull Sum(int l,int r){
	return query(r)-query(l-1);
}
bool check(int x,int y,int len) {
	ull a=Sum(x,x+len-1);
	ull b=Sum(y,y+len-1);
	return a*base[y]==b*base[x]; 
}

int Find(int x,int y,int l,int r){
	int stx=x+l,sty=y+l;
	if(check(stx,sty,r-l+1))return -1;
	if(l==r)return l;
	int mid=l+r>>1;
	if(check(stx,sty,mid-l+1))return Find(x,y,mid+1,r);
	return Find(x,y,l,mid); 
}

void Merge(int x,int y){
	int fx=find(x),fy=find(y);
	if(fx==fy)return ;
	if(siz[fx]<siz[fy])swap(fx,fy);
	fa[fy]=fx,siz[fx]+=siz[fy];
	maxn[fx]=max(maxn[fx],maxn[fy]);
	minn[fx]=min(minn[fx],minn[fy]);
	int New=fx,Old=fy;
	int c=New-Old;
	for(int i=0;i<vec[fy].size();i++) {
		int v=vec[fy][i];
		update(v,c*base[v]);
		vec[fx].push_back(v);
	}
}
int main() {
	cin>>n>>Q;
	
	base[0]=1;
	for(int i=1;i<=n;i++)
		base[i]=base[i-1]*B;
	
	for(int i=1;i<=n;i++)
		fa[i]=i,vec[i].push_back(i),siz[i]=1,maxn[i]=minn[i]=i,update(i,(ull)i*base[i]);
	
	while(Q--) {
		int op;
		cin>>op;
		if(op==1) {
			int x;
			cin>>x;
			int fx=find(x);
			cout<<minn[fx]<<" "<<maxn[fx]<<"\n";
		}
		else {
			int l,r,len;
			cin>>l>>r>>len;
			int p=0;
			while(p<len) {
				int ap=Find(l,r,p,len-1);
//				cout<<ap<<"\n";
				if(ap==-1)break;
				Merge(l+ap,r+ap);
				p=ap+1;
			}
		}
	} 
	return 0;
}
```
