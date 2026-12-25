由于 $D(A)$ 和 $D(B)$ 最多只有大约 $n^2$ 种取值，所以以可以枚举 $x$ 和 $y$，使得 $D(A)\le x$ 和 $D(B) \le y$，判断是否可行可以跑一次 $O(n^2)$ 的 2-SAT。这样时间复杂度是 $O(n^6)$ 的。

发现 2-SAT 的部分几乎是不能优化的，考虑优化 $D(A)$ 和 $D(B)$ 的范围。 

令 $D(A) > D(B)$，如果 $D(A)$ 的值确定了，$D(B)$ 的值显然是可以二分的，时间复杂度 $O(n^4 \log n^2)$。而且仔细分析其实是可以双指针的，$D(A)$ 在最右边向左移，$D(B)$ 在最左边向右移，复杂度可降成 $O(n^4)$。还是不够的。

上面其实把 $D(B)$ 的枚举优化的差不多了，但是 $D(A)$ 还是暴力的，需要考虑扔掉一部分不必要的优化。

把所有 $d_{i,j}$ 从大到小排序，每次枚举相当于在一个无向图上加边 $(i,j)$。分三种情况：

- 加上这个边什么都没发生，就可以令 $D(A)=d_{i,j}$ 去二分 $D(B)$。
- 如果新形成了一个偶环，这个环是可以二分图染色的。假设染上相同颜色的在一个集合，如果 $D(A)$ 取这个边的值，那么这两个点的颜色必定相同，这个环上的也必定存在另一个点对的颜色相同。所以 $D(A)$ 一定取不到这个值，继续枚举。
- 如果新形成了一个奇环，这个环是不可以二分图染色的。此时 $D(A)$ 只能取这个值，所以就没有必要再往下枚举。二分 $D(B)$ 后直接退出枚举即可。

发现第一种情况不会超过 $n-1$ 次，第二种情况不计入答案，第三种情况记录一次答案就直接停止。所以 $D(A)$ 的枚举不会超过 $n$ 次，也就是最多跑 $n \log n^2$ 次的 2-SAT，时间复杂度 $O(n^3 \log n^2)$。

做完了。

```cpp
#include <iostream>
#include <algorithm>
using namespace std;
int n;
const int N=40005;
int dis[205][205],p=0;
struct edge{
	int x,y,w;
	void init(int a,int b,int c){x=a,y=b,w=c;}
	bool operator < (const edge&other) const{
		return w<other.w;
	}
}a[N];
int h[N],idx=0;
struct path{int to,ne;}e[N*10];
void add(int u,int v){
	e[++idx]={v,h[u]}; h[u]=idx;
}
int scc[N],stk[N],instk[N],top;
int low[N],dfn[N],tot,cnt;
int fa[N],d[N];
void Tarjan(int x){
	dfn[x]=low[x]=++tot;
	stk[++top]=x;
	instk[x]=1;
	for(int i=h[x];i;i=e[i].ne){
		int y=e[i].to;
		if(!dfn[y]){
			Tarjan(y);
			low[x]=min(low[x],low[y]);
		}
		else if(instk[y]) low[x]=min(low[x],dfn[y]);
	}
	if(dfn[x]==low[x]){
		++cnt;
		int y;
		do{
			y=stk[top--];
			instk[y]=0;
			scc[y]=cnt;
		}while(x!=y);
	}
}
bool check(int A,int B){
	for(int i=1;i<=2*n;++i) h[i]=dfn[i]=instk[i]=0;
	idx=top=cnt=tot=0;
	for(int i=1;i<n;++i)
		for(int j=i+1;j<=n;++j){
			if(dis[i][j]>A){
				add(i,j+n); add(i+n,j);
				add(j+n,i); add(j,i+n);	
			}
			else if(dis[i][j]>B){
				add(i+n,j); add(j+n,i);
			}
		}
	for(int i=1;i<=2*n;++i) if(!dfn[i]) Tarjan(i);
	for(int i=1;i<=n;++i)
		if(scc[i]==scc[i+n]) return 0;
	return 1;
}
int find(int x){ //带权并查集维护
	if(fa[x]==x) return x;
	int r=find(fa[x]);
	d[x]+=d[fa[x]];
	return fa[x]=r;
}
int get(int l,int r){
	int i=r;
	while(l<=r){
		int mid=((l+r)>>1);
		if(check(a[i].w,a[mid].w)) r=mid-1;
		else l=mid+1;
	}
	if(!check(a[i].w,a[l].w)) return 2e9+1;
	return a[i].w+a[l].w;
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=2*n;++i) fa[i]=i,d[i]=0;
	a[++p].init(0,0,0);
	for(int i=1;i<n;++i)
		for(int j=1;j<=n-i;++j)
			scanf("%d",&dis[i][i+j]),a[++p].init(i,i+j,dis[i][i+j]);
	sort(a+1,a+p+1);
	int ans=2e9+1;
	for(int i=p;i>=1;i--){
		int x=a[i].x;
		int y=a[i].y;
		int r1=find(x);
		int r2=find(y);
		if(r1!=r2){
			fa[r1]=r2;
			d[r1]=((d[x]+d[y])&1)^1;
			ans=min(ans,get(1,i));
		}
		else if(!(((d[x]-d[y])%2+2)&1)){
			ans=min(ans,get(1,i));
			return !printf("%d\n",ans);
		}
	}
}
```
