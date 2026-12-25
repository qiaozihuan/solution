两个人之间三局两胜，则这是一张竞赛图，问你 $x,y$ 之间连通性。

首先排序，任何不在同一强连通分量的点都有序，则现在根据顺序求出强连通分量。

三棵线段树分别维护比赛 $(0,1),(0,2),(1,2)$ 的排名对。

从右往左扫描，设当前 SCC 右端点为 $r$，扩展到的左端点为 $l$，当前扩展的点为 $nw$，则不断将 $l$ 的排名从线段树中删掉即可，$nw<l$ 时停止。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
const int M=2e6+5;
const int inf=1e9+7;
struct sgt{
#define ls (o<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
	int mn[M];
	void pushup(int o){mn[o]=min(mn[ls],mn[rs]);}
	void build(int o,int l,int r){
		mn[o]=inf;
		if(l==r)return;
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(o);
	}
	void ins(int o,int l,int r,int pos,int x){
		if(l==r){mn[o]=x;return;}
		if(pos<=mid)ins(ls,l,mid,pos,x);
		else ins(rs,mid+1,r,pos,x);
		pushup(o);
	}
	void del(int o,int l,int r,int pos){
		if(l==r){mn[o]=inf;return;}
		if(pos<=mid)del(ls,l,mid,pos);
		else del(rs,mid+1,r,pos);
		pushup(o);
	}
	int qmn(int o,int l,int r,int lt,int rt){
		if(l>=lt&&r<=rt)return mn[o];
		int res=inf;
		if(lt<=mid)res=min(res,qmn(ls,l,mid,lt,rt));
		if(rt>mid)res=min(res,qmn(rs,mid+1,r,lt,rt));
		return res;
	}
#undef ls
#undef rs
#undef mid
}Tr[3];
int n,q;
int rk[N][3];
bool cmp(int x,int y){
	int cnt=0;
	for(int c=0;c<3;c++)
		cnt+=bool(rk[y][c]<rk[x][c]);
	return cnt>=2;
}
int p[N];
int id[N];
void init(){
	scanf("%d",&n);
	for(int c=0;c<3;c++)
	for(int i=1;i<=n;i++)
		scanf("%d",&rk[i][c]);
	for(int i=1;i<=n;i++)p[i]=i;
	stable_sort(p+1,p+1+n,cmp);
	for(int c=0;c<3;c++)
		Tr[c].build(1,1,n);
	for(int i=1;i<=n;i++){
		Tr[0].ins(1,1,n,rk[p[i]][0],rk[p[i]][1]);
		Tr[1].ins(1,1,n,rk[p[i]][0],rk[p[i]][2]);
		Tr[2].ins(1,1,n,rk[p[i]][1],rk[p[i]][2]);
	}
}
void dels(int i){
	Tr[0].del(1,1,n,rk[p[i]][0]);
	Tr[1].del(1,1,n,rk[p[i]][0]);
	Tr[2].del(1,1,n,rk[p[i]][1]);
}
void work(){
	for(int r=n,l,nw;r>=1;r=l-1){
		l=nw=r;
		for(;nw>=l;nw--){
			id[p[nw]]=r;
			while(1){
				dels(l);
				bool fl=0;
				if(Tr[0].qmn(1,1,n,1,rk[p[nw]][0])<rk[p[nw]][1])fl=1;
				if(Tr[1].qmn(1,1,n,1,rk[p[nw]][0])<rk[p[nw]][2])fl=1;
				if(Tr[2].qmn(1,1,n,1,rk[p[nw]][1])<rk[p[nw]][2])fl=1;
				if(!fl||l==1)break;
				l--;
			}
		}
	}
	scanf("%d",&q);
	while(q--){
		int x,y;
		scanf("%d%d",&x,&y);
		if(id[x]>=id[y])printf("TAK\n");
		else printf("NIE\n");
	}
}
int main(){
	init();
	work();
	return 0;
}
```
