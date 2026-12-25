### 形式化题意：
在二维平面坐标系，依次给出 $n$ 个矩形。第i个矩形是“差的”，当且仅当：存在一个 $j$，满足$i < j \leq n$，且矩形 $i$ 和矩形 $j$ 有重叠面积。

我们知道，有重叠部分需要满足：
- $xr_j\geq xl_i\ \ \ xr_i\geq xl_j$
- $yr_j\geq yl_i\ \ \ yr_i\geq yl_j$

下面是 cdq 分治思路：

1. 按照 $id$ 对数组排序。
2. 分治，计算左边对右边的贡献。
3. 构造一个权值线段树维护，在 $[yl_i,yr_i]$ 中做最大值 $xr_i$。

最后就是 Code:
```cpp
#include<bits/stdc++.h>
#define ls cur<<1
#define rs cur<<1|1
using namespace std;
const int N=2e5+10;
inline int read(){
	int x=0;char c=getchar();
	for(;!(c>='0'&&c<='9');c=getchar());
	for(;c>='0'&&c<='9';c=getchar())x=(x<<1)+(x<<3)+(c^48);
	return x;
}
int n,m,cntx,cnty,Cntx,Cnty,X[N<<1],Y[N<<1];
bool f[N];
struct node{int id,xl,xr,yl,yr;}a[N];
bool cmp1(node a,node b){return a.id>b.id;}
bool cmp2(node a,node b){return a.xl<b.xl;}
bool cmp3(node a,node b){return a.xr<b.xr;}
struct SGT{
	int tr[N<<2],tag[N<<2],LZ[N<<2];
	void pushup(int cur){tr[cur]=max(tr[ls],tr[rs]);}
	void pd(int cur){
		if(~LZ[cur]){
			LZ[ls]=LZ[rs]=0;
			tr[ls]=tr[rs]=0;
			tag[ls]=tag[rs]=0;
			LZ[cur]=-1;
		}
		if(tag[cur]){
			tr[ls]=max(tr[ls],tag[cur]);
			tr[rs]=max(tr[rs],tag[cur]);
			tag[ls]=max(tag[ls],tag[cur]);
			tag[rs]=max(tag[rs],tag[cur]);
			tag[cur]=0;
		}
	}
	void upd(int cur,int l,int r,int ql,int qr,int x){
		if(ql<=l&&r<=qr){
			tr[cur]=max(tr[cur],x);tag[cur]=max(tag[cur],x);
			return;
		}int mid=l+r>>1;
		pd(cur);
		if(mid>=ql)upd(ls,l,mid,ql,qr,x);
		if(mid+1<=qr)upd(rs,mid+1,r,ql,qr,x);
		pushup(cur);
	}
	int query(int cur,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr)return tr[cur];
		int mid=l+r>>1,res=0;
		pd(cur);
		if(ql<=mid)res=query(ls,l,mid,ql,qr);
		if(qr>mid)res=max(res,query(rs,mid+1,r,ql,qr));
		return res;
	}
	void clear(){
		tr[1]=LZ[1]=tag[1]=0;pd(1);
	}
}T;
void cdq(int l,int r){
	if(l==r)return;
	int mid=l+r>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	sort(a+l,a+1+mid,cmp2);
	sort(a+1+mid,a+1+r,cmp3);
	int i=l;
	for(int j=mid+1;j<=r;j++){
		while(i<=mid&&a[i].xl<=a[j].xr){
			T.upd(1,1,m,a[i].yl,a[i].yr,a[i].xr);
			i++;
		}
		f[a[j].id]|=(T.query(1,1,m,a[j].yl,a[j].yr)>=a[j].xl);
	}T.clear();
}

int main(){
	memset(T.LZ,-1,sizeof T.LZ);
	n=read();
	for(int i=1;i<=n;i++){
		int u,v;a[i].xl=read()+1;a[i].yl=read()+1;u=read();v=read();
		a[i].id=i;
		a[i].xr=a[i].xl+u-1;a[i].yr=a[i].yl+v-1;
		X[++cntx]=a[i].xl;X[++cntx]=a[i].xr;
		Y[++cnty]=a[i].yl;Y[++cnty]=a[i].yr;
	}
	sort(X+1,X+1+cntx);sort(Y+1,Y+1+cnty);
	Cntx=unique(X+1,X+1+cntx)-X-1;
	Cnty=unique(Y+1,Y+1+cnty)-Y-1;
	for(int i=1;i<=n;i++){
		a[i].xl=lower_bound(X+1,X+1+Cntx,a[i].xl)-X;
		a[i].xr=lower_bound(X+1,X+1+Cntx,a[i].xr)-X;
		a[i].yl=lower_bound(Y+1,Y+1+Cnty,a[i].yl)-Y;
		a[i].yr=lower_bound(Y+1,Y+1+Cnty,a[i].yr)-Y;
	}
	sort(a+1,a+1+n,cmp1);m=Cnty;
	cdq(1,n);
	for(int i=1;i<=n;i++){
		if(f[i])puts("NE");
		else puts("DA");
	}
	return 0;
}
```
