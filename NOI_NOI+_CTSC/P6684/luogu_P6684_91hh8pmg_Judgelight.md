# 题意

[传送门](https://www.luogu.com.cn/problem/P6684)

# 题解

考虑关于一个二分图判定的显然单调性：如果此时的图有奇环，那么再加边仍然有奇环。

那么考虑设状态 $f_r$ 表示使得边集 $[1,f_r]\cup[r,m]$ 构成的图有奇环的最小的 $f_r$。显然有 $r_1<r_2\rightarrow f_{r_1}\le f_{r_2}$。

维护边集可以用 lct 或者并查集。

所以考虑按照这样的方式整体二分优化 dp。

其实这道题可以不用 lct 直接写可撤销并查集的。

首先保存一个进入函数时的时间戳 $t_1$（栈大小），再保存一下边集 $[mid,m]$ 的时间戳 $t_2$，这样当计算完当前的决策点后先回退到 $t_2$，然后去递归左边，递归后回退到 $t_1$，在最后再一次消除递归右边的影响，回退到 $t_1$。

这么做的正确性在于所有加入和删除都是连续且具有时间性的。

# 代码

```cpp
#include<bits/stdc++.h>
#define N 400009
using namespace std;
int n,m,q;
struct Edge{int x,y;}e[N];
struct DSU{
	int fa[N],Size[N],stk[N*2],top;
	void init(int n){top=0;for(int i=1;i<=n;i++)fa[i]=i,Size[i]=1;}
	int find(int x){return fa[x]==x?x:find(fa[x]);}
	void merge(int x,int y){
		x=find(x),y=find(y);
		if(x==y){stk[++top]=-1;return ;}
		if(Size[x]>Size[y])swap(x,y);
		fa[x]=y,Size[y]+=Size[x],stk[++top]=x;
	}
	void review(){
		if(stk[top]==-1){top--;return ;}
		int x=stk[top--],y=find(x);
		fa[x]=x,Size[y]-=Size[x];
	}
}d;
int f[N];
void solve(int l,int r,int L,int R){
	if(l>r||L>R)return ;
	int mid=(l+r)>>1,tr=d.top,Mid;
	for(int i=r;i>=mid;i--)d.merge(e[i].x,e[i].y+n),d.merge(e[i].x+n,e[i].y);
	int tm=d.top;
	for(int i=L;i<=min(R,mid);i++){
		d.merge(e[i].x,e[i].y+n),d.merge(e[i].x+n,e[i].y);
		if(d.find(e[i].x)==d.find(e[i].y)){f[mid]=Mid=i;break;}
	}
	while(d.top>tm)d.review();
	solve(l,mid-1,L,Mid);
	while(d.top>tr)d.review();
	for(int i=L;i<Mid;i++)d.merge(e[i].x,e[i].y+n),d.merge(e[i].x+n,e[i].y);
	solve(mid+1,r,Mid,R);
	while(d.top>tr)d.review();
}
signed main(){
	scanf("%d%d%d",&n,&m,&q);
	for(int i=1;i<=m;i++)scanf("%d%d",&e[i].x,&e[i].y);
	d.init(n<<1);
	int s=-1;
	for(int i=m;i>=1;i--){
		d.merge(e[i].x,e[i].y+n),d.merge(e[i].x+n,e[i].y);
		if(d.find(e[i].x)==d.find(e[i].y)){
			s=i+1;
			for(int j=s;j<=m+1;j++)f[j]=m+1;
			break;
		}
	}
	if(s==-1){for(int i=1;i<=q;i++)printf("NO\n");return 0;}
	d.init(n<<1);
	solve(s,m+1,1,m);
	for(int i=1,l,r;i<=q;i++){
		scanf("%d%d",&l,&r);l--,r++;
		f[r]<=l?printf("YES\n"):printf("NO\n");
	}
	return 0;
}
```
