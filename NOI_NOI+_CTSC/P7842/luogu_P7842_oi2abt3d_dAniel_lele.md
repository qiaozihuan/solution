遇到小的转移到大的，考虑 CDQ 分治处理。

将每个成就包含的关卡记为一个 $S_i$ 集合，设子集和为 $tot_S$。则 $i$ 成就转移到 $j$ 成就的条件为 $i<j$ 且 $w+tot_{S_i}\geq tot_{S_j}$，$S_i\subset S_j$。

第一个条件在 CDQ 分治的时候满足了，第二个条件可以按照 $tot_{S_k}$ 排序双指针。第三个条件考虑折半，将 $S_i$ 前 $\frac{n}{2}$ 位先向后转移，查询时再将 $S_j$ 后 $\frac{n}{2}$ 位向前找即可。

总复杂度 $O(m\log m2^{\frac{n}{2}})$。

```cpp
#include <bits/stdc++.h>
#define double long double
#define mid ((l+r)>>1)
using namespace std;
struct deletable_heap{//本人原以为要求待删，后来改的时候名字就没改了，实际上就是个比 max 的玩意。
	int val;
	void add(int x){
		val=max(val,x);
	}
	int qry(){
		return val;
	}
}hp[262144];
int b[20],n,m,w;
struct node{
	int pos,v,dp,a,rb;
}c[100005];
bool cmp1(node x,node y){
	return x.pos<y.pos;
}
bool cmp2(node x,node y){
	return x.rb<y.rb;
}
void solve(int l,int r){
	if(l==r){
		c[l].dp+=c[l].v;
		return ;
	}
	solve(l,mid);
	sort(c+l,c+r+1,cmp2);
	int npos=r+1;
	for(int i=r;i>=l;i--){
		while(npos!=l&&c[i].rb<=c[npos-1].rb+w){
			npos--;
			if(c[npos].pos<=mid){
				for(int j=0;j<(1<<(n/2));j++){
					if((j&c[npos].a)==(((1<<(n/2))-1)&c[npos].a)){
						hp[j|c[npos].a].add(c[npos].dp);
					}
				}
			}
		}
		if(c[i].pos>mid){
			for(int j=0;j<(1<<((n+1)/2));j++){
				int rj=j<<(n/2);
				if((rj|c[i].a)==c[i].a){
					c[i].dp=max(c[i].dp,hp[c[i].a&(rj|((1<<(n/2))-1))].qry());
				}
			}
		}
	}
	for(int i=l;i<=r;i++){
		if(c[i].pos<=mid){
			for(int j=0;j<(1<<(n/2));j++){
				if((j&c[i].a)==(((1<<(n/2))-1)&c[i].a)){
					hp[j|c[i].a].val=0;
				}
			}
		}
	}
//	cout<<"\n";
	sort(c+l,c+r+1,cmp1);
	solve(mid+1,r);
}
signed main(){
	cin>>n>>m>>w;
	for(int i=1;i<=n;i++) cin>>b[i];
	for(int i=1;i<=m;i++){
		int sum;
		cin>>c[i].v>>sum; c[i].pos=i;
		for(int j=1;j<=sum;j++){
			int x; cin>>x;
			c[i].a|=(1<<(x-1));
			c[i].rb+=b[x];
		}
	}
	solve(1,m);
	int maxv=0;
	for(int i=1;i<=m;i++) maxv=max(maxv,c[i].dp);
	cout<<maxv;
	return 0;
}
```
