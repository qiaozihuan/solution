## 思路

写得难受死我了，边界怎么这么多。

建议可以先去看一下 [LOJ #535「LibreOJ Round #6」花火](https://loj.ac/p/535)。两个题目的区别是：Luogu 的需要离散化和考虑重复，边界更多。

整体思路：首先离散化，然后就是求逆序对。把 `value` 当作 $y$ 轴，`pos` 当作 $x$ 轴，注意到交换左上角和右下角一条线上的点是优的。然后把线上的点编号，左上角是 $y$，右下角是 $x$，建立坐标系，发现一个中间的点能被一个正方形的范围囊括。然后求正方形重复覆盖最多的，乘 $2$ 再加 $1$，就是能节省的逆序对。

然后再考虑判断重复的，发现重复的不能做贡献，也就是如果有一边重复，那么前面的那个只能乘 $1$。

然后开始愉快地实现，然后就会四个小时没有了。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int maxn = 3e5+10;

int n,a[maxn];

using ll = long long;
using namespace std;

namespace init{
	int b[maxn],c[maxn];
	int cnt;

	int getid(int x){
		return lower_bound(c+1,c+1+cnt,x)-c;
	}
	int getval(int id){
		return c[id];
	}
	void discreat(){
		copy(b+1,b+1+n,c+1);
		sort(c+1,c+1+n);
		cnt = unique(c+1,c+1+n)-c-1;

		for(int i=1;i<=n;i++){
			a[i]=getid(b[i]);
		}
	}
	void in(){
		cin>>n;
		for(int i=1;i<=n;i++){
			cin>>b[i];
		}
		discreat();
	}
}

namespace Bit{
	int tr[maxn];

	int lowbit(int x){ return x&(-x); }
	void add(int x,int v){
		for(int i=x;i<=init::cnt;i+=lowbit(i)){
			tr[i]+=v;
		}
	}
	int query(int x){
		int ans=0;
		for(int i=x;i;i-=lowbit(i)){
			ans+=tr[i];
		}
		return ans;
	}
}

int lef[maxn],lcnt,lval[maxn];
int rig[maxn],rcnt,rval[maxn];

struct Segment{
	struct node{
		ll y1,y2;
		int mark;
	};

	vector <node> line[maxn];

	int w[maxn<<2];
	int tag[maxn<<2];


	bool inrange(int L,int R,int l,int r){return (L>=l) && (R<=r);}
	bool outofrange(int L,int R,int l,int r){return (L>r) || (R<l); }

	void addtag(int u,int x){
		w[u]+=x;
		tag[u]+=x;
	}
	void pushup(int u){
		w[u]=max(w[u*2],w[u*2+1]);
	}
	void pushdown(int u){
		addtag(u*2,tag[u]);
		addtag(u*2+1,tag[u]);
		tag[u]=0;
	}
	void update(int u,int L,int R,int l,int r,int x){
		if(inrange(L,R,l,r)){
			addtag(u,x);
			return ;
		}else if(!outofrange(L,R,l,r)){
			pushdown(u);

			int m=(L+R)>>1;
			update(u*2,L,m,l,r,x);
			update(u*2+1,m+1,R,l,r,x);

			pushup(u);
		}
	}
	void addline(int x,int y1,int y2,int mark){
		if(y1>y2) return ;
		line[x].push_back((node) {y1,y2,mark});
	}
	int scan(){
		int ans=0;
		for(int x=1;x<=lcnt;x++){
			for(auto e:line[x]){
				update(1,1,rcnt,e.y1,e.y2,e.mark);
			}
			ans=max(ans,w[1]);
		}
		return ans;
	}

}seg;

int main(){
	init::in();

	int mx=0;

	if(is_sorted(a+1,a+1+n)){
		bool same=0;
		for(int i=1;i<n;i++){
			if(a[i]==a[i+1]) same=1;
			cout<<(same?0:1)<<"\n";
			return 0;
		}
	}

	ll inv=0;
	for(int i=n;i>=1;i--){
		inv+=Bit::query(a[i]-1);
		Bit::add(a[i],1);
	}

	mx=0;
	for(int i=1;i<=n;i++){
		if(a[i]>mx){
			mx=a[i];
			lef[++lcnt]=i;
			lval[lcnt]=a[i];
		}
	}

	int mn=init::cnt+1;

	for(int i=n;i>=1;i--){
		if(a[i]<mn){
			mn=a[i];
			rig[++rcnt]=i;
		}
	}

	reverse(rig+1,rig+1+rcnt);

	for(int i=1;i<=rcnt;i++){
		rval[i]=a[rig[i]];
	}
	for(int k=1;k<=n;k++){
		int xr=lower_bound(lef+1,lef+1+lcnt,k)-lef-1;
		int yl=upper_bound(rig+1,rig+1+rcnt,k)-rig;

		int xl=lower_bound(lval+1,lval+1+lcnt,a[k])-lval;
		int yr=lower_bound(rval+1,rval+1+rcnt,a[k])-rval-1;

		if(xl<=xr && yl<=yr){
			seg.addline(xl,yl,yr,1);
			seg.addline(xr+1,yl,yr,-1);
		}

		xl=upper_bound(lval+1,lval+1+lcnt,a[k])-lval;
		yr=upper_bound(rval+1,rval+1+rcnt,a[k])-rval-1;

		if(xl<=xr && yl<=yr){
			seg.addline(xl,yl,yr,1);
			seg.addline(xr+1,yl,yr,-1);
		}
	}

	int save=seg.scan()+1;
	cout<<inv-save<<"\n";

	return 0;
}
```

如果你也写完了这道题目，我只能说，祝开心。

## AI 使用说明

本文在写作完成后使用 Codex 进行了 Markdown 排版、LaTeX 格式规范化和错别字检查，未修改解题思路、论证内容及代码。
