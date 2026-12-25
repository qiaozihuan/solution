# Solution

我的代码怎么这么丑啊 /ll

对于 $i$ 时刻的询问，他可以经过所有在 $i-k_i$ 时刻或之后清理过的位置，也就是若干行和若干列张成的交通网络。

显然这两个点都得处于网络上，这个很容易线性判断。

如果一个点处于网络一横一纵的交叉点上，显然可以构造一条路径使得取到下界曼哈顿距离。所以不妨设两个点都在边上。

如果这两条边的方向是不同的，也容易构造一条路径取到曼哈顿距离，因此我们只需要考虑他们在方向相同的边上。

如果有一条方向相反的网格边隔开了这两个点，还是能取到曼哈顿距离；如果他们之间的每一条平行边（方向与所在边相同）都存在，也能取到曼哈顿距离（样例最后一个询问）。这几种都不满足，就要找到上面和下面最近的反向边。

问题变为：给定一个序列，每次求 $[l,r]$ 中 $\le v$ 的最大数。离线用线段树维护即可。

复杂度 $O(n \log n)$，常数巨大但是能过。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10,MAXM=3e5+10;
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
int n,m,q;
int op[MAXM],id[MAXM],ans[MAXM];
int xx[MAXM],yy[MAXM],XX[MAXM],YY[MAXM],lim[MAXN];
int mx[MAXM<<2],mn[MAXM<<2],lstx[MAXN],lsty[MAXN];
void update(int k,int l,int r,int pos,int v) {
	mx[k]=max(mx[k],v),mn[k]=min(mn[k],v);
	if(l==r) return ;
	if(pos<=mid) update(lson,l,mid,pos,v);
	else update(rson,mid+1,r,pos,v);
	return ;
}
struct INFO {int mx,mn;};
INFO operator +(INFO A,INFO B) {return {max(A.mx,B.mx),min(A.mn,B.mn)};}
INFO query(int k,int l,int r,int x,int y) {
	if(x<=l&&r<=y) return {mx[k],mn[k]};
	if(y<=mid) return query(lson,l,mid,x,y);
	if(x>mid) return query(rson,mid+1,r,x,y);
	return query(lson,l,mid,x,y)+query(rson,mid+1,r,x,y);
}
int bdr[MAXM][4],psl[MAXN];
struct QUERY {
	int l,r,op,id,dir;
	//左边界，右边界，是 x 还是 y，询问编号，询问编号（0 还是 2） 
};
vector<pair<int,int>> upd[MAXN];
//{加入的时间，x 还是 y}
vector<QUERY> qr[MAXN];
void init(void) {return memset(mx,-0x3f,sizeof(mx)),memset(mn,0x3f,sizeof(mn)),void();}
int MN[2][MAXN<<2];
void UPDATE(int op,int k,int l,int r,int pos,int v) {
	if(l==r) return MN[op][k]=v,void();
	if(pos<=mid) UPDATE(op,lson,l,mid,pos,v);
	else UPDATE(op,rson,mid+1,r,pos,v);
	return MN[op][k]=min(MN[op][lson],MN[op][rson]),void();	
}
int QUERY(int op,int k,int l,int r,int x,int y) {
	if(x<=l&&r<=y) return MN[op][k];
	if(y<=mid) return QUERY(op,lson,l,mid,x,y);
	if(x>mid) return QUERY(op,rson,mid+1,r,x,y);
	return min(QUERY(op,lson,l,mid,x,y),QUERY(op,rson,mid+1,r,x,y));	
}
int main() {
//	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	ffor(i,1,q) {
		cin>>op[i];
		if(op[i]==1) cin>>id[i],lstx[id[i]]=i,UPDATE(0,1,1,n,id[i],i);
		else if(op[i]==2) cin>>id[i],lsty[id[i]]=i,UPDATE(1,1,1,m,id[i],i);
		else {
			cin>>xx[i]>>yy[i]>>XX[i]>>YY[i]>>lim[i];
			int flgx1=0,flgx2=0,flgy1=0,flgy2=0;
			if(lstx[xx[i]]>=i-lim[i]) flgx1=1;
			if(lsty[yy[i]]>=i-lim[i]) flgy1=1;
			if(lstx[XX[i]]>=i-lim[i]) flgx2=1;
			if(lsty[YY[i]]>=i-lim[i]) flgy2=1;
			if(!flgx1&&!flgy1||!flgx2&&!flgy2) ans[i]-=1;
			else if(flgx1&&flgy1||flgx2&&flgy2||flgx1&&flgy2||flgx2&&flgy1) ans[i]=abs(xx[i]-XX[i])+abs(yy[i]-YY[i]);
			else {
				if(flgx1) {
					int mn=QUERY(0,1,1,n,min(xx[i],XX[i]),max(xx[i],XX[i]));
					if(mn>=i-lim[i]) ans[i]=abs(xx[i]-XX[i])+abs(yy[i]-YY[i]);
					else ans[i]=-2,psl[i]=0,qr[yy[i]].push_back({max(0,i-lim[i]),i,1,i,0}),qr[YY[i]].push_back({max(0,i-lim[i]),i,1,i,2});	
				}
				else {
					int mn=QUERY(1,1,1,m,min(yy[i],YY[i]),max(yy[i],YY[i]));
					if(mn>=i-lim[i]) ans[i]=abs(xx[i]-XX[i])+abs(yy[i]-YY[i]);
					else ans[i]=-2,psl[i]=1,qr[xx[i]].push_back({max(0,i-lim[i]),i,0,i,0}),qr[XX[i]].push_back({max(0,i-lim[i]),i,0,i,2});
				}
			}
		}
	}
	ffor(i,1,n) upd[i].push_back({0,0});
	ffor(i,1,m) upd[i].push_back({0,1});
	ffor(i,1,q) if(op[i]<=2) upd[id[i]].push_back({i,op[i]-1});
	//处理行的询问 
	init();
	ffor(i,1,n) {
		for(auto pr:upd[i]) if(pr.second==0) update(1,0,q,pr.first,i);
		for(auto pr:qr[i]) if(pr.op==0) bdr[pr.id][pr.dir]=query(1,0,q,pr.l,pr.r).mx;
	}
	init();
	roff(i,n,1) {
		for(auto pr:upd[i]) if(pr.second==0) update(1,0,q,pr.first,i);
		for(auto pr:qr[i]) if(pr.op==0) bdr[pr.id][pr.dir+1]=query(1,0,q,pr.l,pr.r).mn;
	}
	//处理列的询问
	init();
	ffor(i,1,m) {
		for(auto pr:upd[i]) if(pr.second==1) update(1,0,q,pr.first,i);
		for(auto pr:qr[i]) if(pr.op==1) bdr[pr.id][pr.dir]=query(1,0,q,pr.l,pr.r).mx;
	}
	init();
	roff(i,m,1) {
		for(auto pr:upd[i]) if(pr.second==1) update(1,0,q,pr.first,i);
		for(auto pr:qr[i]) if(pr.op==1) bdr[pr.id][pr.dir+1]=query(1,0,q,pr.l,pr.r).mn;
	}
	ffor(i,1,q) if(ans[i]==-2) {
		if(!psl[i]) {
			if(bdr[i][0]!=bdr[i][2]) ans[i]=abs(xx[i]-XX[i])+abs(yy[i]-YY[i]);
			else ans[i]=abs(xx[i]-XX[i])+min(abs(yy[i]-bdr[i][0])+abs(YY[i]-bdr[i][0]),abs(yy[i]-bdr[i][1])+abs(YY[i]-bdr[i][1]));	
		}
		else {
			if(bdr[i][0]!=bdr[i][2]) ans[i]=abs(xx[i]-XX[i])+abs(yy[i]-YY[i]);
			else ans[i]=abs(yy[i]-YY[i])+min(abs(xx[i]-bdr[i][0])+abs(XX[i]-bdr[i][0]),abs(xx[i]-bdr[i][1])+abs(XX[i]-bdr[i][1]));	
		}
		if(ans[i]>=(n+m)*10) ans[i]=-1;
	}
	ffor(i,1,q) if(op[i]==3) cout<<ans[i]<<'\n';
	return 0;
}
```
