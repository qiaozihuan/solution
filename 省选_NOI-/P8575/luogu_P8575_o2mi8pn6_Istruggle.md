题目上很明显已经给出了三对偏序关系：

- $red_v \le red_u$
- $blue_v \le blue_u$
- $v$ 在 $u$ 的子树上

前两个条件都很好满足，对于第三个条件我们可以想到 dfs 序，若用 $size_u$ 表示节点 $u$ 的子树大小，如果满足 $dfn_u+size_u > dfn_v > dfn_u$ 就说明 $v$ 在 $u$ 的子树上，然后直接进行 CDQ 分治即可。

### AC code:

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,head[N],cnt,dfn[N],num,c[N],siz[N];
void add(int x,int y){for(;x<=n;x+=x&-x) c[x]+=y;}
int ask(int x){int y=0; for(;x;x-=x&-x) y+=c[x]; return y;}
struct edge{
	int v,next;
}e[N<<1];
void addedge(int u,int v){
	e[++cnt].v=v;
	e[cnt].next=head[u];
	head[u]=cnt;
}
void dfs(int u,int fa){
	dfn[u]=++num; siz[u]=1;
	for(int i = head[u];i;i=e[i].next){
		int v=e[i].v;
		if(v==fa) continue;
		dfs(v,u);
		siz[u]+=siz[v];
	}
}
struct star{
	int r,b,id,dfn;
}a[N];
bool cmpr(star x,star y){
	if(x.r==y.r){
		if(x.b==y.b) return x.dfn>y.dfn;
		return x.b<y.b;
	}
	return x.r<y.r;
}
int ans[N];
bool cmpb(star x,star y){
	if(x.b==y.b) return x.dfn>y.dfn;
	return x.b<y.b;
}
void solve(int l,int r){
	if(l==r) return;
	int mid=(l+r)>>1;
	int i = l,j=mid+1;
	solve(l,mid); solve(mid+1,r);
	sort(a+l,a+mid+1,cmpb);
	sort(a+mid+1,a+r+1,cmpb);
	while(j<=r){
		while(a[i].b<=a[j].b&&i<=mid){
			add(a[i].dfn,1); i++;
		}
		ans[a[j].id]+=ask(a[j].dfn+siz[a[j].id]-1)-ask(a[j].dfn);
		j++;
	}
	for(int j = l;j<i;j++)
	add(a[j].dfn,-1);
} 
int main(){
	scanf("%d",&n);
	for(int i = 1;i<n;i++){
		int u,v; scanf("%d%d",&u,&v);
		addedge(u,v); addedge(v,u);
	}
	for(int i = 1;i<=n;i++)
	scanf("%d%d",&a[i].r,&a[i].b);
	dfs(1,0);
	for(int i = 1;i<=n;i++) a[i].id=i,a[i].dfn=dfn[i];
	sort(a+1,a+1+n,cmpr);
	solve(1,n);
	for(int i = 1;i<=n;i++)
	if(ans[i])
	printf("%d\n",ans[i]);
	return 0;
}
```
