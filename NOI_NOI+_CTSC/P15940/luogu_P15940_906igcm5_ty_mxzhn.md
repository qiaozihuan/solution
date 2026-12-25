题意：一个二维数组，矩形加法，并查询此时最小的包含所有 $\ge X$ 的格子的矩形的大小。

首先只需要计算四边界的其中一个，其他是对称的。

现在要计算所有 $a_{i,j} \ge X$ 的点中的最小 $i$，比较难。

假设我们只求最终的答案，可以通过扫描线扫出固定 $p$ 后的一行 $a_{p,j}$ 的情况。则第一次最大值 $\ge X$ 的 $p$ 就是答案。

直接让 $p$ 从小往大扫，如果最大值 $\ge X$ 就弹出最后一次操作，这样可以求出每个操作的答案。时间复杂度 $O(n\log n)$。四种边界可以复用。

具体来说，差分后变成了 $2n$ 个操作，并且维护一个当前指针 $p,q$，$p$ 是从最低点开始的，$q$ 是从 $n$ 开始的。

+ 把操作排序，假设新考虑一个操作 $i$，其关键点位置 $>p$，则把 $p$ 标记到 $i$ 的位置，然后搜出所有关键点位置在 $p$ 的操作。
+ 计算此时线段树内的最大值。如果此时的最大值 $\ge X$，不断把 $q$ 标记成非法，然后移除操作 $q$ 对线段树的影响，直到最大值 $<X$。把 $q$ 标记为非法时，需要更新 $q$ 的答案。

实现如下：

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
int H,W,n;
ll X;
int ans[200007][4];
struct stu{
	int u,d,l,r,c;
	bool operator < (stu x)const{
		return u<x.u;
	}
}a[200007],b[400007];
int lsh[400007],mx,vis[200007];
ll tr[400007<<2],lz[400007<<2];
void psd(int k){
	if(lz[k]==0) return;
	tr[k<<1  ]+=lz[k];
	lz[k<<1  ]+=lz[k];
	tr[k<<1|1]+=lz[k];
	lz[k<<1|1]+=lz[k];
	lz[k]=0;
}
void build(){
	for(int i=1;i<=4*mx;i++) tr[i]=lz[i]=0;
}
void upd(int a,int b,int c,int k=1,int lb=1,int ub=mx){
	if(a<=lb&&ub<=b){
		tr[k]+=c;
		lz[k]+=c;
		return;
	}
	psd(k);
	int mid=(lb+ub)>>1;
	if(a<=mid) upd(a,b,c,k<<1  ,lb   ,mid);
	if(b> mid) upd(a,b,c,k<<1|1,mid+1,ub );
	tr[k]=max(tr[k<<1],tr[k<<1|1]);
}
void work(int op){
	for(int i=1;i<=n;i++){
		lsh[i*2-1]=a[i].l;
		lsh[i*2]=a[i].r+1;
		b[i*2-1]=(stu){a[i].u,i,a[i].l,a[i].r,a[i].c};
		b[i*2]=(stu){a[i].d+1,i,a[i].l,a[i].r,-a[i].c};
		vis[i]=0;
	}
	sort(lsh+1,lsh+2*n+1);
	sort(b+1,b+2*n+1);
	mx=unique(lsh+1,lsh+2*n+1)-lsh-1;
	build();
	for(int i=1;i<=2*n;i++){
		b[i].l=lower_bound(lsh+1,lsh+mx+1,b[i].l)-lsh;
		b[i].r=upper_bound(lsh+1,lsh+mx+1,b[i].r)-lsh-1;
	}
	int p=0,q=n;
	for(int i=1;i<=2*n;){
		int j=i;
		p=b[i].u;
		while(j<=2*n&&b[j].u==p) j++;
		for(int k=i;k<j;k++){
			if(!vis[b[k].d]) upd(b[k].l,b[k].r,b[k].c);
		}
		while(tr[1]>=X){
			assert(q>0);
			vis[q]=1;
			ans[q][op]=p;
			//cout<<"work: "<<q<<endl;
			if(p>=a[q].u&&p<=a[q].d){
				int L=lower_bound(lsh+1,lsh+mx+1,a[q].l)-lsh;
				int R=upper_bound(lsh+1,lsh+mx+1,a[q].r)-lsh-1;
				upd(L,R,-a[q].c);
			}
			q--;
		}
		i=j;
	}
	//for(int i=1;i<=n;i++) cout
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>H>>W>>n>>X;
	for(int i=1;i<=n;i++){
		cin>>a[i].u>>a[i].d>>a[i].l>>a[i].r>>a[i].c;
	}
	work(0);
	for(int i=1;i<=n;i++) a[i].u=H-a[i].u+1,a[i].d=H-a[i].d+1,swap(a[i].u,a[i].d);
	work(1);
	for(int i=1;i<=n;i++) swap(a[i].u,a[i].l),swap(a[i].d,a[i].r);
	work(2);
	for(int i=1;i<=n;i++) a[i].u=W-a[i].u+1,a[i].d=W-a[i].d+1,swap(a[i].u,a[i].d);
	work(3);
	for(int i=1;i<=n;i++){
		if(ans[i][0]>0){
			int x=(H-ans[i][1]+1)-ans[i][0]+1;
			int y=(W-ans[i][3]+1)-ans[i][2]+1;
			cout<<1ll*x*y<<endl;
		}else{
			cout<<0<<endl;
		}
	}
	return 0;
}

```
