这是一篇使用动态开点线段树维护历史版本（可能写的不是很标准）和加扫描线的题解。

首先对于每个矩形，将跨过 $y$ 轴的都分成两个然后折到 $x$ 的正半轴，这样会好写一点。

之后对于每个矩形拆成两个操作挂扫描线，然后[线段树](https://loj.ac/p/193)维护历史和，对于 $y$ 为负数，加上 $1000000$ 就行了。[代码](https://www.luogu.com.cn/record/236570962)。

但是你只会得到 $60$ 分因为这个题目只有 $128$ 兆。

解决这种情况一般有两种方法，离散化或者动态开点。离散化我写炸了调不出来，所以就写了[动态开点](https://www.luogu.com.cn/record/236584486)，但是只能获得 $90$ 分，在经过了不知道多久的卡空间之后还是以 $123.25MB$ 极限通过。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e5*__lg(100000);
bool mtd;
struct NODE{
	int l,r,fl;
};
int rt=0,cnt;
vector<NODE> wz[N];
int mn,mx;
struct seg_tree{
	struct tree{
		int ls,rs,len;
		ll sum,sumc;
		ll tag,tagc;
	}tr[N<<2];
	int t=0,idx=0;
	void tag(int p,ll v1,ll v2){
		tr[p].sum+=tr[p].len*v1;
		tr[p].sumc+=tr[p].len*v2;
		tr[p].tag+=v1;
		tr[p].tagc+=v2;
	}
	void update(int &p,int L,int R){
		if(!p){
			p=++idx;
			tr[p].len=R-L+1;
		}
		if(L==R)return;
	}
	void push_down(int p){
		tag(tr[p].ls,tr[p].tag,tr[p].tagc);
		tag(tr[p].rs,tr[p].tag,tr[p].tagc);
		tr[p].tag=tr[p].tagc=0;
	}
	void push_up(int p){
		tr[p].sum=tr[tr[p].ls].sum+tr[tr[p].rs].sum;
		tr[p].sumc=tr[tr[p].ls].sumc+tr[tr[p].rs].sumc;
	}
	void modify(int p,int L,int R,int l,int r,int k){
//		cout<<L<<' '<<R<<' '<<l<<' '<<r<<' '<<k<<'\n';
		if(l<=L&&R<=r){
			tag(p,k,-1ll*t*k);
			return ;
		}
		int mid=L+R>>1;
		if(!tr[p].ls)update(tr[p].ls,L,mid);
		if(!tr[p].rs)update(tr[p].rs,mid+1,R);
		push_down(p);
		if(l<=mid)modify(tr[p].ls,L,mid,l,r,k);	
		if(mid<r)modify(tr[p].rs,mid+1,R,l,r,k);
		push_up(p);
	}
	ll query(int p,int L,int R,int l,int r){
		if(l<=L&&R<=r){
//			cout<<L<<' '<<R<<' '<<l<<' '<<r<<' '<<tr[p].sum*t+tr[p].sumc<<'\n';
			return 1ll*tr[p].sum*t+tr[p].sumc;
		}
		ll res=0;
		int mid=L+R>>1;
		if(!tr[p].ls)update(tr[p].ls,L,mid);
		if(!tr[p].rs)update(tr[p].rs,mid+1,R);
		push_down(p);
		if(l<=mid)res+=query(tr[p].ls,L,mid,l,r);
		if(mid<r)res+=query(tr[p].rs,mid+1,R,l,r);
		return res;
	}
	void upd(){
//		cout<<t<<'\n';
		for(auto it:wz[t])
			modify(1,0,-mn+mx,it.l-mn,it.r-mn,it.fl);
		t++;
	}
	#undef mid
}tr;
int n,m;
void insert(int x1,int y1,int x2,int y2){
	wz[x1].push_back({y1,y2,1});
	wz[x2+1].push_back({y1,y2,-1});
}
void upd(int x1,int y1,int x2,int y2){
	if(x1<0&&x2>=0){
		insert(1,y1,-x1,y2);
		insert(0,y1,x2,y2);
	}
	else if(x2<0){
		insert(-x2,y1,-x1,y2);
	}
	else insert(x1,y1,x2,y2);
}
int t[N];
bool mtt;
signed main(){
//	freopen("a1.in","r",stdin);
//	freopen("a.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		int x1,y1,x2,y2;
		cin>>x1>>y1>>x2>>y2;
		upd(x1,y1,x2,y2);
		mx=max(mx,y2);
		mn=min(mn,y1);
	}
	cin>>m;
	for(int i=1;i<=m;i++){
		cin>>t[i];mx=max(t[i],mx);mn=min(mn,-t[i]);
	}
	tr.update(rt,0,-mn+mx);
	for(int i=1;i<=m;i++){
		while(tr.t<=t[i])tr.upd();
		cout<<tr.query(rt,0,-mn+mx,-t[i]-mn,t[i]-mn)<<'\n';
	}
	cerr<<'\n'<<fixed<<setprecision(3)<<"memory:"<<(&mtd-&mtt)/1024./1024<<"MB\n";
	return 0;
}
```
