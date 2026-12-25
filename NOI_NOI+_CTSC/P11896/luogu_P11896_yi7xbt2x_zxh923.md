先转化一下题意：

+ 操作 $1$：插入两条线段（这里忽略了降噪设备），形状如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/awp7nv5b.png)

+ 操作 $2$：对于所有经过 $i$ 位置的线段，查找这些线段的纵坐标最大值。

+ 操作 $3$：把操作 $1$ 中的线段变成下图这样。

![](https://cdn.luogu.com.cn/upload/image_hosting/05f2v1x4.png)

### 暴力

每次插入线段时，扫一遍所有位置进行更新；每次修建降噪设备时，更新所有线段。

这样做的时间复杂度是 $O(nm)$，可能比较考验代码能力。

### 正解

注意到线段可以使用李超线段树进行维护。而如果没有降噪设备，就是板子题。

考虑怎么处理降噪设备，只需要用平衡树（set）维护现有降噪设备的位置，然后在插入线段的时候找到插入位置的前驱和后继，并分成若干条线段插入李超线段树即可。

注意发出噪声的时候要拆除当前位置的降噪设备。

时间复杂度 $O(q\log^2 n)$。

### 代码

这里由于出题人当时比较幽默，所以写的平衡树（当然用 set 会好写很多）。

```
#include<bits/stdc++.h>
#define int long long
#define N 400005
#define mod 998244353
#define inf 2e18
#define eps 1e-8
using namespace std;
struct tree{
	int lc,rc,siz,v,da;
}w[N];
struct line{
	int beg;
	double k,b;
}a[N];
struct node{
	int ls,rs,id;
}tr[N<<2];
int n,m,cnt,np,root,rt,da,res,las,tot;
void pushup(int u){
	w[u].siz=w[w[u].lc].siz+w[w[u].rc].siz+1;
}
void rig(int &p){
	int q=w[p].lc;
	w[p].lc=w[q].rc;
	w[q].rc=p;
	w[q].siz=w[p].siz;
	pushup(p);
	p=q;
}
void lef(int &p){
	int q=w[p].rc;
	w[p].rc=w[q].lc;
	w[q].lc=p;
	w[q].siz=w[p].siz;
	pushup(p);
	p=q;
}
void ins(int &p,int da){
	if(!p){
		p=++np;
		w[p].siz=1;
		w[p].da=da;
		w[p].v=rand()*rand()%mod;
		return;
	}
	w[p].siz++;
	if(da>=w[p].da)ins(w[p].rc,da);
	else ins(w[p].lc,da);
	if(w[p].lc&&w[p].v>w[w[p].lc].v)rig(p);
	if(w[p].rc&&w[p].v>w[w[p].rc].v)lef(p);
	pushup(p);
}
void del(int &p,int da){
	w[p].siz--;
	if(w[p].da==da){
		if(!w[p].lc&&!w[p].rc){
			p=0;
			return;
		}
		if(!w[p].lc||!w[p].rc){
			p=w[p].lc+w[p].rc;
			return;
		}
		if(w[w[p].lc].v<w[w[p].rc].v){
			rig(p);
			del(w[p].rc,da);
			return;
		}
		else{
			lef(p);
			del(w[p].lc,da);
			return;
		}
	}
	if(w[p].da>=da)del(w[p].lc,da);
	else del(w[p].rc,da);
	pushup(p);
}
int pre(int p,int da){
	if(!p)return 0;
	if(w[p].da>=da)return pre(w[p].lc,da);
	int tmp=pre(w[p].rc,da);
	if(!tmp)return w[p].da;
	return tmp;
}
int nex(int p,int da){
	if(!p)return 0;
	if(w[p].da<=da)return nex(w[p].rc,da);
	int tmp=nex(w[p].lc,da);
	if(!tmp)return w[p].da;
	return tmp;
}
bool check(int i,int j,int x){
	if(a[i].k*x+a[i].b-a[j].k*x-a[j].b>eps)return 1;
	if(a[j].k*x+a[j].b-a[i].k*x-a[i].b>eps)return 0;
	return i<j;
}
void modify(int &u,int l,int r,int L,int R,int now){
	if(l>R||r<L)return;
	if(!u)u=++cnt;
	if(l>=L&&r<=R){
		if(check(now,tr[u].id,l)&&check(now,tr[u].id,r)){
			tr[u].id=now;
			return;
		}
		if(check(tr[u].id,now,l)&&check(tr[u].id,now,r)){
			return;
		}
		int mid=l+r>>1;
		if(check(now,tr[u].id,mid)){
			swap(now,tr[u].id);
		}
		if(check(now,tr[u].id,l)){
			modify(tr[u].ls,l,mid,L,R,now);
		}
		if(check(now,tr[u].id,r)){
			modify(tr[u].rs,mid+1,r,L,R,now);
		}
	}
	else{
		int mid=l+r>>1;
		modify(tr[u].ls,l,mid,L,R,now);
		modify(tr[u].rs,mid+1,r,L,R,now);
	}
}
void solve(int u,int l,int r,int p){
	if(!u||r<p||l>p)return;
	if(check(tr[u].id,res,p)){
		res=tr[u].id;
	}
	if(l==r)return;
	int mid=l+r>>1;
	solve(tr[u].ls,l,mid,p);
	solve(tr[u].rs,mid+1,r,p);
}
int down[N],flag[N];
signed main(){
	srand(20090923);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>down[i];
	}
	for(int i=1;i<=n;i++){
		cin>>flag[i];
		if(flag[i]==1){
			ins(root,i);
		}
	}
	ins(root,-inf);
	ins(root,inf);
	while(m--){
		int op;
		cin>>op;
		if(op==1){
			int x,y;
			cin>>x>>y;
			x=(x+las-1)%n+1;
			if(flag[x]){
				flag[x]=0;
				del(root,x);
			}
			int fro,bac;
			fro=pre(root,x);
			bac=nex(root,x);
			if(fro!=-inf){
				int pos=y-(x-fro)*down[x];
				a[++tot]={fro,down[x],y-down[x]*x};
				modify(rt,1,mod,fro,x,tot);
				a[++tot]={1,down[x]*2,pos-down[x]*2*fro};
				modify(rt,1,mod,1,fro,tot);
			}
			else{
				int pos=y-(x-1)*down[x];
				a[++tot]={1,down[x],y-down[x]*x};
				modify(rt,1,mod,1,x,tot);
			}
			if(bac!=inf){
				int pos=y-(bac-x)*down[x];
				a[++tot]={x,-down[x],y+down[x]*x};
				modify(rt,1,mod,x,bac,tot);
				a[++tot]={bac,-down[x]*2,pos+down[x]*2*bac};
				modify(rt,1,mod,bac,n,tot);
			}
			else{
				int pos=y-(bac-x)*down[x];
				a[++tot]={x,-down[x],y+down[x]*x};
				modify(rt,1,mod,x,n,tot);
			}
		}
		else if(op==2){
			int x;
			cin>>x;
			x=(x+las-1)%n+1;
			res=0;
			solve(1,1,mod,x);
			las=max(0.0,a[res].b+x*a[res].k);
			cout<<las<<'\n';
		}
		else{
			int x;
			cin>>x;
			x=(x+las-1)%n+1;
			if(flag[x]==1)continue;
			ins(root,x);
			flag[x]=1;
		}
	}
	return 0;
}
```
