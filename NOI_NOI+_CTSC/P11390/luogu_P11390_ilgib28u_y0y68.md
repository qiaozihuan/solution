分享我的垃圾做法 /qd

要求的是每种颜色矩形的面积交，扫描线，考虑线段树每个节点维护 $2^k$ 的数组，表示这个区间所有出现颜色的状态的出现次数，但是这样在右边界不好撤销，所以套进线段树分治。

时间复杂度 $O(2^kn \log ^2 n)$，在区间修改的时候如果当前区间已经被这个颜色覆盖就直接返回，加上这个剪枝可以通过。

```
#include<bits/stdc++.h>
#include<ext/pb_ds/priority_queue.hpp>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
#define pii pair<int,int>
#define MP make_pair
template <class Miaowu>
inline void in(Miaowu &x){
	char c;x=0;bool f=0;
	for(c=getchar();c<'0'||c>'9';c=getchar())f|=c=='-';
	for(;c>='0'&&c<='9';c=getchar())x=(x<<1)+(x<<3)+(c^48);
	x=f?-x:x;
}
const int N=1e5+5;
ll ans;
int n,K,a[N],top;
vector<int>pos[N];
struct Node{bool op;int u,i,x;}stk[N<<8];
struct QWQ{int l,r,k;};
vector<QWQ>vc[N<<2];
inline int ls(int u){return u<<1;}
inline int rs(int u){return u<<1|1;}
struct SGT{
	int c[16][N<<2],tag[N<<2];
	inline void push(int u,int i,bool op){
		if(op)stk[++top]=Node{1,u,i,c[i][u]};
		else stk[++top]=Node{0,u,0,tag[u]};
	}
	inline void cov(int u,int k){
		for(int i=0;i<(1<<K);i++)if(((i&k)^k)&&c[i][u]){
			push(u,(i|k),1),push(u,i,1);
			c[i|k][u]+=c[i][u],c[i][u]=0;
		}
	}
	inline void build(int u,int l,int r){
		c[0][u]=r-l+1;
		if(l==r)return;
		int mid=l+r>>1;
		build(ls(u),l,mid),build(rs(u),mid+1,r);
	}
	inline void upd(int u,int l,int r,int L,int R,int k){
		if(tag[u]&(1<<k))return;
		if(l>=L&&r<=R)return push(u,0,0),tag[u]|=(1<<k),cov(u,(1<<k)),void();
		int mid=l+r>>1,qwq=tag[u];
		if(qwq){
			if((tag[ls(u)]&qwq)^qwq)push(ls(u),0,0),cov(ls(u),qwq),tag[ls(u)]|=qwq;
			if((tag[rs(u)]&qwq)^qwq)push(rs(u),0,0),cov(rs(u),qwq),tag[rs(u)]|=qwq;
			push(u,0,0),tag[u]=0;
		}
		if(mid>=L)upd(ls(u),l,mid,L,R,k);
		if(mid<R)upd(rs(u),mid+1,r,L,R,k);
		for(int k=0;k<(1<<K);k++)push(u,k,1),c[k][u]=c[k][ls(u)]+c[k][rs(u)];
	}
}sgt;
inline void ins(int u,int l,int r,int L,int R,int ql,int qr,int qk){
	if(l>=L&&r<=R)return vc[u].push_back(QWQ{ql,qr,qk}),void();
	int mid=l+r>>1;
	if(mid>=L)ins(ls(u),l,mid,L,R,ql,qr,qk);
	if(mid<R)ins(rs(u),mid+1,r,L,R,ql,qr,qk);
}
inline void solve(int u,int l,int r){
	int qwq=top;
	for(QWQ xx:vc[u])sgt.upd(1,1,n,xx.l,xx.r,xx.k);
	if(l==r)ans+=sgt.c[(1<<K)-1][1];
	else{
		int mid=l+r>>1;
		solve(ls(u),l,mid),solve(rs(u),mid+1,r);
	}
	while(top>qwq){
		Node xx=stk[top];
		if(xx.op)sgt.c[xx.i][xx.u]=xx.x;
		else sgt.tag[xx.u]=xx.x;
		top--;
	}
}
int main(){
	in(n),in(K);
	for(int i=1;i<=n;i++)in(a[i]),pos[a[i]].push_back(i);
	for(int i=1;i<=n;i++)pos[i].push_back(n+1);
	for(int i=1;i<=n;i++){
		int lst=1;
		for(int j=0;j<pos[i].size()-1;j++){
			for(int k=1;k<=K;k++)if(j+k<pos[i].size()){
				ins(1,1,n,lst,pos[i][j],pos[i][j+k-1],pos[i][j+k]-1,k-1);
			}
			lst=pos[i][j]+1;
		}
	}
	sgt.build(1,1,n),solve(1,1,n);
	cout<<ans<<endl;
	return 0;
}
```
